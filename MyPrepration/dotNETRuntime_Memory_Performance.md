
1. .NET Runtime, Memory, and Performance

At the senior level, interviewers test how you diagnose production bottlenecks and optimize resource consumption in cloud environments.
• How does .NET garbage collection behave in containerized environments (like ECS or EKS), and how do you prevent Out-Of-Memory (OOM) kills?
	• What to cover: Explain Server GC vs. Workstation GC (Server GC is default for multi-core containers and allocates large heaps per core, which can breach container memory limits). Mention configuring DOTNET_GCHeapHardLimit or using Dynamic Adaptation to Application Sizes (DATAS) to keep memory footprints predictable.
• How do you diagnose a CPU spike or memory leak in a live .NET microservice running on AWS without taking it down?
	• What to cover: Discuss using dotnet-counters for live metrics, dotnet-trace for CPU profiling, and dotnet-gcdump or dotnet-dump for heap analysis. Explain how to capture these artifacts inside a container and ship them to S3 for offline inspection.
• When would you use Span<T>, Memory<T>, or ArrayPool<T> in high-throughput APIs?
	• What to cover: Focus on reducing heap allocations and GC pressure when parsing large payloads, streams, or serialization buffers.

2. Serverless & Compute (.NET on AWS)

Questions here focus on trade-offs between compute models and mitigating .NET-specific overhead.
• How do you mitigate cold starts for a .NET Web API running on AWS Lambda?
	• What to cover: Explain why cold starts happen (container initialization + CLR startup + JIT compilation). Mention Native AOT (Ahead-of-Time compilation) to eliminate JIT overhead, ReadyToRun (R2R) images, SnapStart (if applicable to your runtime version), keeping dependencies minimal, and avoiding putting Lambdas inside a VPC unless necessary (or ensuring Hyperplane ENIs are warm).
• How do you run an ASP.NET Core Web API on AWS Lambda, and when is that a bad idea?
	• What to cover: Mention Amazon.Lambda.AspNetCoreServer.Hosting (AddAWSLambdaHosting). Explain that Lambda is great for spiky, event-driven, or low-to-moderate traffic, whereas ECS with Fargate is better for sustained high throughput, long-running background tasks, or WebSockets/SignalR where predictable latency matters.
• Compare AWS ECS (Fargate), EKS, and App Runner for hosting .NET microservices.
	• What to cover: Frame your choice around operational overhead vs. control—App Runner for simple, rapid container deployment; ECS Fargate for AWS-native orchestration without managing EC2 nodes; EKS when you need Kubernetes ecosystem portability or complex multi-tenant workloads.

3. Cloud Architecture & Distributed Messaging

Senior engineers are expected to design resilient, decoupled systems that handle partial failures gracefully.
• Compare Amazon SQS, SNS, and EventBridge. How would you build an event-driven order processing system in .NET?
	• What to cover: SQS for point-to-point decoupling and load leveling (with Dead Letter Queues for poison messages); SNS for high-throughput pub/sub fan-out; EventBridge for schema-based routing and SaaS/cross-account event buses. Mention using AWS.Messaging or MassTransit in .NET, and implementing idempotency (e.g., tracking processed message IDs in DynamoDB) since SQS standard queues guarantee at-least-once delivery.
• How do you implement distributed caching and session management for scaled-out .NET APIs on AWS?
	• What to cover: Explain why in-memory caching (IMemoryCache) breaks across multiple containers/instances. Discuss integrating Amazon ElastiCache (Redis) via IDistributedCache, handling cache stampedes, and using Data Protection keys stored in S3 or Parameter Store so antiforgery tokens and auth cookies work across all nodes.
• How do you handle database connection pooling when scaling .NET Lambdas or microservices against Amazon RDS?
	• What to cover: Explain how sudden Lambda concurrency spikes can exhaust PostgreSQL/SQL Server max_connections. Recommend Amazon RDS Proxy to pool and share database connections, alongside Entity Framework Core's AddDbContextPool.

4. Security, Configuration & Observability

Interviewers look for production readiness and adherence to the principle of least privilege.
• How do you manage application secrets and configuration across environments in .NET without hardcoding credentials?
	• What to cover: Use IAM Roles (for ECS tasks, EC2 instances, or Lambda functions) so the AWS SDK automatically authenticates without access keys. Use AWS Secrets Manager (with automatic rotation) for database credentials and Systems Manager Parameter Store for non-sensitive config, wired directly into IConfiguration via Amazon.Extensions.Configuration.SystemsManager.
• How do you implement end-to-end distributed tracing and structured logging for a .NET system on AWS?
	• What to cover: Explain using OpenTelemetry (or AWS X-Ray) to propagate trace context across HTTP calls and SQS/SNS messages, paired with structured JSON logging (Serilog) outputting to Amazon CloudWatch Logs with correlation IDs.
• Walk through securing a public-facing .NET API on AWS from the edge to the database.
	• What to cover: Defense in depth—Route 53 + CloudFront + AWS WAF at the edge; ALB or API Gateway with TLS certificates from ACM; authentication via Amazon Cognito or an OIDC provider validated via ASP.NET Core JWT Bearer middleware; private subnets with Security Groups restricting traffic; and encryption at rest via AWS KMS.

5. Scenario / System Design Prompts to Practice

Be prepared to whiteboard or talk through open-ended architectural prompts:
1. "Design a multi-tenant SaaS reporting service in .NET that generates large PDF/Excel files asynchronously and notifies users upon completion." (Tests S3 pre-signed URLs, SQS, background workers, and SignalR/WebSockets).
2. "We are migrating a legacy monolithic .NET Framework 4.8 app running on on-prem Windows servers to AWS. How do you plan the migration and modernization?" (Tests Strangler Fig pattern, EC2 Lift-and-Shift vs. porting to .NET 8/9/10 on Linux containers, and database migration with AWS DMS).