## introduction

- [[what is aws]]:

- It's full form is amazon web services, its main functionality is to help with cloud computing to run the applications. So we create the applications and we want to run those applications, if we have our own physical; servers we can only accomodate the usage of those applications based on the servers available (called on-premises). 
- As the application usage grows, we get more servers and cost us a lot to buy, manage and maintain. But with cloud computing, we only pay for the usage but not servers, the hardware is handled by the cloud service providers like AWS and we only use it based on our requirement. and the applications run on a super-powerful computer somewhere far away. These are on-demand and scalable. 

Use of cloud computing:

- infrastructure is maintained and managed externally
- pay-as-you-go to avoid upfront costs
- nearly unlimited scalability with on-demand resources
- automatically manages maintennace and updates
- quickly adapt to demand changes, providser takes care of all the updates and security (new services can be launched in minutes)

Key characterists of cloud computing

- on-demand access - resources can be provisioned whenever needed
- access from anywhere - users can access the resources from any device and anywhere with internet access
- shared resources - multi-tenant environment to maximise efficiency.
-scalability - services are elaborated automatically to meet the demand of end users.
- pay-as-you-go - aligns pay for actual usage, avoid over-provisining & over spending


# Shared responsibility model

AWs is responsible for the security of the hardware, network & storage at the data centres. You are responsible for usage of the AWS services and your applocations  that run on their servers. 

- Aws is reponsible for keeping physical servers safe, managing infrasture and ensuring hardware is upto date.

- we are responsble for the authentication, authorization, security & software services updated, managing applocations and data 

Example: Leasing apartment -> Landlord is AWS (he takes care of the building and infrastructure overall), we as tenants are responsible for the furniture and installing the security systems. if someone breaks in because the door was open its on us. 

# RDS

OS patching, database engine setup, automatic backups is taken care by AWS, we need to set the configuarion, user permissions and data security manage (encryption of data at rest or in transit)the data and load the data.
example: email, it provides the email services working updated and backedup, but we need to set up the strong password & access, how many emails are being sent and who are they sent to.

# lambda 
the whole setup is given by the aws, but we still need to setup code development, function configuration and setting proper permissions who has access, when to run it (IAM). 
example: automatic motion sensor: aws provodes electricity, maintenance & wiring. but we need to configure when it will be aftivated based on our requirement like when someone passes by. 

# key benefits of shared responsibility shift
- reduce operational burden - (aws does os patches, updates, managing infrastructure)
- Scalability - automatically scales up and down teh services based on the demand. Ex: when sales go up on black friday.
- reliability - aws data centres have built-in redundancy and backup which inturn reduces downtime (no server failures).
- seamless integration - services work together making it easy to transition from one service to another. first we can start by just using their server and then we can use the database services as our business grows. we can chose the services based on the controla nd the amount of automation we are looking for. as we take up this services we can worry less of the other factors and focus more on innovation.


- As a beginner, from this course we will understand various concepts:

# cloud concepts -> benefits of cloud computing
# security and compliance -> shared responsibility model, it will help with security lof the cloud, identity and compliance standards
# cloud technology and services -> core services: compute, storage, networking and databases
# billing, pricing & support -> AWS pricing models, cost managemnet, support plans


Types of cloud services AWS  provides:

# Iaas: Infrastructure as a service

- Users rent infrastructure on pay-as-you-go basis. We only be charged for the amount of usage.
- providers manage the physical hardware, while we handle the operating systems and applications.

Example: Pizza -> we buy ingredients and we make the pizza at home from the scratch. In cloud, the ingredients are provided we have to make the pizza ourselves. 

Let's say you are a devloper, you spinup EC2 instance, you rent it and install LInux, apache ansd web cpde and you are incharge of everything in that server. 

when you need full control, and need custom software (legacy applications)

# Paas: Platform as a service

- It works on top of Iaas, here the operative systems, middleware and the hardware infrastucture is taken care by the provider where we only focus on building the applications.
- providers offer hardware, software tools and hosting.

Example: Pizza -> you are provided with the oven and the base, you put the toppings and bake it per your preference. 

Let's say you are  adevloper, ypu only need to the app logic and code to run the applixation. all the other setup is taken care by provider OS, runtime, server etc. yu only concentrate on your app code and make it work.

- Fast app deployment, you need app code.

# Saas: Software as a service

Readily built software over the intrenet, that you use over the internet for your tasks. you dont worry abou how its built and where it runs. 

You just login and use the service. Like writinga doc on google docs, you dont worry about servers, codes, updates. it'll all be handled for you. End users access the software visa web browsers or API.

Example: Pizza -> readymade pizza made is delivers through dominos. you dont worry about how to make it, what to use to make the pizza. you just consume the pizza that is delivered by dominos.

use-ready tools and software.


AWS Region and availability zones

- AWS datacentres are spread across multiple regions. A region iks a geaographical area that houses multiple availability zones

_ availability zones are the group of data cenrees avaiulable in a region which has independent power, cooling and networking.

- This means, if one data centre goes down the services are transferred or extended to the other data centres in the availability zones within a region. because of which the risk of downtime is less, increasing the performances in the organizations.

-This is possible with the mechanism called load balancing, when the data centres autofailure happens they automatically moves the workload tpo the healthy AZ's.



