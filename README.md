# Dharti Patel
### Student Number- 0404775191
### Course code- CST8917
### Title- Assignment 1: Serverless Computing - Critical Analysis
### Date- Feb 10, 2026


# Part 1: Paper Summary (400-600 words)

In "Serverless Computing: One Step Forward, Two Steps Back" (Hellerstein et al., 2019), the authors argue that serverless is great in theory but flawed in practice. It removes server management, scales automatically, and charges per use. That's the "step forward." The "two steps back" part is that it brings back limitations that distributed systems had already improved over time.

One issue is execution time limits. Functions are short-lived, which makes long-running workflows and machine learning jobs harder to implement.

There are also communication and networking limits. Functions are temporary and don't have stable identities, so they can't directly talk to each other. Developers end up using storage or message queues, which adds latency.

The paper also highlights the data shipping anti-pattern, where large datasets are moved to stateless functions instead of running code near the data. That increases overhead and ignores data locality principles.

Another concern is limited hardware access. Most serverless platforms don't provide GPUs or specialized hardware, making high-performance workloads inefficient. Finally, because everything is stateless, stateful and distributed computing becomes more complicated.

The authors aren't rejecting serverless. They believe it has potential but needs improvements. To fix these problems, they propose several changes for future serverless platforms.

First, they suggest fluid code and data placement. Instead of always pulling data to code, the platform should be smart enough to sometimes push code to where the data already is. This would reduce network overhead and improve performance for data-heavy tasks.

Second, they want heterogeneous hardware support. Cloud platforms should let developers use GPUs, custom processors, and other specialized hardware when needed. Right now, serverless only gives you basic CPU resources, which limits what you can build.

Third, they propose long-running, addressable virtual agents. Functions should be able to stick around longer and have stable addresses so they can talk directly to each other. This would make distributed computing patterns much easier to implement without going through slow storage systems every time.

Fourth, the authors call for better programming models suited to distributed computing. They mention "disorderly programming" approaches that work well with asynchronous, parallel execution instead of forcing everything into a sequential model.

Overall, the paper argues that serverless simplifies infrastructure but still struggles with complex distributed systems. The authors see a bright future if these architectural issues can be fixed. It's promising, but not complete yet.

# Part 2: Azure Durable Functions Deep Dive (5 topic explanations)

### Orchestration Model 

Azure Durable Functions introduces an orchestrator function that manages a workflow made up of multiple activity functions. Instead of each function running independently like in basic FaaS, the orchestrator controls the sequence of steps, waits for results, and decides what runs next. A client function typically starts the workflow [1].

This is different from basic serverless where functions are isolated and loosely connected using storage or queues. Durable Functions provides structured coordination built into the runtime [1].

This directly addresses the paper's concern that serverless makes distributed coordination difficult. While the communication still happens through the platform's storage backend, the developer experience is much cleaner and closer to traditional workflow systems.

### State management

Durable Functions uses an event sourcing and replay model to manage state. Every step in an orchestration is recorded in durable storage. When the function resumes, the runtime replays the history to rebuild its state [2]. This makes the workflow appear stateful even though each execution instance is technically stateless.

This responds directly to the paper's criticism that serverless platforms struggle with stateful and distributed workloads. Developers no longer need to manually manage state in databases for multi-step processes.

However, the state still lives in external storage. So while Durable Functions improves how state is handled, it does not completely remove the separation between compute and storage that the paper criticizes.

### Execution Timeouts

Regular Azure Functions have execution time limits depending on the hosting plan [3]. Durable Functions avoids this problem by breaking long-running workflows into smaller steps. After each step, the runtime checkpoints progress [2]. This allows orchestrations to run for hours or even days without timing out.

This directly addresses the paper's issue with execution time constraints. Developers can now build long-running workflows in a serverless model.

That said, activity functions still have execution limits. The system works by pausing and resuming rather than running continuously. So the timeout problem is managed, but not completely removed at the infrastructure level.

### Communication Between Functions

In Durable Functions, communication happens through the orchestrator. Activity functions return results to the orchestrator, which then decides the next step. External systems can also send events to running workflows using HTTP endpoints [1].

This improves on the paper's criticism about lack of direct addressability. Developers no longer have to manually wire together queues and storage for every interaction.

However, communication is still handled through durable storage and runtime coordination rather than direct network calls between functions. So latency from storage intermediaries still exists, even if it is abstracted away.

### Parallel Execution (Fan-Out/Fan-In)

Durable Functions supports a fan-out/fan-in pattern, where the orchestrator starts multiple activity functions in parallel and then waits for all of them to finish before continuing [4].

This makes distributed and parallel workloads much easier to implement compared to basic FaaS. It directly addresses the paper's concern that serverless is not well suited for distributed computing tasks.

However, performance still depends on platform limits and backend storage throughput. Durable Functions simplifies parallel coordination, but it does not remove all infrastructure constraints.

# Part 3: Critical Evaluation (400-600 words)

Azure Durable Functions improves the serverless development experience, but it does not fully solve the limitations identified in the paper. Two key issues remain: the data shipping anti-pattern and limited hardware access.

First, the data shipping problem still exists. Durable Functions stores orchestration state in Azure Storage, meaning every checkpoint involves reading and writing to external storage. For data-intensive workloads, this adds latency and network overhead. Compute is still separated from data, so the core data locality concern raised in the paper remains unresolved.

Second, hardware limitations are unchanged. Durable Functions runs within Azure Functions, which does not provide direct access to GPUs or specialized hardware. High-performance computing and advanced machine learning workloads still require VMs, Kubernetes, or dedicated AI services. The fundamental hardware constraint of early serverless platforms still applies.

That said, Durable Functions represents real progress. It significantly improves support for long-running workflows and distributed coordination through orchestration and checkpointing. Developers can now build complex workflows more cleanly within the serverless model.

However, this progress is incremental. Durable Functions improves programmability but does not redesign the underlying architecture. The separation of compute and storage remains, and hardware flexibility is still limited.

Overall, Azure Durable Functions moves serverless forward, but it does not fully eliminate the structural trade-offs described in the paper.


# References

[1] Microsoft. (n.d.). *Durable Functions Overview*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview

[2] Microsoft. (n.d.). *Durable Orchestrations - Azure Functions*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-orchestrations

[3] Microsoft. (n.d.). *Azure Functions Scale and Hosting*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale

[4] Microsoft. (n.d.). *Fan-out/fan-in Scenarios in Durable Functions*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-cloud-backup

[5] Hellerstein, J. M., Faleiro, J., Gonzalez, J. E., Schleier-Smith, J., Sreekanti, V., Tumanov, A., & Wu, C. (2019). Serverless Computing: One Step Forward, Two Steps Back. *Conference on Innovative Data Systems Research (CIDR)*. https://www.cidrdb.org/cidr2019/papers/p119-hellerstein-cidr19.pdf


# AI Disclosure Statement

AI tools were used in the completion of this assignment. Specifically, Claude (Anthropic) was used to help summarize sections of the research paper, identify authoritative Microsoft documentation for Azure Durable Functions, and verify technical accuracy of implementation details. All written analysis, critical evaluation, and arguments presented in this assignment are my own original work based on my understanding of the course material and the research paper.