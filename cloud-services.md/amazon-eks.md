Amazon elastic kubernetes services

- helps to run and manage the kubernetes applications, automates scaling and deployment,also works with EC2 and fargate for flexible deployment.
use case: large scale complex applications that needs to run smoothly across various environments.

EKS is fully managed service that allows business to run kubernetes which is an open source system for automatic container orchestration (It’s like having a smart robot babysitter for all your containers!)

In EKS there are nodes, these are the machines where containers run, so each node can have multiple pods or containers and these are kubernetes containerized workloads. 

The control plane manges how kubernetes coordinate their workload across the cluster. So this handles scheduling, scaling and networking.

EKS is used by those companies that already have kubernetes in place, and that they are looking for scalable, secure and fully manged environment within AWS.

with AWS they can ofload the operational complexity of runing kubernetes clusters themselves. 

- AWS fargate serverless compute engine that allows you to run containers without managing teh service. Fargate automatically provisions and scales the necessary infrastructure.

- container services are mainly used in user sign-in, making a payment, tracking or processing orders.

- AWS fargate takes the concept of containers and makes it even more easier to manage. instead of spinning up servers and installing softwares and configuring clusters, fargate handles all of that behind the scenes.

- Fargate can be used to replace cron jobs or scheduled scripts, with more scalability and cloud-native goodness. Example: Run a script every night at 2 AM to clean up old data, Generate reports and send to users weekly.

- if you need 2 containers now and 200 containers later after few minutes faragates in used. you can simple say “Scale from 2 to 200 containers if CPU > 60%”

🛠 You create a Task Definition (container image, memory, CPU)

🚀 You run a Service on ECS with Fargate launch type

📈 Set up Auto Scaling rules (based on CPU, memory, or queue length)

🎯 Fargate automatically scales containers as needed

- billing -> pay for CPU and memory used per task (only while they are running)