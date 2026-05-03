# cdc-bridge — WeChat ↔ Paperclip channels adapter

> **Status: M1 architectural spec — implementation pending (~1 week of TS, lives in `~/agent-teams/adapters/wechat-cdc-bridge/`)**

## Why this exists (don't skip)

WeChat is the system of record for the user. KBeauty.ai's agents live inside Paperclip channels. Without a centralized bridge:

- Every agent has to implement message dedup independently (3+ times)
- Every agent has to handle WeChat send-API rate limits independently
- Outbound message ordering breaks because each agent races
- Photo attachments get re-uploaded to S3 by every consumer
- A WeChat send failure (silent in WeChat's API) leaves agents in inconsistent state

Build it once, build it right, then every agent above the bridge is stateless w.r.t. WeChat.

The same adapter pattern will be cloned for Xiaohongshu (M2+) and Douyin (M4+). cdc-bridge is the template.

## Surface area (what callers see)

### Inbound: WeChat → Paperclip channel

```ts
// cdc-bridge subscribes to WeCom webhook + raw WeChat tunnels
// produces ChannelMessage events in the Paperclip live-events stream

type IncomingChannelMessage = {
  channelId: string,           // Paperclip channel id (1:1 with WeChat thread)
  messageId: string,           // idempotency key (WeChat msg-id, NEVER our own)
  authorKind: 'user',
  authorRef: { wechatHandle: string, openId: string },
  content: {
    text?: string,
    attachments?: Attachment[],  // photo, voice, video
    referencedMessage?: string,  // for replies
  },
  receivedAt: string,
}
```

### Outbound: Agent → WeChat user

```ts
// any agent calls a Paperclip skill or HTTP endpoint:
sendToChannel({
  channelId,
  content: { text?, attachments? },
  idempotencyKey: string,        // <-- agent provides; bridge dedupes
  priority: 'normal' | 'urgent',
})

// returns:
{ status: 'queued' | 'sent' | 'failed' | 'duplicate', wechatMessageId?: string }
```

## Internals

### Inbound flow

```
WeCom webhook → cdc-bridge HTTP endpoint
    │
    ▼
1. Verify signature (WeCom public key)
2. Extract messageId; check Redis: was this messageId processed?
   - YES: drop silently (WeCom may retry up to 3x)
   - NO: continue
3. Fetch attachment URLs (WeChat keeps them 3 days; we mirror immediately)
4. Upload attachments to KBeauty.ai S3 (HK or SG region)
5. Resolve channel: lookup WeChat openId → Paperclip channelId in mapping table
   - if no channel exists, create one + invite consultant-cn agent
6. Publish IncomingChannelMessage to Paperclip live-events
7. Mark messageId processed in Redis (TTL 7d)
```

### Outbound flow

```
Agent calls sendToChannel({ idempotencyKey, ... })
    │
    ▼
1. Check Redis: idempotencyKey seen?
   - YES: return { status: 'duplicate', wechatMessageId: cached }
   - NO: continue
2. Push to Redis Stream `outbox-wechat`
3. Worker pulls from stream:
   a. Look up WeChat openId from channelId
   b. Send to WeCom send API (text and/or attachment)
   c. On 429 (rate limit): exponential backoff, retry up to 5x
   d. On success: store wechatMessageId by idempotencyKey, ack stream
   e. On hard failure (4xx other than 429): write to dead-letter, page CEO
4. Update outbound message status in Paperclip channel (synced)
```

### Critical implementation details

- **Idempotency keys**: agents MUST generate them as `{agent-slug}:{channel-id}:{logical-event-id}`. Example: `consultant-cn:ch-2847:intake-summary`. Without idempotency keys, retries will spam users.
- **Rate limits**: WeCom limits ~20 msg/sec per app. With multiple agents posting, the worker is the only place that knows the global view. Agents MUST NOT call WeCom directly.
- **Attachment minimization**: photos uploaded to WeChat are not re-served from WeChat. We download once, store once in S3, reference S3 URL in agent context. Saves bandwidth + ensures we still have the photo if user deletes it on WeChat.
- **Privacy**: never log message content in plaintext. Log only `(channelId, messageId, length, hasAttachment)` for observability.
- **Time zones**: store all timestamps in UTC; display in `consultant-cn` channel using user's WeChat-declared region (default Asia/Shanghai).

## Tech stack

- **Language**: TypeScript (matches `~/agent-teams` codebase)
- **Runtime**: deployed inside `~/agent-teams/adapters/wechat-cdc-bridge/` as a separate process, supervised by the same orchestrator
- **Queue**: Upstash Redis Streams (cheap, hosted, decent SLA)
- **Storage**: S3-compatible (Cloudflare R2 in HK or 阿里云 OSS in SG region)
- **Observability**: minimum `(messageId, channelId, direction, latency, status)` to OpenTelemetry → Honeycomb free tier

## Build sequence (1 week, ordered)

1. **Day 1-2**: WeCom webhook receiver + signature verification + attachment download. Smoke test with founder's personal WeCom.
2. **Day 3**: Channel mapping (WeChat openId ↔ Paperclip channelId) in Postgres. Auto-provision channel for first-time users.
3. **Day 4**: Outbound worker + idempotency layer + rate limit handling. Smoke test with mock messages.
4. **Day 5**: Integration with `consultant-cn` AGENTS.md flow — first real round-trip.
5. **Day 6**: Failure modes — WeCom downtime, rate limit storm, attachment expired, signature failure. Each gets a runbook.
6. **Day 7**: Load test (1000 inbound msg/min synthetic), instrument, polish.

## Test cases (write before implementing)

1. **Duplicate webhook**: same WeChat messageId arrives twice within 60s → only one IncomingChannelMessage published.
2. **Multi-agent race**: `consultant-cn` and `booking-ops` both call `sendToChannel` for the same channel within 100ms with different content → both deliver in order, no merging, no drop.
3. **WeCom 429**: outbound worker handles rate limit, retries with backoff, eventually delivers, never sends twice.
4. **WeChat user blocks the company account**: outbound 4xx, dead-lettered, ops page generated.
5. **Attachment expired before mirror**: graceful degradation, message delivered with text + attachment-unavailable note.
6. **Channel resolution race**: same first-time user sends 3 messages in quick succession → exactly one channel created, all 3 messages routed there.

## Out of scope for v1

- Voice → text transcription (M2+, when `recovery-90d` needs to handle voice memos)
- Video calls (defer; Tencent Meeting integration is a separate adapter)
- Group chats (M3+ for clinic-side group of clinic ops + KBeauty.ai liaison)
- Mini Program callback handling (separate work track for booking flow)

## Why this isn't an Agent

A bridge is infrastructure, not a decision-maker. It has no goal, no autonomy, no LLM. Modeling it as an agent would invite hallucinations into a critical message path — and would burden it with unnecessary context. It's a stateless (in business sense) router with a queue.
