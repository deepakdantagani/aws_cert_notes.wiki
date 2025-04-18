- fully managed data base services that means Aws handles tasks like infrastructure, backups and scaling. you dont have to do taht heavy lifting work.

- Dynamo DB is the fast, flexible, NOSql data base for high performance use cases.

- uses key value and document data models which makes perfect for things like user profiles, shopping carts or game states where data structures dont always fit neatly into traditional roles and columns

- Flexible, document/key-value based (db.users.find({ age: { $gt: 25 }, country: "USA" });)

- Automatically scales to handle high traffic workload.

1) automatically adjusts capacity based on the demand.
2) single digit milli second response (best for gaming or ecommerce sites)
3) Replicates data accross multiple AWS regions for global access.
4) pay only for the read and write operations used.

- Built in support for high availability and durability.

- Use case : applications requiring high speed and low latency data access (dashboards, analytics and systems that needs instant response at nay scale).

storing user data sesions for web and mobile app;lications

Internet of Things (IoT) applications that collect real time data like sensors, streaming temperatures, traffic or location updates.

Gaming leaderboards and recommendations (process and retrive data instantly accross millions of users )


*** speed, scale and flexilibity.

Read Replicas are read-only copies of your database that are created and automatically updated from your primary (writer) database.

They help you scale read-heavy workloads by offloading read traffic from the primary database.

