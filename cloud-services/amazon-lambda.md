AWS Lambda

- serverless computing, you dont ahve to manage the servers at all.
- runs code only when the event triggers. (cost effective), scale automatically bsed on the demand.
Only pay for the time the code runs, automatically scales to handle more users.
use cases: triggering automatic workflows, handling user requests, applications that need to react quickly like processing uploaded files.

- it only has 15 min limit and limited storage, they are designed to run short-lived, event-driven tasks. fast to start -> run once(stateless) -> instantly scalable to thousands of invocations.

use case: Ideal for data-processing, streaming and microservices.

- Billed per execution time in milliseconds