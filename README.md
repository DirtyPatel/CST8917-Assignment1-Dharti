# Dharti Patel
### Student Number- 0404775191
### Course code- CST8917
### Title- Assignment 1: Serverless Computing - Critical Analysis
### Date- Feb 10, 2026


# Part 1: Paper Summary (400-600 words)

 In the given paper the authors argue that serverless is both impressive and frustrating at the same time. On one hand, its a huge win for developers since you don't manage servers, it scales automatically, and you only pay for what you use. On the other hand, it quietly brings back limitations that distributed systems had already solved years ago. Thats the "one step forward, two steps back" idea.

The paper breaks down several core problems. Firstly, execution time constraints; Serverless functions are short-lived, usually limited to minutes. Thats fine for small tasks, but it makes long running workflows, iterative algorithms, or distributed machine learning jobs awkward to build. 

Second, there are communication and networking limitations. Functions are ephemeral and don't have stable network identities, so they cant easily talk to each other directly. Instead, developers have to use external storage or message queues as middlemen, which adds latency and complexity.

Third, the authors highlight the data shipping anti-pattern. In many serverless setups, you move large amounts of data to stateless functions instead of running code near where the data already lives. That increases network overhead and goes against decades of database research that emphasized data locally. 

They also point out limited hardware access. Most serverless platforms don't expose GPU's or specialized accelerators, which makes high-performance computing and machine learning workloads inefficient. FInally, they discuss challenges with stateful and distributed computing. Since serverless functions are designed to be stateless, managing shared state, coordination, and fault tolerance becomes more complicated.

# Part 2: Azure Durable Functions Deep Dive (5 topic explanations)



# Part 3: Critical Evaluation (400-600 words)




# References: All sources cited with working hyperlinks



# AI Disclosure Statement: State whether you used AI tools. If yes, describe how (e.g., "Used ChatGPT to help summarize Section 3 of the paper"). If no AI tools were used, state that explicitly.