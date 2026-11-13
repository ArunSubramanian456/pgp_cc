
# Topic and Queue - An Overview
---


- **Purpose of SNS**
  - SNS is a **notification-focused**, event-driven service.
  - It’s used to react to events across your application and infrastructure—anything operationally or functionally important (e.g., EC2 events, user actions, failed jobs).

- **Push-based delivery model**
  - SNS is **push**, not pull: when a message is published, SNS immediately sends it to all configured subscribers.
  - Supported endpoints include:
    - HTTP/HTTPS endpoints
    - Lambda functions
    - Email
    - Mobile push / SMS
    - SQS queues
  - Example: An **S3 file upload** can publish to SNS, which then triggers a **Lambda** to process the file right away.

- **Use for critical, time-sensitive events**
  - SNS is valuable for **fast visibility** into important events.
  - In the context of **Auto Scaling**:
    - CloudWatch alarms can publish to SNS when thresholds are breached.
    - Auto Scaling actions (scale out/in) can also send success/failure notifications.
    - These can go to email or other channels to know **when scaling kicked in and what happened**.

- **SNS vs SQS vs Amazon MQ**
  - **SNS**:
    - Publish–subscribe model using **topics** and **subscribers**.
    - **Push-based** delivery.
  - **SQS**:
    - **Queue** service, **pull-based**.
    - Consumers (e.g., Java/Python programs) **poll** for messages.
    - Messages are stored until retrieved, enabling decoupling and buffering.
  - **Amazon MQ**:
    - Managed broker supporting **standard messaging protocols/APIs** (compatible with Apache ActiveMQ-style middleware).
    - Targeted at **enterprise migrations** where existing apps are tightly coupled to traditional messaging systems, so they can move with minimal code change.

- **Operational characteristics**
  - SNS, SQS, and Amazon MQ are all **managed services**.
  - They can be provisioned and integrated via **AWS Console, CLI, or APIs**, reducing operational overhead while simplifying communication patterns in cloud-native and migrated applications.

---

# SNS Feature illustration

---

The video explains how SNS topics enable flexible publish–subscribe messaging patterns, and how its features ensure reliability, correctness, selective delivery, and security.

**1. Core Model: Topics and Publish–Subscribe**

- Publishers (AWS services, internal apps, third-party systems) send messages to an **SNS topic**, not directly to consumers.
- The topic then **fanouts** messages to one or many subscribers:
  - Application-to-application: Lambda, SQS, HTTP/HTTPS endpoints, etc.
  - Application-to-person: Mobile push, SMS, email.

This decouples producers and consumers and supports both system automation and human notifications from the same mechanism.

**2. Architectural Patterns**

- **Fanout (app-to-app)**  
  - One message (e.g., a price update) can trigger multiple workflows in parallel:
    - Lambda for real-time processing
    - SQS for buffering/batch processing
    - HTTP endpoints for external systems
- **Notifications (app-to-person)**  
  - The same topic can send alerts or updates to:
    - Mobile/push notifications
    - SMS
    - Email

**3. Reliability & Correctness Features**

- **FIFO topics (ordered delivery)**
  - Guarantee **message order** and **exactly-once processing** within a FIFO topic.
  - Example: price updates to wholesale/retail systems must not arrive out of order (no old higher-priced update after a new lower-priced one).
  - Trade-off: stricter guarantees → potentially reduced throughput.

- **Message deduplication**
  - Protects against duplicate production from retries or network issues.
  - Works via:
    - Content-based deduplication (hash of the message body).
    - Explicit **deduplication ID**: messages with same ID in a time window are treated as duplicates and delivered once.

- **Message grouping**
  - Preserve order **per group** (e.g., per product ID), while different groups can be processed in parallel.
  - Balances ordering guarantees with scalability.

**4. Selective Delivery with Filter Policies**

- JSON **subscription filter policies** let each subscriber define what they want to receive.
- Rules:
  - Different attributes in the policy act like **AND**.
  - Multiple values within one attribute act like **OR**.
- Capabilities:
  - Filter on store, event type, customer interest, etc.
  - Use numeric filters (e.g., `price > 100`).
  - Drop messages missing required attributes.
- Result: subscribers only receive relevant messages, reducing noise and processing cost.

**5. HTTP/HTTPS Reliability: Retries & Backoff**

- For HTTP/HTTPS subscribers, SNS supports **configurable retry policies**:
  - Immediate retries (initial quick attempts)
  - Pre–back-off delay
  - Exponential backoff phase
  - Fixed-interval retries
- This helps temporarily unhealthy endpoints recover without being overloaded or losing messages.

**6. Security & Access Control**

- **Topic policies** control:
  - Who is allowed to **publish** to the topic (e.g., only a specific S3 bucket or service).
  - What SNS is allowed to do when delivering to targets (e.g., permission to send to a specific SQS queue).
- This enforces **least privilege**, ensuring only authorized publishers and delivery actions are permitted.

---

# SNS Demo

--- 

**1. Creating the SNS Topic**

- In the AWS Console, the flow starts by:
  - Navigating to **Amazon SNS → Topics → Create topic**.
  - Creating a **standard topic** named `content-topic`.
- Key configuration points highlighted:
  - **Encryption (SSE)**:
    - Can be enabled with your own KMS key or an AWS-managed key.
    - Left **disabled** here to keep the demo simple.
  - **Access policies**:
    - Control **who can publish** to the topic.
    - Important for governance and preventing unauthorized or noisy publishers.
  - **Delivery retry settings**:
    - Especially relevant for **HTTP/HTTPS** endpoints.
    - Configurable via **JSON policies** defining retry behavior.
  - **Delivery status logging**:
    - Lets you see whether messages were delivered successfully.
    - Helps debug failures (why a message didn’t arrive).
  - **Tagging**:
    - Add key–value tags to organize and manage topics (e.g., cost allocation, ownership).

**2. Creating and Confirming a Subscription**

- After creating the topic, the video shows how to:
  - Create a **subscription** by choosing:
    - The **topic ARN** (the `content-topic` just created).
    - A **protocol** (here, `email`).
    - A **target** (a test email address).
- Additional subscription options mentioned:
  - **Subscription filters**:
    - Allow selective delivery based on message attributes.
  - **Redrive (dead-letter queue)**:
    - Failed deliveries can be routed to an **SQS dead-letter queue** for later analysis or retry.
- **Confirmation process**:
  - Initially, the subscription is **“Pending confirmation”**.
  - An email is sent with a **“Confirm subscription”** link.
  - After clicking it, the console shows the status as **“Confirmed”**.
  - For **HTTP/HTTPS endpoints**, confirmation must be handled programmatically:
    - The endpoint receives a confirmation request and must respond with HTTP **200** to confirm.

**3. Publishing and Verifying a Test Message**

- With the topic and subscription ready, the video publishes a message:
  - Adds a **subject** (e.g., “Test message”).
  - Notes that **TTL (time-to-live)** applies only to **mobile endpoints**, not email.
  - Demonstrates **target-specific message formatting**:
    - You can provide **JSON** with protocol-specific payloads plus a **default** message.
- Delivery verification:
  - The test email arrives in the inbox containing the published message.
  - This confirms the end-to-end flow:
    1. Topic created  
    2. Subscription added and confirmed  
    3. Message published  
    4. Notification successfully delivered

Overall, the exercise shows SNS as a simple but powerful, decoupled integration layer—tying together applications and users via topics, subscriptions, and configurable security, reliability, and logging controls.

---

# SQS

---

**1. Core SQS Queue Behavior**

- A queue is configured with:
  - **Retention period** (e.g., 1 day): how long messages can remain in the queue before expiring.
  - **Visibility timeout** (e.g., 30 seconds): how long a message is hidden after a consumer retrieves it, giving time to process and delete it.
- A **producer** sends messages to an SQS queue named `content`.
- **Consumers** (e.g., EC2 instances in any language using AWS SDKs) poll SQS for messages to process.

**2. Elastic Scaling with Auto Scaling Groups**

- As message volume rises, a single consumer cannot keep up.
- Consumers are run in an **Auto Scaling group**:
  - Scale **out** when message load increases.
  - Scale **in** when load decreases.
- This is presented as a **general scaling pattern**, not just for web servers or HTTP traffic.

**3. Real-World Scenario: Accounting Invoices**

- Example: an accounting firm where customers upload invoices to S3.
  - Normal days: steady load.
  - Quarter-end: sharp spike in invoice volume.
- Problem: **format-dependent processing**.
  - If a customer changes invoice layout (fields move, extra columns, etc.), consumer code may:
    - Throw errors.
    - Fail to delete messages.
    - Cause a **backlog** in the main queue.

**4. Handling Failures with Dead-Letter Queues (DLQs)**

- To prevent “bad” messages from blocking good ones:
  - A **dead-letter queue** (ReDrive queue) is configured.
  - Messages that repeatedly fail processing are moved from the main queue to the **DLQ**.
- This isolates problematic messages and keeps the primary “happy path” flowing.

**5. Two-Path Architecture: Happy Path & Exception Path**

- The system is split into two independently scalable paths:
  - **Happy Path**:
    - Auto Scaling group of consumers reading from the **main SQS queue**.
    - Handles normal, correctly formatted invoices.
  - **Exception Path**:
    - Separate consumer group reading from the **DLQ**.
    - Focuses on diagnosing why messages failed.
    - After analysis, this path can:
      - Use **SNS** to **notify customers** about the formatting issue.
      - Remove or resolve the message from the DLQ.
- This creates an **automated feedback loop** with minimal human intervention, keeping the core system healthy while exceptions are handled systematically.

**6. Cost Awareness and SQS Pricing**

- **Pay-per-use model**:
  - You pay per **request**, not per running server.
- **Standard vs FIFO queues**:
  - **Standard**:
    - Cheaper.
    - Very high throughput.
    - Best-effort ordering, at-least-once delivery.
  - **FIFO**:
    - More expensive.
    - Lower throughput.
    - Guarantees ordering and exactly-once processing.
- **Request billing & payload chunking**:
  - Each **64 KB** chunk of payload counts as **one request**.
  - Example: a **256 KB** message is billed as **4 requests**.
- The video stresses understanding these details to avoid cost surprises while scaling.

---

# Overview of CloudWatch

--- 

**1. What CloudWatch Is and Why It Exists**

- CloudWatch is AWS’s **central monitoring service** for:
  - Metrics (CPU, memory, I/O, etc.)
  - Logs (application logs, system logs)
- It integrates with **most AWS services**—both managed services and infrastructure (like EC2).
- Goal: a **single, unified monitoring model** instead of separate tools and approaches per service.

**2. Default vs Advanced Monitoring**

- **Default (free) monitoring**:
  - Provided out-of-the-box for many services (e.g., EC2, databases).
  - Metrics typically collected at about **5-minute intervals**.
  - Good for basic visibility when you don’t need very fine-grained detail.
- **Advanced (paid) monitoring**:
  - Higher-frequency metrics, sometimes down to **seconds**.
  - Lets you **detect issues faster** (e.g., sharp CPU spikes).
  - Costs vary by resource and metric resolution.

**3. Centralized Dashboards and Log Organization**

- CloudWatch offers **dashboards** to view data from many resources together:
  - EC2, databases, and other services on a single screen.
- Logs are grouped into **log groups**, which you can structure flexibly:
  - Per-instance groups (e.g., one log group per EC2 instance).
  - Per-application or per-database groups (e.g., one for each of five databases).
- This helps keep logs **organized, targeted, and manageable**.

**4. Extending Logs Beyond CloudWatch**

- Logs in CloudWatch can be **exported to S3**, which enables:
  - **Athena** queries over historical logs stored in S3.
  - Feeding logs into a **search engine** (e.g., Elasticsearch/OpenSearch) via triggers.
  - Loading into **Redshift** or other data warehouses for deeper analytics.
- This turns CloudWatch into a **front door** for a broader analytics ecosystem.

**5. Automation with Alarms and Alerts**

- CloudWatch **alarms** watch metrics against thresholds and can:
  - Trigger scaling actions for **Auto Scaling Groups** (e.g., CPU utilization too high → add instances).
  - Fire actions on databases or other services, like starting data extraction or maintenance jobs.
- This enables **event-driven operations**: metrics → alarms → automated actions or notifications.

**6. “No-Effort” and Custom Monitoring**

- Many metrics are **available by default** with almost no setup, giving you baseline visibility.
- For **custom workloads**, you can use the **CloudWatch agent on EC2** to:
  - Collect additional metrics and **custom log files** from many instances.
  - Centralize them in CloudWatch for unified analysis and alerting.

---

# CloudWatch Demo

---

The video presents CloudWatch as a full operational hub for AWS: from raw metrics and logs to automated responses, tracing, and dashboards, all via the (new) console interface.

**1. Alarms: Metrics → Action (Elasticity & Health)**  
- Alarms watch metrics such as:
  - EC2 CPU, network, or Application Load Balancer/target group metrics (e.g., pending requests).
- They:
  - Trigger **scaling policies** (add/remove instances).
  - Provide a **state view** (OK/ALARM/INSUFFICIENT_DATA) for quick health checks.

**2. Logs & “Self-Defending” Infrastructure**

- **Log groups** are the main organizing unit.
- Operational controls:
  - **Retention settings** to avoid unbounded log growth.
  - **Subscription filters** to stream logs or trigger automation.
- Pattern with **CloudTrail logs**:
  - Detect events like **EC2 instance creation** via filters.
  - Invoke **Lambda** to enforce policy (e.g., terminate unauthorized instances).
  - This creates a form of **self-defending infrastructure**.

**3. CloudWatch Logs Insights: Querying at Scale**

- Used to run queries against logs, especially **VPC Flow Logs**.
- Example query:
  - Find top 20 source IPs with **rejected TCP connections** → spot brute-force or scanning behavior.
- These analytics can be automated:
  - Lambda calls **CloudWatch Logs Insights APIs**.
  - Based on results, apply mitigations:
    - Update **VPC/EC2 Network ACLs**.
    - Adjust **WAF rules** dynamically.

**4. Metrics, Dashboards, and Events (EventBridge)**

- **Metrics + Dashboards**:
  - Visualize performance across many services in one place.
  - Dashboards can be auto-refreshed, but refresh frequency has **cost implications**.
- **EventBridge** (evolving from CloudWatch Events):
  - Handles scheduled events (cron-like) and event routing.
  - Supports:
    - Cross-service integrations.
    - **Third-party** and **cross-account** event flows.
  - Used to wire CloudWatch insights into broader workflows.

**5. Tracing, Containers, and Synthetic Monitoring**

- **ServiceLens / AWS X-Ray**:
  - Distributed tracing across microservices.
  - Example: simple Python Flask app with X-Ray instrumentation to visualize request paths and latencies.
- **Container Insights**:
  - Observability for containerized workloads (e.g., ECS/EKS clusters).
- **Synthetics**:
  - Synthetic canaries that proactively hit URLs or endpoints.
  - Detect issues before real users are impacted.

**6. Cost Awareness & Right-Sizing Observability**

- The video cautions about **over-monitoring**:
  - Frequent dashboard refreshes and heavy use of advanced features can add cost.
- Recommendation:
  - Tune retention, refresh intervals, and query frequency.
  - Balance **actionable visibility** with **cost control**.

Overall, CloudWatch is framed as a layered observability and automation platform: collect (metrics/logs), analyze (Insights, tracing), decide (alarms, queries), and act (Lambda, EventBridge, ACL/WAF updates) to keep AWS workloads healthy, secure, and cost-efficient.

--- 

# RDS with Elasticache

--- 

### 1. From Traditional DBAs to Managed RDS

- Historically, DBAs handled:
  - Health checks, patching, backups, recovery
  - Security configuration
  - Log review and performance monitoring
- **Amazon RDS** is introduced as a managed service that:
  - Standardizes these tasks via the AWS console (instances, clusters, snapshots, events).
  - Integrates with **CloudWatch** for monitoring.
  - Offloads a large portion of routine operational work.

---

### 2. Creating and Configuring an RDS MySQL Instance

The video creates a **MySQL RDS instance** and explains key decisions:

- **Engine & Licensing**
  - Choose engine (e.g., MySQL) and licensing model:
    - Open-source engines vs commercial “Bring Your Own License” (BYOL).

- **Compute & Storage**
  - **Instance size**: CPU/RAM sizing and the need for **vertical scaling** in relational systems.
  - **Storage**:
    - SSD-backed volumes.
    - IOPS tradeoffs (performance vs cost).

- **Networking & Security**
  - VPC and subnet selection.
  - **Public access** vs private.
  - Security groups (e.g., allowing MySQL on port **3306**).

- **Reliability & Maintenance Settings**
  - **Backups**:
    - Automated backup retention (0–35 days).
    - Backup windows in UTC.
  - **Monitoring**:
    - Enhanced monitoring with finer-grain metrics.
    - Log export to **CloudWatch Logs**.
  - **Maintenance**:
    - Maintenance windows.
    - Automatic minor version upgrades.

These show how RDS bakes in operational best practices with tunable knobs.

---

### 3. High Availability and Scaling: Multi-AZ & Read Replicas

- **Multi-AZ (High Availability)**
  - Synchronous replication between **primary** and **standby** in the same region.
  - Used for **failover**, not for read scaling:
    - The standby does **not** serve reads.
  - Protects against instance / AZ failures.

- **Read Replicas (Scaling & Cross-Region Resilience)**
  - **Asynchronous** replication from primary to read replicas.
  - Good for **read scaling** and **cross-region** redundancy.
  - Involves replication lag (Δt); data is eventually consistent, not instant.
  - Example: creating a **cross-region read replica** in us-east-1 (N. Virginia):
    - Initial data transfer uses a **snapshot**, then ongoing replication.

---

### 4. Application Integration Workflow

The video then connects the database to actual applications:

- **SQL Client Access**
  - Connect to the RDS MySQL instance using standard SQL tools.
  - Load a dataset (~300,000 records) to simulate real workload.

- **Access from an EC2 Application**
  - EC2-hosted Python app using `mysql-connector` to:
    - Connect to RDS via its endpoint.
    - Run queries against the loaded dataset.

---

### 5. Offloading Load with ElastiCache (Redis) – Cache-Aside Pattern

To improve performance and reduce database load:

- **ElastiCache (Redis)** is introduced.
- Implements a **cache-aside** pattern:
  - App checks **Redis** first.
  - On cache miss:
    - Fetch from RDS.
    - Store result in Redis for future requests.
- Concepts covered:
  - **TTL** and **LRU** eviction to control cache size and staleness.
  - Serialization (e.g., using **pickle**) to store objects in Redis.

This shows how RDS + ElastiCache together improve scalability and response times.

---

### 6. Cross-Region Recovery and Promoting Replicas

- The primary RDS instance is **deleted** to simulate region-level impact.
- The previously created **cross-region read replica** is promoted to a **standalone database**.
- Key operational point:
  - The app must be prepared to **switch endpoints** (DNS/connection strings) to the new primary in the other region.
  - This is crucial for disaster recovery strategies.

---

### 7. Overall Architecture Goal

The video’s overarching message:

- Use **managed services**:
  - **RDS** for automated relational database operations (backups, patching, HA, monitoring).
  - **ElastiCache (Redis)** for performance and load reduction.
- Combine them to build:
  - **Resilient** (Multi-AZ, cross-region replicas).
  - **Scalable** (read replicas, cache).
  - **Operationally streamlined** architectures.
- Let teams focus on **application logic** instead of low-level database infrastructure and maintenance.

---

# Introduction to Serverless

---

The video explains serverless computing in AWS, focusing on Lambda functions, how they’re deployed, how they’re priced, and how they’re orchestrated with Step Functions.

**1. What “Serverless” Really Means**

- Teams **deploy code**, not servers or runtimes.
- The cloud provider (AWS) handles:
  - Infrastructure and OS
  - Execution environment/runtime
  - Elasticity/scaling behavior
  - Much of the operational overhead and versioning
- The practical focus is on **functions** as the main serverless unit.

**2. Functions vs Applications, and AWS Lambda**

- An **application** is made of multiple modules/classes.
- **Functions** are the smallest unit of work inside those modules.
- AWS’s serverless compute service is **AWS Lambda**.
- Clarification: the name “Lambda” is unrelated to:
  - Lambda architecture
  - Language-level lambda expressions

**3. Ways to Deploy Lambda Functions**

Lambda supports different workflows, from simple to fully automated:

- **In-console editing**
  - Write and edit simple functions directly in the AWS Console editor.
- **IDE-based development**
  - Develop in an IDE (e.g., Eclipse), then push code to Lambda.
- **Packaging with dependencies**
  - For functions needing third-party libraries:
    - Package code + dependencies (ZIP/container image).
    - Deploy via **CLI** or tooling, details differ by language.
- **CI/CD pipelines**
  - Mature setups use CI/CD to:
    - Build artifacts.
    - Package them properly.
    - Automatically deploy to Lambda as part of a pipeline.

**4. Pricing: Pay for Execution, Not Servers**

Because Lambda runs on ephemeral, provider-managed containers, traditional EC2-style pricing (per instance-hour) doesn’t fit. Instead, pricing is based on:

- **Execution time** (duration per invocation).
- **Allocated memory** during execution.
- **Number of invocations**.
- **Data processed** (stored/transferred where applicable).

At the time discussed, there may be:
- A **free tier** (e.g., first 1 million requests free).
- Beyond that, charges in **fine-grained increments** of time and requests.

**5. Composing Functions with AWS Step Functions**

- Lambda functions are small, discrete units; many real workflows span multiple steps.
- **AWS Step Functions** provide orchestration using **state machines**:
  - Chain multiple Lambdas and services into end-to-end workflows.
  - Support branching, retries, and long-running processes.
- Positioned as core tooling for:
  - **Distributed applications**
  - **Microservices architectures**

Overall, the video frames serverless (Lambda + Step Functions) as a shift from managing servers to managing **code and workflows**, with AWS handling infrastructure, scaling, and much of the operational complexity, and pricing aligned to actual function usage.

---

# Packing a Function & Dependencies

---

The video explains how to reliably *package* serverless functions (mainly for AWS Lambda) so that they have everything they need to run at invocation time, across different runtimes.

---

### 1. Why Packaging Matters for Serverless

- Lambda functions run inside **ephemeral, runtime-specific containers** created by AWS.
- These containers **do not install dependencies on the fly**.
- Therefore, your **deployment package** (usually a `.zip` or `.jar`) must be:
  - **Self-contained**: includes function code + all required libraries.
  - **Ready-to-run** the moment it is loaded into the container.

This makes packaging a reliability discipline: mistakes in packaging often surface as runtime failures.

---

### 2. Runtime Differences, Same Goal

- Packaging details differ by language/runtime (Python vs Java, etc.), but the **core objective is identical**:
  - Ensure the runtime has **all code and dependencies** available and readable.
- A key operational risk: **file permissions**.
  - Overly restrictive read permissions (e.g., only owner can read: `-r--------`) can cause failures when Lambda tries to load files.
  - You must ensure files are **globally readable** where needed.
  - AWS docs provide:
    - Required permission patterns.
    - Example commands (including recursive chmod).
    - Notes on platform differences (e.g., macOS specifics).

---

### 3. Python Packaging Scenarios

**Scenario A: Only Using Built-In AWS SDKs**

- If your function only uses AWS-managed SDKs (e.g., to talk to Kinesis, SES, DynamoDB) that the Lambda runtime already includes:
  - **No extra bundling** is required.
  - You can:
    - Write code directly in the Lambda console UI.
    - Deploy without additional packaging steps.
  - This is ideal for “pure cloud-native” functions with **zero external dependencies**.

**Scenario B: External Libraries or AWS CLI Usage**

- When you need third-party or OS-level tools (e.g., image processing libraries, AWS CLI usage):
  - You must create an **explicit deployment package**:

    1. Create a **project directory**.
    2. Put your `.py` files at the **root** of that directory.
    3. Use `pip` to install dependencies **into that same directory** (no virtualenv inside Lambda):
       - e.g., `pip install <lib> -t .`
    4. Ensure correct **file permissions** (globally readable as needed).
    5. **Zip the contents** (not the parent directory itself, depending on docs).
    6. Upload the `.zip`:
       - Directly through the Lambda console, or
       - Via S3 and point Lambda at the S3 object.

This guarantees that when Lambda mounts your code, all required Python modules are available.
Refer to https://docs.aws.amazon.com/lambda/latest/dg/python-package.html

---

### 4. Java Packaging Strategies

For Java, you have two main approaches:

- **Fat/uber JAR**:
  - Bundle application classes **and all dependencies** into a single large `.jar`.
  - Deploy that single jar as the Lambda artifact.

- **JAR + dependencies directory (ZIP)**:
  - Have a primary, small jar (e.g., “S3 interact” ~5.4 KB).
  - Package it together with a `/lib` or similar directory containing dependency jars.
  - Zip the main jar + dependency directory and deploy the resulting `.zip`.
  - Refer to https://docs.aws.amazon.com/lambda/latest/dg/java-package.html

Again, the runtime must see all required classes on its classpath at invocation time.

---

### 5. Language-Agnostic Rule

Across Python, Java, and other runtimes, the unifying principle is:

> **Deploy code and all dependencies together in a single deployment artifact that the Lambda runtime can execute immediately.**

- The format (`.zip`, `.jar`, fat jar, etc.) and build steps vary by language.
- Permissions and packaging layout must follow AWS documentation.
- But the goal never changes: **no missing libraries, no runtime downloads, no surprises at invocation.**

---

# Lambda Invocation types

---

The video explains how Lambda *invocation type* (synchronous vs asynchronous) shapes business process flow, responsiveness, and error handling—not just technical behavior.
Refer to https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html
---

### 1. Two Invocation Types: Synchronous vs Asynchronous

- **Synchronous invocation**
  - Caller **waits for the result**.
  - Used when the response is needed immediately to continue the workflow.
- **Asynchronous invocation**
  - Caller **fires and doesn’t wait** (fire-and-forget).
  - Lambda runs later; the caller doesn’t directly see success/failure.
  - Requires separate handling of **state** and **results** (e.g., via state machines or follow-up processes).

These semantics determine whether a business process is blocking or non-blocking and how you design error flows.

---

### 2. On-Demand Invocation (Caller Controls the Mode)

When you invoke Lambda **directly**, you can choose the invocation type:

1. **Application code → Lambda**
   - Example: a web app on **Elastic Beanstalk** offloads business logic to Lambda functions.
   - This supports:
     - Moving toward **microservices** and **cloud-native** designs.
     - A web tier that calls discrete functions for specific tasks.
   - The application decides:
     - **Synchronous**: must wait for Lambda’s result before responding to the user.
     - **Asynchronous**: can trigger work and continue; results are handled later.
       - Implies:
         - Tracking state elsewhere (e.g., a **state machine** via Step Functions).
         - Integrating results through an alternate process path.

2. **Manual invocation (e.g., AWS CLI)**
   - For testing or ad-hoc runs.
   - You explicitly choose sync or async behavior in the CLI/API.

---

### 3. Event-Driven Integrations (Mode is Predefined)

When other AWS services invoke Lambda as **event sources**, the invocation type is **fixed** by the service; you cannot override it.

Examples:

- **S3 events → Lambda**
  - Always **asynchronous**.
  - S3 does *not* wait to know if:
    - Lambda succeeded
    - Failed
    - Errored
    - Timed out

- **Cognito triggers → Lambda**
  - Always **synchronous**.
  - Authentication needs an immediate allow/deny decision, so Cognito waits for Lambda’s result.

- **Poll-based services (Kinesis, SQS)**
  - Treated as **synchronous** in behavior:
    - Lambda polls messages, processes them, and the poll/process loop **depends on** that work completing.
    - The processing result affects how the polling workflow continues (e.g., delete from queue, retry, etc.).

---

### 4. Why Invocation Semantics Matter

Choosing—and understanding—invocation type early is critical because it determines:

- Whether callers **block** or continue immediately.
- How and where you **track state** and **correlate results**.
- How you design **error handling**, retries, and compensating actions.
- The broader **business process structure**:
  - Inline request–response vs.
  - Event-driven, eventually consistent workflows.

In short, invocation type is a core design decision for Lambda-based systems, directly shaping end-to-end process behavior and architecture.

---

# Lambda Console Demo

---
### Lambda Console demo, step by step

1. **Choose how to create the function.** The console offers authoring from scratch, blueprints, or applications from the Serverless Application Repository. The demo chooses **Author from scratch**.

2. **Select a runtime and create the function.** Node.js is used because it supports inline editing in the console. Java projects commonly require packaging and uploading an artifact such as a JAR.

3. **Create or select an execution role.** Lambda needs an IAM role to run and access other AWS services. The demo role includes CloudWatch logging permissions; it is later extended for S3 access. In production, grant only the specific permissions required rather than broad access such as `AmazonS3FullAccess`.

4. **Write a simple echo function.** The function returns the input event, demonstrating how Lambda receives event data. The code view also shows the handler’s event, context, and callback model. In AWS Lambda, the handler is the entry point, while event and context are arguments passed to it.
```javascript
exports.handler = async (event, context) => {
  console.log(event);
  console.log(context.awsRequestId);

  return { statusCode: 200, body: "Done" };
};
```
• Handler: The function Lambda calls when an invocation starts. For a file named index.js with an exported function named handler, the handler setting is typically index.handler (file.function).
• event: The input data for this invocation. Its structure depends on the caller—for example, an API request, an S3 upload notification, or a test event.
• context: Runtime information about the invocation and function, such as the request ID, function name, memory limit, and remaining execution time. It’s useful for logging and runtime decisions, but it is not the event’s input data.

In short: the handler processes the event, and context provides information about the running invocation.

5. **Explore the Designer view.** Use it to see the function’s triggers and connected AWS resources.

6. **Configure environment variables.** Store configuration—such as bucket or DynamoDB table names—outside the code instead of hardcoding it. KMS encryption can protect sensitive values.

7. **Set performance limits.** Configure memory and timeout based on the function’s workload. More memory also provides more CPU, so adjust and test for suitable performance.

8. **Review operational settings.** Consider VPC access for private-resource connectivity, X-Ray tracing, concurrency limits or throttling, and CloudTrail for auditing changes and activity.

- **VPC integration**:
  - Option to run Lambda in a VPC for compliance / isolation and access to private resources.
- **Tracing with X-Ray**:
  - Can be enabled for distributed tracing and performance insight.
- **Concurrency controls**:
  - Default unreserved concurrency quota (e.g., **1000** concurrent executions).
  - Ability to set **limits** for specific functions (emergency throttling or isolation).
- **CloudTrail logging**:
  - Records who invoked/configured functions and when.
  - Supports audit, compliance, and forensic analysis.

Overall, the video uses a simple Node.js echo function to teach how to create a Lambda, assign and extend its IAM role, configure runtime and environment settings, and apply operational controls—foundational skills for building real serverless applications on AWS.


## Configure a test event and test the lambda Function

1. **Edit the Lambda code** to include the incoming event in its response instead of returning a fixed greeting.
2. **Create a test event** in the console. Use valid JSON that represents the input you want to test, such as an S3 `PUT` event.
3. **Name and save the test event**, following the console’s naming rules.
4. **Run the test** and confirm the output includes the supplied event data.
5. **Review the execution report** for request ID, duration, billed duration, and memory usage.
6. **Adjust memory if needed**—the video tests 128 MB—and run the function again to compare usage.
7. **Check CloudWatch logs** and add `console.log` statements to capture useful debugging information.
8. **For production, configure an event trigger** and use the Lambda monitoring dashboard or X-Ray to observe invocations, latency, and traces.


## Event driven integration between AWS S3 and AWS Lambda

### S3 → Lambda integration with sample code

1. **Create an S3 bucket** in the same Region as the Lambda function. Bucket names must be globally unique.

2. **Add the S3 trigger**  
   In the S3 bucket’s **Properties → Event notifications**, create a notification for object uploads (`PUT` / `ObjectCreated:Put`) and select your Lambda function. The console sets up the permission for S3 to invoke Lambda.

   To avoid an invocation loop, don’t have the function write files back to the same bucket and prefix that triggers it—or configure a separate output prefix.

3. **Log and inspect the event**  
   This Node.js handler logs the event as readable JSON and extracts each uploaded object’s bucket and key:

   ```javascript
   exports.handler = async (event, context) => {
     console.log("Request ID:", context.awsRequestId);
     console.log("S3 event:", JSON.stringify(event, null, 2));

     for (const record of event.Records ?? []) {
       const bucket = record.s3.bucket.name;
       // S3 event object keys are URL-encoded; "+" represents a space.
       const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));

       console.log(`Uploaded object: s3://${bucket}/${key}`);
     }

     return { processedRecords: event.Records?.length ?? 0 };
   };
   ```

4. **Test with a sample event**  
   In Lambda, create a test event using an S3 `Put` payload like this:

   ```json
   {
     "Records": [
       {
         "eventSource": "aws:s3",
         "eventName": "ObjectCreated:Put",
         "awsRegion": "us-west-2",
         "s3": {
           "bucket": {
             "name": "sourcebucket"
           },
           "object": {
             "key": "HappyFace.jpg",
             "size": 1024
           }
         }
       }
     ]
   }
   ```

   Run the test and review the function output and logs.

5. **Verify with a real upload**  
   Upload a file to the configured bucket and check the Lambda **Monitor → CloudWatch Logs**. Real S3 event details can vary—for example, depending on bucket versioning—so inspect the actual event before relying on specific fields.


## Biz process S3, Lambda, SES, JS Code walkthrough

## S3 upload email notification: steps and code

### 1. Prepare SES email identities

In Amazon SES, verify the sender address (and, if your SES account is still in the **sandbox**, the recipient address too). Use the same SES Region in which your Lambda sends email—for example, `us-west-2`.

### 2. Give the Lambda role permission to send email

Attach a policy to the function’s execution role that permits `ses:SendEmail`. Prefer limiting it to your verified SES identity rather than granting full SES access. For example, replace the account and identity values below:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "ses:SendEmail",
    "Resource": "arn:aws:ses:us-west-2:123456789012:identity/example.com"
  }]
}
```

The role also needs the usual CloudWatch Logs permissions so you can inspect execution logs.

### 3. Configure Lambda environment variables

Set these in the Lambda function’s **Configuration → Environment variables**:

```text
SES_FROM=verified-sender@example.com
SES_TO=verified-recipient@example.com
```

### 4. Parse the S3 event and send an email

This Node.js example uses AWS SDK for JavaScript v3. Include `@aws-sdk/client-ses` in the deployment package.

```javascript
const { SESClient, SendEmailCommand } = require("@aws-sdk/client-ses");

const ses = new SESClient({ region: process.env.AWS_REGION || "us-west-2" });

exports.handler = async (event) => {
  console.log("S3 event:", JSON.stringify(event, null, 2));

  const details = (event.Records ?? []).map((record) => {
    const bucket = record.s3.bucket.name;
    const key = decodeURIComponent(
      record.s3.object.key.replace(/\+/g, " ")
    );
    const operation = record.eventName;

    return `Operation: ${operation}\nBucket: ${bucket}\nObject: ${key}`;
  });

  if (details.length === 0) {
    throw new Error("No S3 records found in the event");
  }

  const result = await ses.send(new SendEmailCommand({
    Source: process.env.SES_FROM,
    Destination: {
      ToAddresses: [process.env.SES_TO]
    },
    Message: {
      Subject: { Data: "S3 bucket event" },
      Body: { Text: { Data: details.join("\n\n") } }
    }
  }));

  console.log("SES message ID:", result.MessageId);
  return { notified: true, messageId: result.MessageId };
};
```

The handler reads `eventName`, `s3.bucket.name`, and `s3.object.key` from each record, formats them, and sends one email summarizing the event records.

### 5. Test and troubleshoot

Use a representative S3 `ObjectCreated:Put` test event, then check **CloudWatch Logs** for the event details and SES message ID. A Lambda response alone does not prove the email arrived: await the SES request, let errors surface, and inspect the logs. Common causes of failure include an unverified SES address, sandbox restrictions, or missing `ses:SendEmail` permission.

### 6. Connect S3 to Lambda

Configure an S3 notification for upload events, such as `ObjectCreated:Put`, and select the Lambda function. Upload a real file to confirm the notification invokes Lambda and the email is delivered.

## End-to-end S3 → Lambda → SES workflow

The video demonstrates a serverless flow: an S3 upload triggers Lambda, which reads details from the event and sends an email through SES. CloudWatch logs help verify that each step worked.

### 1. Prepare SES and Lambda permissions

- Verify the SES sender address in the same AWS Region used by the Lambda function.
- If SES is still in its sandbox, verify the recipient address too.
- Give the Lambda execution role CloudWatch logging permissions and permission to call `ses:SendEmail`. Use least privilege rather than broad SES access.

### 2. Configure Lambda

Set environment variables on the function:

```text
SES_FROM=verified-sender@example.com
SES_TO=verified-recipient@example.com
```

Example Node.js handler using AWS SDK for JavaScript v3:

```javascript
const { SESClient, SendEmailCommand } = require("@aws-sdk/client-ses");

const ses = new SESClient({
  region: process.env.AWS_REGION || "us-west-2"
});

exports.handler = async (event) => {
  console.log("Received S3 event:", JSON.stringify(event, null, 2));

  const messages = (event.Records ?? []).map((record) => {
    const bucket = record.s3.bucket.name;
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));
    const operation = record.eventName;

    return `Operation: ${operation}\nBucket: ${bucket}\nObject: ${key}`;
  });

  if (messages.length === 0) {
    throw new Error("No S3 records found");
  }

  const result = await ses.send(new SendEmailCommand({
    Source: process.env.SES_FROM,
    Destination: { ToAddresses: [process.env.SES_TO] },
    Message: {
      Subject: { Data: "S3 bucket event" },
      Body: { Text: { Data: messages.join("\n\n") } }
    }
  }));

  console.log("Email sent; SES message ID:", result.MessageId);
  return { notified: true, messageId: result.MessageId };
};
```

Include `@aws-sdk/client-ses` in the deployment package if it isn’t available in the function’s runtime. Awaiting the SES request lets failures surface in the Lambda logs instead of returning success before the email attempt finishes.

### 3. Connect the S3 bucket to Lambda

In the S3 bucket’s event notification settings, create a notification for object creation—for example, `ObjectCreated:Put`—and select the Lambda function. The console can configure the permission allowing S3 to invoke it.

Avoid writing processed output into the same triggering bucket/prefix; otherwise, the new upload could invoke the function again.

### 4. Upload and verify

Upload a file, such as `Stackoverflow-unavailable.png`. Then verify:

- **Lambda monitoring:** the function was invoked.
- **CloudWatch Logs:** the event includes the bucket, object key, and operation, and SES reports a message ID.
- **Email inbox:** the notification arrived.

The event’s object key may be URL-encoded, which is why the handler decodes it.

### 5. Extend the workflow if needed

The trigger can stay the same while the Lambda’s work changes. For example, the function could read a text file from S3 with `s3:GetObject`, extract PDF text using a packaged library, and store or index the result. Those additions require the corresponding IAM permissions and dependencies in the deployment package.

### 6. Clean up resources

To avoid leaving resources behind:

1. Remove the S3 event notification.
2. Empty the bucket, then delete it.
3. Delete the Lambda function.
4. Delete the CloudWatch log group if its logs are no longer needed.
5. Remove SES identities created only for the exercise.
6. Delete the IAM role only if it is not used by another function.

### Documentation

- [Configure S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [Using Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
- [Send email with Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/send-email.html)
- [View Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)


## Lambda features walkthrough, step by step

### 1. Choose a deployment package: ZIP or container image

The demo introduces Lambda container images for functions with complex dependencies or CI/CD workflows that already build images. The image is stored in **Amazon ECR** and must include Lambda’s Runtime Interface Client (RIC)—AWS Lambda base images include it.

Example Dockerfile for a Python function:

```dockerfile
FROM public.ecr.aws/lambda/python:3.12
COPY app.py ${LAMBDA_TASK_ROOT}
CMD ["app.handler"]
```

Build and push the image to ECR, then select that image when creating the Lambda function.

### 2. Create a function and assign its execution role

The walkthrough creates a simple Python function named `loggerfn`. Its **execution role** determines which AWS services the function can access. Use the basic Lambda logging permissions, then add only the specific permissions the function needs; broad policies such as `CloudWatchFullAccess` are generally unnecessary.

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def handler(event, context):
    logger.info("Event: %s", json.dumps(event))
    return {"ok": True}
```

### 3. Configure code integrity and private networking

- **Code signing:** Configure Lambda code signing to require ZIP packages signed by an approved signing profile. This helps prevent deployment of unapproved or unsigned packages.
- **VPC access:** Attach the function to the VPC subnets and security groups needed to reach private resources such as a database. Select subnets across at least two Availability Zones for resilience. Lambda uses managed network interfaces to connect.

### 4. Configure, test, and observe the function

Use the console to edit and deploy the function, then create a test event containing JSON and run it. Review invocation counts, duration, errors, and logs in CloudWatch. For distributed request tracing, enable **AWS X-Ray** and instrument the function and connected services as appropriate.

Environment variables keep configuration out of code:

```python
import os

TABLE_NAME = os.environ["TABLE_NAME"]
```

Configure `TABLE_NAME` in the function’s environment variables.

### 5. Route asynchronous successes and failures

For asynchronous invocations—such as S3-triggered functions—configure **destinations** to send successful or failed invocation records to supported targets such as SNS, SQS, Lambda, or EventBridge. Also configure retry behavior, maximum event age, and a dead-letter queue where appropriate. These controls help surface failures that the original event source may not report directly.

### 6. Connect streaming and other AWS services

Lambda can process records from **Kinesis** and **DynamoDB Streams** through event source mappings. Configure the stream, mapping, batch behavior, and failure handling, and grant the execution role the required stream permissions.

### 7. Set concurrency and protect downstream systems

Review the account’s concurrency quota, which varies by account and Region, and set **reserved concurrency** when you need to cap a function’s use of capacity or protect a downstream service. Reserved concurrency does **not** itself prevent cold starts; **provisioned concurrency** is the feature used to keep execution environments initialized.

For database-backed functions, **Amazon RDS Proxy** can help manage database connections. **Amazon EFS** can provide shared persistent file storage when needed.

### 8. Orchestrate multi-step workflows

For workflows involving multiple functions, branching, retries, or longer-running processes, use **AWS Step Functions** to coordinate Lambda with other services instead of placing the entire workflow in one function.

### AWS documentation

- [Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Lambda code signing](https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html)
- [Lambda VPC configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [Asynchronous invocation and destinations](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html)
- [Lambda concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html)
- [Lambda with Step Functions](https://docs.aws.amazon.com/lambda/latest/dg/with-step-functions.html)

---

# Cognitive Services

---

## Introduction

1. **Identify the service needed.** AWS offers managed cognitive services for tasks such as image recognition (**Rekognition**), text and sentiment analysis (**Comprehend**), speech (**Polly**), and document text extraction (**Textract**).
2. **Keep your application where it is.** A program on a laptop, VM, or on-premises system can call these AWS APIs over the internet; AWS manages the service infrastructure.
3. **Choose an SDK-supported language.** The example uses Python, though other languages such as Java and Node.js can also call the services.
4. **Authorize access with IAM.** Create an identity with programmatic access and grant only the permissions needed for the services you’ll use. The video uses broad admin permissions for convenience but cautions against that for real deployments.
5. **Configure credentials locally.** Save the access key ID and secret access key securely, then run:
   ```bash
   aws configure
   ```
   Enter the credentials, default Region, and output format when prompted.
6. **Protect and clean up credentials.** Never publish access keys or commit them to source control. Delete temporary credentials when finished—but note that deleting their IAM user makes those credentials unusable. For ongoing access, use a managed, least-privilege identity instead.

The key idea is that you can add cloud-based cognitive capabilities to an existing application without building or operating those capabilities yourself.

## Rekognition workflow, step by step

1. **Prepare access and dependencies.** Configure AWS credentials and a default Region, install Boto3, and ensure the IAM identity has permission to use Rekognition.
   ```bash
   aws configure
   pip install boto3
   ```

2. **Load an image.** Read it as bytes, or reference an image already stored in S3.

3. **Call the relevant Rekognition APIs.**
   ```python
   import boto3

   rekognition = boto3.client("rekognition", region_name="us-west-2")

   with open("sample.jpg", "rb") as f:
       image = {"Bytes": f.read()}

   text_result = rekognition.detect_text(Image=image)
   label_result = rekognition.detect_labels(Image=image, MaxLabels=20)
   face_result = rekognition.detect_faces(
       Image=image,
       Attributes=["DEFAULT"]
   )

   print("Text:", [x["DetectedText"] for x in text_result["TextDetections"]])
   print("Labels:", [x["Name"] for x in label_result["Labels"]])
   print("Faces found:", len(face_result["FaceDetails"]))
   ```

   For an S3 image, pass `Image={"S3Object": {"Bucket": "YOUR_BUCKET", "Name": "YOUR_KEY"}}` instead.

4. **Inspect the structured results.** Rekognition returns dictionaries containing detected text, labels, faces, and related metadata. Applications can use these results for classification or other downstream actions.

5. **Evaluate accuracy and choose the right service.** Results vary with image quality, distance, and font clarity. Rekognition can detect text in images, but for extensive scanned-document OCR, use **Amazon Textract**. Face detection identifies faces and attributes; it does not, by itself, identify a person.

## Amazon Comprehend workflow, step by step

1. **Prepare AWS access and Boto3.** Configure credentials through an IAM role or your AWS credentials setup, and grant the identity permission to call the Comprehend APIs used below.

   ```bash
   pip install boto3
   aws configure
   ```

2. **Create a Comprehend client and identify the dominant language.** Comprehend’s text-analysis operations generally need a language code, so detect it first.

3. **Analyze the text.** The example calls Comprehend to extract entities and key phrases, classify sentiment, and identify syntax tokens.

   ```python
   import boto3
   import json

   client = boto3.client("comprehend", region_name="us-west-2")

   text = "I am proud of ISRO's Chandrayaan-2 mission!"

   language_result = client.detect_dominant_language(Text=text)
   language_code = language_result["Languages"][0]["LanguageCode"]

   results = {
       "language": language_result,
       "entities": client.detect_entities(Text=text, LanguageCode=language_code),
       "key_phrases": client.detect_key_phrases(Text=text, LanguageCode=language_code),
       "sentiment": client.detect_sentiment(Text=text, LanguageCode=language_code),
       "syntax": client.detect_syntax(Text=text, LanguageCode=language_code),
   }

   print(json.dumps(results, indent=2))
   ```

   Check the current supported-language list: not every operation supports every language. For multilingual text, dominant-language detection selects the strongest match; mixed-language input may need to be split before analysis.

4. **Interpret the structured results.**
   - **Entities:** names and their categories, such as a person or organization.
   - **Key phrases:** important phrases in the text.
   - **Sentiment:** positive, negative, neutral, or mixed, with confidence scores.
   - **Syntax:** tokens with parts of speech and punctuation.

5. **Use results in an application.** A chatbot, for example, could use sentiment and key phrases to route a customer message, answer common requests, or escalate difficult cases to a human representative.

### Documentation

- [Boto3 Comprehend client reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/comprehend.html)
- [Amazon Comprehend API reference](https://docs.aws.amazon.com/comprehend/latest/APIReference/)
- [Supported languages](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html)

Check the API documentation for current input-size limits and language support before processing production workloads.


## Amazon Polly text-to-speech workflow

1. **Prepare AWS access and audio tools.** Configure AWS credentials and grant the IAM identity `polly:SynthesizeSpeech` permission. Install Boto3 and Pydub; MP3 playback through Pydub generally also requires FFmpeg.

   ```bash
   pip install boto3 pydub
   ```

2. **Choose text, voice, format, and Region.** Punctuation affects how speech sounds. Select a voice that suits your audience; voice availability and supported engines can vary.

3. **Synthesize and play the audio.** Polly returns audio bytes through `AudioStream`, which the example reads and plays with Pydub:

   ```python
   import io
   import boto3
   from pydub import AudioSegment
   from pydub.playback import play

   polly = boto3.client("polly", region_name="us-west-2")

   text = "Hi there! How can AWS be of service to you?"

   for voice_id in ["Amy", "Aditi", "Brian"]:
       response = polly.synthesize_speech(
           Text=text,
           VoiceId=voice_id,
           OutputFormat="mp3"
       )

       audio_bytes = response["AudioStream"].read()
       audio = AudioSegment.from_file(io.BytesIO(audio_bytes), format="mp3")

       print(f"Playing voice: {voice_id}")
       play(audio)
   ```

4. **Adjust the delivery.** Try different supported `VoiceId` values and listen to compare accents and tone. For more control over pauses or emphasis, Polly also supports SSML; set `TextType="ssml"` and wrap the text in `<speak>...</speak>`.

5. **Check the generated result.** You can also save a clip instead of playing it immediately:

   ```python
   audio.export("speech.mp3", format="mp3")
   ```

### Documentation

- [Boto3 Polly `synthesize_speech`](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/polly/client/synthesize_speech.html)
- [Polly voice list](https://docs.aws.amazon.com/polly/latest/dg/voicelist.html)
- [Using SSML with Polly](https://docs.aws.amazon.com/polly/latest/dg/ssml.html)

Check current Polly pricing and voice availability in your Region before building around a particular voice.


---

# Containers 

---

## Introdution

The section introduces containers by tracing how application deployment evolves as a business grows.

1. **Start with physical servers, then move to cloud VMs.** Cloud virtual machines reduce the need to manage physical hardware and make it easier to scale.
2. **Recognize the dependency problem.** Modern applications rely on runtimes, libraries, databases, servers, permissions, and configuration—not just an executable file—so they may not work the same way on another machine.
3. **Use virtual machines for isolation.** A hypervisor runs separate guest operating systems, but making an environment portable often means capturing the whole system in a VM image, which can be large.
4. **Adopt immutable infrastructure.** Instead of modifying deployed machines repeatedly, build a new image and replace the old one to make deployments more consistent.
5. **Use containers for a leaner package.** Docker containers package an application and its dependencies but share the host operating system’s kernel. They provide process-level isolation and can be much smaller than full VM images.

The central idea is that containers make applications and their dependencies easier to package and deploy consistently, with less duplicated operating-system overhead than virtual machines.

## What are Containers?
The video explains how containers package applications with their dependencies, making deployment more consistent and scaling faster.

- **What a container includes:** The application, libraries, files, tools, and configuration it needs. It runs through the Docker engine and shares the host OS kernel, avoiding the weight of a separate guest OS.
- **Why this helps:** Packaging reduces environment-related failures and speeds deployment. That can save money both through more efficient infrastructure use and by reducing time spent troubleshooting mismatched environments.
- **How containers support elasticity:** Demand can spike and fall quickly. Smaller images—illustrated as shrinking from roughly 1 GB to around 150 MB—can reduce provisioning time, helping capacity match demand sooner and limiting both slowdowns and excess capacity costs.
- **How images are reused:** Docker images are built in layers, which can be shared or extended. Docker Hub provides a way to distribute and pull images, supporting consistent deployments across teams and regions.

Overall, containers help make applications portable and deployments faster, which can improve reliability, responsiveness, and cost efficiency.

## Containers - Examples
The content explains how container orchestration becomes necessary as an e-commerce application grows:

- **From VMs to containers:** Large VM images can slow deployment and scaling. Docker images package an application and its dependencies; running an image creates a container. The video compares images to classes and running containers to objects.
- **Scaling creates operational complexity:** As the application expands to thousands of containers across regions, data centers, and multiple cloud providers, teams must manage placement, scaling, failures, and restarts.
- **Kubernetes provides orchestration:** Kubernetes—also called K8s—automates container deployment, scaling, and lifecycle management.
- **Pods are a key unit:** A pod groups one or more containers that share networking and storage, and gives Kubernetes a unit to manage using specified rules.

The main takeaway is that containers simplify packaging and deployment, while Kubernetes automates coordination when container environments grow large and distributed.

## Docker Ecosystem

The video traces how a Docker image becomes a running, scalable application and explains the role of registries, resource controls, and orchestration.

- **Run containers from images:** A Docker client sends instructions to the Docker daemon on a host. If the image isn’t stored locally, Docker pulls it from a registry such as public Docker Hub or a private registry.
- **Control resource use:** Containers can consume host CPU and memory, so limits and security measures are important. The video notes protections such as WAF and AWS Shield for relevant web and network threats.
- **Use orchestration:** Kubernetes applies deployment and resource rules to groups of containers called **pods**. AWS ECS uses **tasks** as a similar management unit.
- **Decouple application components:** Rather than putting many tightly connected components into one pod or task, services can communicate through APIs, databases, SQS, or SNS, and use managed services such as ElastiCache for caching.
- **Scale horizontally:** A load balancer distributes traffic across additional tasks or pods as demand changes. ECS can manage task definitions and scaling rules.
- **Start quickly:** Hosts can cache images locally, avoiding repeated downloads and helping containers start faster.

The central idea is that Docker packages applications, while orchestration systems manage where containers run, how they scale, and how resources are controlled.

## Docker hands-on: install, run, inspect, and clean up

### 1. Connect to the Ubuntu host and install Docker

From your local machine:

```bash
ssh -i your.pem ubuntu@PUBLIC_IP
```

On the EC2 instance:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
docker version
```

`docker version` shows the client and daemon versions. If you see a permission error, Docker access is restricted by the host’s permissions.

### 2. Allow your user to run Docker

```bash
sudo usermod -aG docker ubuntu
```

Log out and back in, or refresh the current shell:

```bash
newgrp docker
```

Then test:

```bash
docker version
```

**Security note:** Membership in the `docker` group effectively grants root-level control of the host. Only add trusted users.

### 3. Check the starting state and run a small test image

```bash
docker image ls
docker ps -a
docker run --rm busybox:latest /bin/echo "Hello docker"
```

Docker downloads `busybox` from a registry if it isn’t already local. `--rm` removes the container after it exits; the image remains available locally.

### 4. Try an image that leaves a container behind

The video uses `docker/whalesay` as a demonstration:

```bash
docker run --name whalesay-demo docker/whalesay cowsay "Hello Docker"
docker ps -a
```

Without `--rm`, the stopped container remains listed. Remove it with:

```bash
docker rm whalesay-demo
```

Prefer trusted, maintained images for real workloads; review third-party images for security and compliance.

### 5. Understand container files and persistent storage

Container filesystems are temporary. For a simple demonstration:

```bash
docker run --rm -it busybox sh
```

Inside the container:

```sh
echo "temporary" > /tmp/example.txt
exit
```

That file is gone when the container is removed. To keep data on the host, use a bind mount:

```bash
mkdir -p "$PWD/data"

docker run --rm -v "$PWD/data:/data" busybox \
  sh -c 'echo "persistent" > /data/example.txt'

cat "$PWD/data/example.txt"
```

Docker stores image layers in its managed storage area (often `/var/lib/docker`). **Don’t modify those files manually.**

### 6. Run a container in the background and enter it

A long-running process keeps a container alive. The video demonstrates this with a CentOS image; for a current exercise, use a maintained compatible image, such as Rocky Linux:

```bash
docker run -d --name os-demo rockylinux:9 tail -f /dev/null
docker ps
docker exec -it os-demo bash
```

Inside the container, you can inspect processes with `ps`; from the host, use:

```bash
docker top os-demo
```

`tail -f /dev/null` remains as the container’s main process (PID 1). Exit the shell with `exit`.

### 7. Clean up in the right order

Stop and remove containers before removing their images:

```bash
docker stop os-demo
docker rm os-demo
docker image rm rockylinux:9
```

Remove unused containers and images cautiously; commands such as `docker system prune -a` can delete more than intended.

### Documentation

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Run a container](https://docs.docker.com/engine/containers/run/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker image commands](https://docs.docker.com/reference/cli/docker/image/)


## Docker container compatibility

Containers share the kernel of the operating system provided by the Docker engine. They package the application and its user-space dependencies, **not a separate kernel**—which is why they’re lighter than virtual machines, but still depend on kernel compatibility.

### Check the Docker engine’s container OS

```bash
docker info --format '{{.OSType}}'
```

This reports the OS type of the Docker engine, typically `linux` or `windows`.

### Run a Linux container

```bash
docker run --rm alpine uname -s
```

On a Linux host, this prints `Linux`. On macOS or Windows with Docker Desktop in **Linux-container mode**, it also runs against a Linux kernel supplied by Docker Desktop’s Linux virtual machine.

A Linux image commonly starts from a Linux base image:

```dockerfile
FROM alpine:3.21
COPY app /app
CMD ["/app"]
```

### Windows container compatibility

Windows containers require a compatible Windows kernel and host. They don’t run directly on a Linux host; on Windows, Docker Desktop must be configured for Windows containers.

For example, a Windows-based image might start with:

```dockerfile
FROM mcr.microsoft.com/windows/nanoserver:ltsc2022
```

Windows container images also have host-version compatibility requirements, so check Microsoft’s compatibility guidance before choosing a base image.

### Key takeaway

- **Linux host → Linux containers**
- **Windows host → Windows containers, or Linux containers through a Linux VM**
- **macOS → Linux containers through a Linux VM**
- Selecting an image architecture (such as `amd64` versus `arm64`) is a separate compatibility consideration from selecting the OS kernel.

### Documentation

- [Docker Desktop overview](https://docs.docker.com/desktop/)
- [Docker multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
- [Windows container version compatibility](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility)
- [Run a Windows container](https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/run-your-first-container)


## Elasticity and Containers

- **Fixed capacity creates trade-offs:** Too many servers waste resources; too few can leave demand beyond available capacity, causing timeouts or errors.
- **Elasticity adjusts capacity with demand:** Scaling out and in can reduce both waste and outage risk, but only if new capacity becomes available quickly enough.
- **Provisioning time matters:** Scale-out takes time for infrastructure to start and for the application to initialize its dependencies. Teams can reduce the application startup portion by improving initialization.
- **Deployment speed and consistency matter too:** Teams need repeatable setup and quick start/stop cycles across environments.
- **Containers address these needs:** They bundle an application with its dependencies and configuration, reducing environment mismatches and helping applications start and scale more predictably.

The central point is that elasticity works best when applications are packaged and ready to run quickly—one of the problems Docker containers are designed to help solve.

## Virtual Machines vs. Containers

- **Virtual machines (VMs)** package an entire guest operating system, application, and dependencies. Running similar apps in multiple VMs duplicates much of that stack, using more disk and requiring repeated updates. Changing existing VMs can also make environments less predictable.
- **Containers** package applications and dependencies into **layered images** that share common components, such as base utilities and runtimes. A change to an application can update its top layer without rebuilding every shared layer.
- **Docker terms:** An image is like a class; a container is a running instance of that image. One image can create multiple containers.
- **Example from the video:** Two VM images use 265 MB total when their base is duplicated; layered container images use 165 MB by sharing a 100 MB base layer.
- **Practical benefit:** Dockerfiles can automate image creation, and existing base images are available from Docker Hub.

The main trade-off highlighted is that VMs duplicate full operating systems, while containers reuse layers and the host kernel to make packaging more efficient.

## Deploying Java Web App and MySQL Containers

### 1. Prepare the EC2 host

Install Docker and allow your user to run it. In the EC2 security group, allow SSH and allow **TCP 8080 only from your IP** for Tomcat testing.

```bash
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker ubuntu
```

Log out and back in for the group change to take effect. Check Docker:

```bash
docker version
```

### 2. Pull and run Tomcat

The video uses `tomcat:jre8`; that’s an older tag, so check the image publisher and choose a currently supported tag for real projects.

```bash
docker pull tomcat:jre8
docker run -d --name tomcat -p 8080:8080 tomcat:jre8
docker ps
```

Visit `http://EC2-PUBLIC-IP:8080` to check that Tomcat responds. `-p 8080:8080` maps host port 8080 to the container’s port 8080.

### 3. Stop, start, and run multiple containers

Use Docker’s lifecycle commands rather than killing the container process:

```bash
docker stop tomcat
docker start tomcat
```

To run another Tomcat container on the same host, use a different host port:

```bash
docker run -d --name tomcat2 -p 8081:8080 tomcat:jre8
```

It will be reachable on host port 8081. The container still listens on port 8080 internally.

### 4. Copy a WAR into Tomcat using a volume

Put the WAR on the EC2 host, then mount its directory into the container:

```bash
mkdir -p /opt/app
# Copy your application.war into /opt/app/
chmod 755 /opt/app
docker run -d --name tomcat-app -p 8082:8080 \
  -v /opt/app:/mnt/app:ro tomcat:jre8
docker exec tomcat-app cp /mnt/app/application.war \
  /usr/local/tomcat/webapps/
```

Tomcat deploys WAR files placed in `webapps`. The `:ro` mount makes the host directory read-only inside the container. A container’s writable filesystem is not durable storage; use volumes for data that must persist.

### 5. Save a customized container as an image

The video uses `docker commit` after manually adding the WAR:

```bash
docker stop tomcat-app
docker commit tomcat-app mytomcat:demo
docker run -d --name mytomcat -p 8083:8080 mytomcat:demo
```

This demonstrates portability, but for repeatable builds, prefer a Dockerfile:

```dockerfile
FROM tomcat:<supported-tag>
COPY application.war /usr/local/tomcat/webapps/
```

```bash
docker build -t mytomcat:demo .
```

### 6. Find, export, and import images

Search Docker Hub and verify images before using them:

```bash
docker search mysql
docker save -o mytomcat.tar mytomcat:demo
docker load -i mytomcat.tar
```

`docker save` exports an image for transfer; `docker load` imports it on another Docker host.

### 7. Run and monitor MySQL

The video demonstrates initializing MySQL with an environment variable:

```bash
docker run -d --name mysql-demo \
  -e MYSQL_ROOT_PASSWORD='ChangeThisForTesting' \
  mysql:8.4
```

Connect to MySQL inside the container:

```bash
docker exec -it mysql-demo mysql -uroot -p
```

Use a secure secret-management approach for real deployments; command-line environment values are not a production secrets solution. Add a volume if database files must persist beyond the container’s lifetime.

### 8. Limit resources and clean up

Limit a container’s memory and inspect resource usage:

```bash
docker run -d --name limited-app -m 512m tomcat:jre8
docker stats
```

Inspect and remove stopped containers and unused images carefully:

```bash
docker ps -aq
docker images -q
docker container prune
docker image prune -a
```

Prune commands delete unused resources, so review what will be removed before confirming.

### Documentation

- [Docker run command](https://docs.docker.com/reference/cli/docker/container/run/)
- [Publish container ports](https://docs.docker.com/engine/network/port-publishing/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Build images with Dockerfiles](https://docs.docker.com/build/concepts/dockerfile/)
- [Save and load images](https://docs.docker.com/reference/cli/docker/image/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker cleanup](https://docs.docker.com/engine/manage-resources/pruning/)


## AWS ECS

## AWS ECS demo, step by step

The demo’s goal is to run a Docker image as a resilient service, then let ECS manage task placement and scaling. **Fargate** runs tasks without you managing EC2 instances; with the **EC2 launch type**, you manage the cluster’s EC2 capacity.

### 1. Build an image that can serve traffic

For a load-balanced web service, the container must keep running and listen on port `8080`. A one-off image such as Docker’s `hello-world` exits after it runs, so it isn’t suitable as a long-running web service.

Example Dockerfile:

```dockerfile
FROM tomcat:9-jdk17-temurin
COPY application.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
```

Choose a currently supported base-image tag for your application.

### 2. Push the image to Amazon ECR

Create a repository, then authenticate Docker, tag the image, and push it. Replace the placeholders with your account, Region, and image name.

```bash
aws ecr create-repository --repository-name web-demo --region REGION

aws ecr get-login-password --region REGION |
  docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com

docker build -t web-demo .
docker tag web-demo:latest ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/web-demo:latest
docker push ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/web-demo:latest
```

ECR is the private registry ECS can pull the image from.

### 3. Define the task

An ECS **task definition** describes how to run the container: its image, CPU/memory, port, and IAM execution role. Example Fargate task definition:

```json
{
  "family": "web-demo",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/web-demo:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ]
    }
  ]
}
```

Register it from a file named `task-definition.json`:

```bash
aws ecs register-task-definition --cli-input-json file://task-definition.json
```

The execution role needs permissions to pull from ECR and, if configured, write logs to CloudWatch.

### 4. Create an ECS cluster and service

In the ECS console, create a cluster and a service from the task definition. Choose **Fargate** for the managed, serverless option, or EC2 if you need to manage the host fleet.

For a public web service, configure an Application Load Balancer and a target group. Fargate services use `awsvpc` networking, so the target group should use **IP targets**. Configure security groups to allow only the required traffic.

The ECS service maintains the desired number of running tasks and replaces tasks that stop unexpectedly.

### 5. Configure scaling

Set minimum and maximum task counts, then use ECS service auto scaling to adjust the desired count based on a metric such as average CPU utilization. The video uses example thresholds of adding capacity above 80% CPU and reducing it below 30%; treat these as illustrative values and tune them for your application.

ECS tasks are not necessarily mapped one-to-one to EC2 instances—placement depends on capacity and scheduling. Fargate removes the need to manage those instances.

### 6. Release updates

Build and push a new image, preferably with a versioned tag. Update the task definition to reference it, then deploy the new task-definition revision through the ECS service. This can also be automated with CodePipeline and CodeBuild.

### 7. Automate infrastructure setup

The demo notes that cluster, task, service, and scaling configuration can be created through the console, AWS CLI, or infrastructure-as-code tools such as CloudFormation.

### Documentation

- [Getting started with Amazon ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html)
- [Push a Docker image to Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)
- [ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
- [ECS service load balancing](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html)
- [ECS service auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)

---

# AWS CloudTrail

---

The video presents AWS CloudTrail as an audit service for tracking activity in an AWS account and investigating security incidents.

- **What it records:** CloudTrail captures API activity from the AWS Console, CLI, and SDKs. Event details can include timestamps, user or role, access-key identity, source IP, user agent, and MFA status.
- **Why it matters:** A leaked-credentials incident in the video led to unauthorized EC2 launches across multiple Regions and a very large bill. CloudTrail helps investigators establish what actions occurred, when, and through which identity and access path.
- **History versus a trail:** CloudTrail Event history provides recent management-event history. To retain and deliver logs, configure a trail—such as a multi-Region trail—that stores events in S3.
- **Configure coverage:** Choose read/write management events and, when needed, data events for specific resources such as S3 objects or Lambda functions. Data-event coverage may incur additional charges.
- **Automate follow-up:** S3 delivery can be combined with notifications or event triggers to analyze logs and respond to suspicious patterns, such as repeated activity from an unexpected IP.

The video quotes example event-pricing rates, but AWS pricing can change; check the current CloudTrail pricing page before estimating costs. Most importantly, never publish access keys or private keys, and use CloudTrail logs as part of an incident-response process.


---

# AWS Storage Gateway

---

The video explains how AWS Storage Gateway connects on-premises environments with AWS storage, supporting hybrid cloud adoption without requiring organizations to move everything at once.

- **Why use it:** Organizations may need to keep applications on-premises while moving data to AWS for backup, archiving, or cost-effective storage expansion.
- **How it works:** An on-premises virtual appliance connects to AWS and presents familiar storage interfaces to local applications.
- **Gateway types:**
  - **File Gateway:** Lets applications use file protocols such as NFS while storing files as objects in Amazon S3.
  - **Volume Gateway:** Provides iSCSI block-storage volumes. *Cached* volumes keep frequently accessed data locally while storing primary data in AWS; *stored* volumes keep primary data on-premises and send snapshots to AWS.
  - **Tape Gateway:** Replaces physical tape libraries with virtual tapes stored in AWS archival storage.
- **Bulk migration:** For very large transfers, AWS Snowball Edge provides a shipped device for offline data transfer into S3. For extremely large migrations, the video introduces Snowmobile, a truck-based data-transfer service.

The main takeaway is that Storage Gateway helps bridge on-premises storage and AWS, while Snow devices address migrations too large or impractical to move over a network.



---

# DevOps on AWS

---

The video explains how AWS services can automate a consistent software delivery lifecycle: **write code, commit it, build it, and deploy it**.

- **CodeCommit** stores source code in a managed Git repository, supporting familiar workflows such as branches and local Git use.
- **CodeBuild** builds the code and creates deployable artifacts. Build steps vary by language, but the goal is the same.
- **CodeDeploy** deploys those artifacts to targets such as EC2 instances, Elastic Beanstalk, or Docker-based environments.
- **CodePipeline** orchestrates the stages so a code commit can automatically trigger a build and deployment.

Pipelines can support promotion from development to staging and production, with safeguards such as deploying only to instances selected by tags and adding manual approval gates. They can also connect to existing tools such as Jenkins.

Overall, the video presents these services as a way to make software delivery repeatable, automated, and controlled across environments.

---

# Operations Workflow Details

---
The video demonstrates an end-to-end AWS delivery workflow for a Java web application, showing how source code moves from a development environment through build and deployment to production.

- **Prepare the development environment:** Use a local machine or an EC2 instance as a cloud-based dev machine. Git connects to the repository over SSH. The example code is supplied as a tarball, which can be downloaded or copied to EC2.
- **Authorize repository access:** IAM roles and permissions allow the development environment to push code to the repository.
- **Build the application:** A build service pulls the source and runs it in an environment suited to the language and project. The build output is a deployable artifact, stored in S3.
- **Deploy to a target:** A deployment service retrieves the artifact and deploys it to EC2 instances, tagged groups of instances, or container platforms such as ECS or EKS. The target could also be behind a load balancer.
- **Manage deployment risk:** Blue-green deployments keep the current version intact while the new version is deployed, making rollback easier. In-place deployments update existing infrastructure and carry more risk.

The main takeaway is that a **Git push can trigger an automated, repeatable pipeline** from source code through build and deployment to production.

---

# Workflow steps

---

## Setup EC2 Dev Server

1. **Launch an EC2 development server** named `dev-server`, using a stable Ubuntu LTS image, a lightweight instance, and consistent VPC settings.
2. **Configure access** by allowing SSH (port 22) and Tomcat testing (port 8080) in its security group.
3. **Prepare the instance**: connect with SSH and a PEM key, update packages, and install the AWS CLI.
4. **Attach an IAM role** so the instance can access CodeCommit, CodeDeploy, CodePipeline, CloudWatch, and S3 without storing credentials on the server. In practice, grant only the permissions the workflow needs.
5. **Set up the workspace** by using `/opt` for the codebase and assigning ownership to the `ubuntu` user.

This prepares the EC2 instance to serve as a development environment for an AWS CI/CD workflow.

##  CodeCommit Repo, Opsroot User

1. Create a CodeCommit repository named `helloworld`.
2. Review optional services such as CodeGuru Reviewer and their costs before enabling them.
3. Avoid using the root account for repository access; create a dedicated IAM user instead.
4. Grant that user only the permissions needed—use least privilege rather than broad admin access.
5. Sign in as the IAM user and verify the repository’s access options are available.

## Setup SSH, GitClone

### Connect to CodeCommit over SSH

1. **Check that Git is installed**
```bash
git --version
```
If it isn’t installed, install Git using your operating system’s package manager.

2. **Generate an SSH key pair**
```bash
mkdir -p ~/.ssh
ssh-keygen -t rsa -b 2048 -f ~/.ssh/Codecommit_RSA
```
Set a passphrase when prompted. The public key is `~/.ssh/Codecommit_RSA.pub`; the private key is `~/.ssh/Codecommit_RSA`. Keep the private key secret.

3. **Register the public key with IAM**
```bash
cat ~/.ssh/Codecommit_RSA.pub
```
Copy the output and add it to the IAM user’s **Security credentials → SSH keys for AWS CodeCommit**. Note the SSH key ID AWS assigns; you’ll use it as the SSH username.

4. **Configure SSH**
   
Create or edit `~/.ssh/config` and add this entry, replacing the key ID with your own:
```sshconfig
Host git-codecommit.*.amazonaws.com
  User YOUR_SSH_KEY_ID
  IdentityFile ~/.ssh/Codecommit_RSA
```
Restrict access to the private key and config file:
```bash
chmod 600 ~/.ssh/Codecommit_RSA ~/.ssh/config
```

5. **Test the connection and clone the repository**
   
Replace the region with the one where your repository is hosted:
```bash
ssh git-codecommit.us-west-2.amazonaws.com
```
Accept the host prompt and enter your key passphrase. After successful authentication, clone the repository using its SSH URL from the CodeCommit console:
```bash
git clone <repository-SSH-URL>
```
An empty repository may produce a warning; that simply means it has no commits yet.


## Code Setup, GitPush

### 1. Prepare a temporary directory on the EC2 instance
```bash
sudo mkdir -p /opt/temp
sudo chown ubuntu:ubuntu /opt/temp
```
This provides an isolated staging area and lets the `ubuntu` user write to it.

### 2. Transfer the archive

**From your laptop**, replace the key file and EC2 public IP:
```bash
scp -i your.pem HelloWorld-CodeBase.tar.gz ubuntu@PUBLIC-IP:/opt/temp/
```

Alternatively, **on EC2**, download from a URL:
```bash
cd /opt/temp
wget 'FULL-ARCHIVE-URL'
```

### 3. Extract and copy the code on EC2
```bash
cd /opt/temp
tar -xzf HelloWorld-CodeBase.tar.gz
rm -rf /opt/temp/HelloWorld/.git
rsync -a /opt/temp/HelloWorld/ /opt/helloworld/
```
Check the extracted directory’s capitalization: Linux paths are case-sensitive. Remove the archive’s `.git` directory so its old repository history does not replace the target repository’s history. The trailing slash on `HelloWorld/` copies its contents into `/opt/helloworld/`.

### 4. Stage and commit the files
```bash
cd /opt/helloworld
git status
git add .
git status
git commit -m "First commit"
```
Review `git status` before committing to confirm the intended files are staged.

### 5. Push to the remote repository
```bash
git push origin master
```
This publishes the commit to the remote `master` branch. Use your team’s designated branch instead if it differs; the repository must already be configured as `origin`.



## CodeBuild Project Setup

CodeBuild creates a temporary Docker-based environment to fetch source, run commands defined in `buildspec.yml`, and produce artifacts such as JARs or WARs for later deployment. It supports multiple source providers and managed build images, while CloudWatch logs and events can provide visibility and trigger SNS notifications.

1. **Create an S3 artifact bucket** in the desired region. Optionally add a lifecycle rule to remove old build artifacts and control storage costs.
2. **Create a CodeBuild project** and select the source provider (for example, CodeCommit), repository, and branch. Use a production or staging branch if you don’t want every development branch to trigger builds.
3. **Choose the build environment** to match your project’s requirements—for example, an Ubuntu managed image with JDK 8. Pin an image version for predictable builds; use clone depth `1` to fetch only the latest commit.
4. **Set the service role and project options.** The IAM role must let CodeBuild access its source and upload artifacts to S3. Configure compute size, timeout, and any environment variables as needed.
5. **Configure build instructions and outputs.** Keep `buildspec.yml` in the repository root, unless the project specifies another location. Set the artifact destination to S3; choose “no artifacts” if the build publishes directly elsewhere, such as ECR.
6. **Enable CloudWatch Logs** to review build output. Optionally configure build notifications through CloudWatch Events/EventBridge and SNS, or use a build badge for public projects.
7. **Create and run the project**, then check the build logs and S3 bucket to verify that it completed and produced the expected artifact.

## Running the build manually

1. **Check the artifact bucket** so you can confirm afterward that the build created a new object.
2. In CodeBuild, open the project and choose **Start build**. Review the build settings, including the timeout and any optional environment variables, then confirm.
3. **Monitor the build** in the console: submission and queueing, environment setup, source/dependency downloads, pre-build commands, and build commands. Review logs there, or configure SNS notifications for updates.
4. After completion, check the build status and details, then verify the expected artifact (such as `HelloWorld.tar.gz`) is in S3.
5. Remember: starting a build this way is manual; commits won’t trigger builds automatically unless you configure a trigger or pipeline.


## CodeDeploy Principles

- **Deployment flow:** CodeBuild packages the application—such as a WAR file—along with an `appspec.yml` file. The artifact is stored in S3, then CodeDeploy directs the agent to download and deploy it.
- **Deployment strategies:**
  - **In-place:** Updates existing instances; taking them offline during deployment may cause an outage.
  - **Blue/green:** Deploys to a separate environment before switching traffic, preserving the original as a safer fallback.
- **AppSpec and lifecycle hooks:** `appspec.yml` maps artifact files to destination paths—for example, Tomcat’s `webapps` directory—and can run scripts at deployment stages such as `BeforeInstall` or `AfterInstall`.
- **Setup tasks:** Configure CodeDeploy, install its agent on the target EC2 instance, and prepare a separate production instance.

## EC2(prod), CodeDeploy Service Role

1. Launch an Ubuntu EC2 instance named **`prod-server`**, using tags so CodeDeploy can identify its deployment targets.
2. Configure access: allow SSH on port 22 and Tomcat traffic on port 8080; connect using SSH and run `sudo apt update`.
3. Install **Tomcat 8** and verify it by opening the instance’s public IP on port 8080. Tomcat serves deployed applications from `/var/lib/tomcat8/webapps`; placing a WAR file there makes the app available.
4. Install and configure the AWS CLI, then attach an EC2 IAM role for AWS access.
5. Create a separate **CodeDeploy service role**.

## CodeDeploy Agent Installation

Run these commands **on the EC2 production server**, connected as `ubuntu`. Verify the OS is supported for the CodeDeploy agent in the current AWS documentation before installing; supported versions change.

### 1. Check prerequisites and access

The instance needs an IAM instance profile with permission to access the deployment artifact in S3. The CodeDeploy service role is separate. Ensure the server can make **outbound HTTPS connections on port 443**; the agent does not require an inbound port.

```bash
cat /etc/os-release
aws sts get-caller-identity
```

The second command should identify the EC2 role’s AWS identity. If the AWS CLI is not installed, check the instance profile in the EC2 console instead.

### 2. Install prerequisites

```bash
sudo apt-get update
sudo apt-get install -y ruby-full wget
```

### 3. Download and install the agent for the instance’s AWS Region

Set `REGION` to the region where CodeDeploy operates, such as `us-west-2`:

```bash
REGION=us-west-2
cd /tmp
wget "https://aws-codedeploy-${REGION}.s3.${REGION}.amazonaws.com/latest/install" -O codedeploy-install
chmod +x codedeploy-install
sudo ./codedeploy-install auto
```

Use the matching regional URL—don’t use `us-west-2` if your resources are in another region.

### 4. Start and verify the agent

```bash
sudo systemctl enable --now codedeploy-agent
sudo systemctl status codedeploy-agent --no-pager
```

To inspect logs or restart the agent if needed:

```bash
sudo tail -n 50 /var/log/aws/codedeploy-agent/codedeploy-agent.log
sudo systemctl restart codedeploy-agent
```

Once it reports **active (running)**, configure the CodeDeploy deployment group to target this instance. For an Auto Scaling group, install and verify the agent on a template instance, then bake it into the AMI so new instances are deployment-ready.



## CodeDeploy Service Setup

The video walks through deploying an application revision from an S3 artifact to a production EC2 instance using AWS CodeDeploy.

1. **Verify the target is ready**
   - Confirm the production EC2 instance is running and the **CodeDeploy agent** is installed and active.
   - The agent receives deployment instructions and performs the work on the instance.

2. **Create a CodeDeploy application**
   - In the AWS console, create an application and select the **EC2/on-premises** compute platform.
   - The application is the CodeDeploy container for related deployments.

3. **Create a deployment group**
   - Choose the service role that lets CodeDeploy interact with the target resources.
   - Select how to find targets:
     - An **Auto Scaling group** for dynamically changing fleets, or
     - EC2 instances selected by tags, such as `Name=prod-server`.
   - A deployment group represents the set of instances to receive a release. Separate groups can be used for components such as front end and back end.

4. **Choose the deployment strategy**
   - **In-place:** Update the existing instances. This is straightforward but can interrupt service if instances are unavailable during the update.
   - **Blue/green:** Deploy to replacement instances, then switch over; the original environment remains available as a fallback.
   - Set the rollout pace—for example, all at once, one at a time, or a custom percentage. A load balancer can remove instances from traffic during updates and return them afterward.

5. **Deploy the application revision**
   - Start a deployment and provide the S3 location of the packaged revision, such as a `.tar.gz` artifact.
   - Review deployment and rollback options, then start the deployment.

6. **Validate and troubleshoot**
   - Check the deployment status and lifecycle events, then refresh the production URL to confirm the new application version is running.
   - If deployment fails, check that the agent is active, the instance tags match, IAM permissions allow access to the S3 artifact, and the artifact exists.
   - Use lifecycle events and the CodeDeploy agent logs to locate the failing step.

The video presents this as a step toward a fully automated pipeline: the remaining goal is to connect source commits and builds so releases deploy without manually starting each deployment.


## CodePipeline Setup

The video shows how to align build artifacts with an automated AWS CodePipeline, then configure the pipeline to move code from source through build and deployment.

1. **Fix the artifact format:** Manual deployments used a tarball, but the pipeline won’t automatically extract it when packaging is disabled. The buildspec is updated to specify the files the pipeline should pass to deployment.
2. **Commit the change:** Edit `buildspec.yml`, commit the update, and push it to the repository’s `master` branch.
3. **Create a CodePipeline:** Name the pipeline, create or select its service role, and keep the default artifact store and encryption settings.
4. **Configure the stages:**
   - **Source:** Select CodeCommit and the `master` branch. Choose push-based triggering or periodic polling.
   - **Build:** Select CodeBuild (or Jenkins if using existing build infrastructure).
   - **Deploy:** Select CodeDeploy; CloudFormation may be appropriate when the release also needs infrastructure changes.
5. **Run and monitor:** Review the pipeline’s execution view and history, use its stop controls if needed, and allow for build setup and dependency-download time.
6. **Test the full flow:** Push a real application change and verify that it travels through source, build, and deployment to produce the expected update.


## Pipeline execution, Human approval

1. **Set up approval notifications**
   - Create an SNS topic to notify reviewers when a change is awaiting approval.
   - Subscribe the reviewer’s email address to the topic.
   - The reviewer must click the confirmation link before SNS can send them notifications.

2. **Add an approval gate to the pipeline**
   - Edit the pipeline and insert a **Manual approval** action between **Build** and **Deploy**.
   - Configure it to publish notifications to the SNS topic.
   - Add optional review context, such as a Jira ticket, change description, or dashboard URL, and make the approval question clear.

3. **Trigger a pipeline execution**
   - Commit and push a change to the configured source branch—for example, changing the application’s displayed version from `v1` to `v2`.
   - The pipeline detects the push and starts automatically.

4. **Monitor source and build stages**
   - Confirm the source stage detects the new revision and the build stage runs.
   - Review CodeBuild output in the pipeline or its CloudWatch log group if troubleshooting is needed.

5. **Review the approval request**
   - After a successful build, the pipeline pauses at **Waiting for approval**; deployment does not proceed until someone responds.
   - The subscribed reviewer receives an email with the approval prompt, review context, and links to approve or reject.

6. **Approve or reject**
   - **Approve:** The pipeline continues to the deployment stage and deploys the built revision.
   - **Reject:** The pipeline stops at the gate, preventing that revision from proceeding to deployment.

7. **Verify the result**
   - Check the pipeline’s final status and refresh the application to confirm the deployed change—for example, that it now displays `v2`.

This pattern keeps routine source and build work automated while requiring an authorized person to review changes before they reach production.

## Build env, Error simulation with pipeline

### Steps shown in the video

1. **Start with the existing pipeline**  
   It connects CodeCommit (source), CodeBuild (build), a manual approval stage, and CodeDeploy (deployment).

2. **Introduce a controlled build failure**  
   In CodeBuild, change the build image from **Ubuntu Standard 3.0** to **Standard 4.0**, while leaving `buildspec.yml` configured with the `openjdk8` runtime.

3. **Trigger the pipeline**  
   Update `index.jsp` to display version `v3`, then commit and push the change to `master`. The push starts a new pipeline execution.

4. **Inspect the failed build**  
   Open the execution’s CodeBuild details and review its phase status and error message. The build reports `unknown runtime openjdk8` and lists the runtimes supported by the selected image, including Corretto Java 8 and 11. Since the build fails before deployment, the currently running application remains unchanged.

5. **Correct the runtime configuration**  
   Edit `buildspec.yml` in CodeCommit, changing `openjdk8` to `corretto8`, then commit the fix. That commit triggers another pipeline execution.

6. **Approve the successful build**  
   After CodeBuild succeeds, the pipeline pauses at the human approval stage. Review the change, approve it, and optionally add a comment documenting the runtime fix.

7. **Verify deployment**  
   CodeDeploy deploys the revision. Check its status and the application to confirm the version 3 update.

**Takeaway:** The build image and `buildspec.yml` runtime must be compatible. CodePipeline surfaces the mismatch before deployment, so a build failure can be fixed without disrupting the live application.

---

# AWS CloudFormation

---

AWS CloudFormation is a way to define and manage infrastructure using reusable text templates instead of configuring resources individually in the console.

- **Infrastructure as code:** A template describes the resources and settings for an environment. Reusing it helps create consistent dev, test, and production environments while reducing manual errors.
- **CloudFormation and stacks:** CloudFormation reads a template and provisions its resources as a **stack**. The stack groups those resources, making it easier to manage them together or clean them up by deleting the stack.
- **Pricing:** CloudFormation itself has no additional charge; you pay for the AWS resources the template creates.
- **Template sections:** The video introduces `Description`, `Resources`, `Parameters`, and `Outputs`, as well as the standard template format version.
- **Parameters and outputs:** Parameters let users supply values at stack creation instead of hardcoding them. Outputs return values generated during creation, such as an instance ID.
- **`Ref` function:** `Ref` retrieves a parameter’s supplied value or a resource’s primary identifier using its logical name.
- **Creating a stack:** Provide the template to CloudFormation by uploading it locally or storing it in S3, then use it to create the stack.

## AWS CloudFormation Demo

## CloudFormation demo, step by step

The video builds from a reusable EC2 template to a two-tier web architecture. The examples below show the key template patterns; AMI IDs and resource details must match your Region and environment.

### 1. Define inputs instead of hardcoding values

Parameters let the stack creator choose values at launch. Constraints such as `AllowedValues` limit choices; AWS resource types can populate console dropdowns.

```yaml
Parameters:
  EnvironmentType:
    Type: String
    Default: test
    AllowedValues: [test, prod]

  InstanceType:
    Type: String
    Default: t2.micro
    AllowedValues: [t2.micro, t3.micro]

  KeyName:
    Type: AWS::EC2::KeyPair::KeyName

  PublicSubnet:
    Type: AWS::EC2::Subnet::Id
```

Parameters can also include validation such as `MinLength`, `MaxLength`, and `AllowedPattern`.

### 2. Use mappings to select regional values

The demo uses mappings to select an AMI by Region and instance architecture, rather than asking for or hardcoding one AMI for every deployment.

```yaml
Mappings:
  InstanceTypeArch:
    t2.micro:
      Arch: HVM64
    t3.micro:
      Arch: HVM64

  RegionArch2AMI:
    us-west-2:
      HVM64: ami-REPLACE_WITH_VALID_AMI_ID
```

A resource can look up the correct AMI using `AWS::Region` and the instance-type mapping:

```yaml
ImageId:
  Fn::FindInMap:
    - RegionArch2AMI
    - Ref: AWS::Region
    - Fn::FindInMap:
        - InstanceTypeArch
        - Ref: InstanceType
        - Arch
```

Replace the placeholder with a valid AMI for the Region. In newer templates, an AWS-managed Systems Manager parameter can be a more maintainable way to select an AMI.

### 3. Use conditions to vary resources by environment

Conditions let one template create different environments. For example, create a second instance only for production:

```yaml
Conditions:
  IsProduction: !Equals [!Ref EnvironmentType, prod]

Resources:
  WebServer1:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      KeyName: !Ref KeyName
      ImageId: !FindInMap
        - RegionArch2AMI
        - !Ref AWS::Region
        - !FindInMap [InstanceTypeArch, !Ref InstanceType, Arch]

  WebServer2:
    Type: AWS::EC2::Instance
    Condition: IsProduction
    Properties:
      InstanceType: !Ref InstanceType
      KeyName: !Ref KeyName
      ImageId: !FindInMap
        - RegionArch2AMI
        - !Ref AWS::Region
        - !FindInMap [InstanceTypeArch, !Ref InstanceType, Arch]
```

The video’s basic template also creates a security group. Selecting `test` results in one instance; selecting `prod` creates the second as well.

### 4. Add tags and operational controls

Provide stack tags when creating the stack; CloudFormation applies them to supported resources. The console also shows CloudFormation’s own traceability tags.

For safer operations, the demo covers:

- **IAM service role:** lets CloudFormation provision resources using permissions assigned to that role. Users need permission to pass the role.
- **Stack policy:** can restrict updates to important resources.
- **Rollback and timeout settings:** control what happens if stack creation or updates fail.
- **Termination protection:** helps prevent accidental stack deletion.

### 5. Validate and create the stack

Use CloudFormation Designer or the CLI to validate the template:

```bash
aws cloudformation validate-template \
  --template-body file://template.yaml \
  --region us-west-2
```

Create a stack and supply parameter values:

```bash
aws cloudformation create-stack \
  --stack-name web-demo \
  --template-body file://template.yaml \
  --parameters \
    ParameterKey=EnvironmentType,ParameterValue=test \
    ParameterKey=InstanceType,ParameterValue=t2.micro \
    ParameterKey=KeyName,ParameterValue=my-keypair \
    ParameterKey=PublicSubnet,ParameterValue=subnet-EXAMPLE \
  --region us-west-2
```

If the template creates IAM resources, include the appropriate `--capabilities` option. Wait for creation to finish:

```bash
aws cloudformation wait stack-create-complete \
  --stack-name web-demo \
  --region us-west-2
```

### 6. Build the advanced web architecture

The second template creates a custom VPC with:

1. An **internet-facing Application Load Balancer** in two public subnets.
2. Two **EC2 web servers** in private subnets, ideally across two Availability Zones.
3. A **target group** that checks and tracks the web servers.
4. An **HTTP listener** on port 80 that forwards requests to the target group.

`DependsOn` can enforce creation order where references alone do not express the necessary dependency. For example, a listener references both the load balancer and target group:

```yaml
HttpListener:
  Type: AWS::ElasticLoadBalancingV2::Listener
  Properties:
    LoadBalancerArn: !Ref ApplicationLoadBalancer
    Port: 80
    Protocol: HTTP
    DefaultActions:
      - Type: forward
        TargetGroupArn: !Ref WebTargetGroup
```

### 7. Verify the deployed application

After stack creation, check that the target group reports healthy targets. Open the ALB’s DNS name in a browser to confirm it forwards traffic to the web page served by the EC2 instances.

### Documentation

- [CloudFormation template reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-reference.html)
- [Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)
- [Mappings and `Fn::FindInMap`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html)
- [Conditions](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/conditions-section-structure.html)
- [Pseudo parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html)
- [CloudFormation stack policies](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/protect-stack-resources.html)
- [Create an Application Load Balancer](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/quickref-elasticloadbalancingv2.html)

