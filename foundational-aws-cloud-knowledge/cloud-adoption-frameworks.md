
- comapnies should migrate to cloud aligning with business goals, without disrupting operations and making sure to keep the data secure. for this very same reason cloud adoption frameworks and migration strategies came into picture.

- cloud adoption framework is organized into six main perspectives each representing a critical area of consideration during a cloud transformation.

# business perspective -> cloud strategies with business outcomes. - Align cloud with goals & ROI
# people perspective -> adressing skills, organizational change, and roles - Ensure people have the right skills
# governance perspective -> ensures compliance, control & risk management. - 	Stay compliant and in control
# platform perspective -> infrastructure & application architechture - Build strong infrastructure
# security perspective -> identity, access managemnt and data protection. - 	Protect data and control access
# operations perspective -> ensures operational efficiency and resiliency - Keep everything running smoothly

- The framwork help create a step-by-step roadmap so migrations can happen in phases with testing and safeguards in place to avoid service disruptions.

Advantages of cloud adoption framework 

- provides a cloud adoption roadmap
- identifies potential challenges -> roadblocks, skill gaps and security concerns
- helps optimize costs, performance and security -> finetune your performance, control your spending and tightening up security

Realworld imoact of CAF:

- accelerated e-commerce expansion -> to scale faster and expand globally without compramising on performance and customer experience.
- improved risk mangement and data governance -> health care companies have migrated to cloud and accelerated digital health services without disrupting HIPAA rules making the records accesible and patient care more responsive.
- smart factory solutiosn using IoT and  cloud -> without compramising in governanace and risk managemnt.

Business benefits of AWS CAF

- cost optimization -> identify where the resources are under-utilized and scale them accordingly
- performance tracking -> better visibility into systems and KPI's, organizatons can measure progress and adjust strategies in real time.
- security and compliance -> security is built in the system framework and not added later, this helps reducing risk and strengthening trust.
- smarter innovations -> clear path forward, temas are empowered to build, test and release new ideas faster.
- ensures cross-functional collaborations -> ensures IT, operations, security and business leaders move in the same direction.


Three core strategies to consider when migrating to cloud (3 R's)
- Rehost -> lift and shift , moving the application to cloud without changing its architecture.
- Re-platform -> moving self-managed data bases to mange services, but core app stays the same.
- Refactor -> re-architecting application to fully take advantage of cloud features like auto scaling and micro services.

 Real-World Scenarios
💼 Example 1: A financial company with a legacy app
👉 Rehost: Just wants to move away from aging hardware. Time is tight.

💼 Example 2: A startup that grew fast
👉 Re-platform: Keeps its Node.js backend but uses RDS instead of self-hosted PostgreSQL.

💼 Example 3: An e-commerce site preparing for Black Friday
👉 Refactor: Breaks into microservices so it can auto-scale based on demand and avoid crashing.

These migration stragies depend upon : application complexity, business objective budget and resources, compliance and risk.

AWS tools for easy migration:

- AWS migration hub -> dashboard for tracking migrational activities.
- AWS application migration service -> for simplifying re-hosting or lift and shift applications.
- AWS trusted advisor (exoerienced cloud consultant) -> offers recommendations of performance, cost optimization & security before, during and after the migration.


Data migration

- This is one of the trickiest parts, AWS provided 2 services:

# AWS Snowball: physical device provided by AWS to transfer large sets of massive datasets. handles terabytes to petabytes of data where network-based transfer isnt possible.
- ideal for limited bandwidth scenarios.(when time and bandwidth are constraints and data is encrypted and tracked end-to-end and it stays protected through out the process)

# AWS Database migration service: workloads that are online and need minimal downtime. (this works perfect for those migrations where hour applications cant afford to shut down the critical systems during the move )
- supports homogenous to heterogenous migrations.
- *** resal time replication during migration (your source database keeps running as your data is shynced to the target).
- migrate straight into AWS (RDS, Aurora, redshift and others).

Use cases of data base migration to cloud:

- enterprise backup migration (moving years of archive files or server backups)
- Hybrid cloud setup -> part of infra stats on premises and part moves to AWS.
- Health care data migration -> where there are regulatory concerns require secure trackable movemnt of sensitive data.
- Database modernozaton: upgrading legacy databases and moving them to cloud-native platforms like aurora, redshift.

Six pillars of well architected framework: 

- The pillars include Security, Cost Optimization, Reliability, Performance Efficiency, Operational Excellence, and Sustainability.

