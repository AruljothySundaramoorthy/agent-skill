# AWS serverless architect examples

## Example 1 — smallest ingest path

**User:** Design serverless ingest for ~2k events/min, 10 KB payloads, at-least-once, ACK under 2s.

**Do:**

1. Requirements: ~33 events/s average, bursts unknown (assume 5×), at-least-once, ACK ≠ full processing.
2. Architecture: API Gateway HTTP → SQS → Lambda → DynamoDB. API ACK is enqueue; processing is async.
3. Why SQS: buffer + visibility timeout + DLQ. Why not Step Functions: one hop, no compensation.
4. Idempotency: `eventId` conditional `PutItem`.
5. IAM: `sqs:ReceiveMessage`/`DeleteMessage` on that queue ARN; `dynamodb:PutItem` on that table ARN.
6. Not added: Cognito (no user auth stated), EventBridge (single consumer).

## Example 2 — review without a redesign

**User:** Review `template.yaml` Lambda + DynamoDB.

**Do:** Keep the stack. Call out `PK=status` as a hot partition under load. Require a DLQ on the event source. Replace `Action: dynamodb:*` with the verbs the code uses.
