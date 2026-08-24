# AWS serverless evaluation notes

Ask for or infer numbers. An architecture without traffic, payload size, and consistency is a sketch, not a design.

## Default shape

Start with the smallest path that fits:

- Synchronous HTTP + single-digit-second work: API Gateway (or existing ALB) → Lambda → one data store.
- Burst writes or work that can be async: API/event → SQS → Lambda. Visibility timeout ≥ function timeout; DLQ on the queue; partial-batch failure on the consumer.
- Fan-out notifications: SNS or EventBridge, not Lambda-to-Lambda invoke chains.
- Multi-step with compensation or human wait: Step Functions. A single Lambda with three sequential calls is not a state machine.

Do not add Cognito, EventBridge, Step Functions, or a second database "for completeness."

## Lambda and APIs

- Timeout, memory, and reserved concurrency must be explicit. Unbounded concurrency against a small RDS/Dynamo table is a self-inflicted outage.
- One responsibility per function at the deploy unit you already use (handler or small service). Do not invent a hexagonal folder tree for a 40-line handler.
- VPC only if the function must reach private resources. VPC without a need adds cold start and NAT cost.
- Idempotency on any retried entrypoint: API (idempotency key), SQS, EventBridge, Stream. Prefer conditional DynamoDB writes or an idempotency table over "hope the side effect is safe."

## Data

- DynamoDB: state the PK/SK and access patterns first. A GSI you cannot justify is a cost and consistency liability. Call out hot partitions when a key is low-cardinality (status, date, tenant-with-huge-volume).
- S3: versioning and a delete story if the data matters. No public ACLs. Presigned URLs for client uploads.
- Do not put a high-QPS, bursty Lambda fleet on an undersized RDS without a pool/proxy and a throttle story.

## Failure, IAM, ops

- Every async pipeline has a DLQ or a documented equivalent, plus an alarm on DLQ depth.
- Retries must be bounded. Duplicate delivery is normal; design for it.
- IAM: resource ARNs, verbs actually used, no `Action: '*'` / `Resource: '*'` on app roles. Execution role ≠ deploy role.
- Logs: structured JSON, request/correlation id, no secrets. Metrics: availability, latency (p50/p99), errors, throttles, iterator age / queue depth. Traces: one id across API → Lambda → downstream.
- IaC is the source of truth (SAM, CDK, Terraform — match the repo). Console-only resources are a finding.
- Cost: chatty sync Lambda-to-Lambda, always-on NAT, 30-day debug logs in prod, unused provisioned concurrency, oversized memory with no measurement.

If you cannot name the bottleneck a service is meant to remove, do not add the service.
