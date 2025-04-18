
On-Demand: pay-as-you-go model, for the jobs that are unpredicatable and the applications that cannot be interrupted. 
- No long term commitmnet, flexible to scalu-up and down instantly.
- cons -> not cpst effective for steady workloads.

*** You turn the instance off when you're done. No commitment. No upfront payment. Great for experimentation.

Reserved Instance
This model offers significant discounts upto 75%, the catch is you need to commit to an instance and region for 1- 3 year terms.
- Steady state usage (production applications)
- predictable workloads for longer period of time
- predicable billing
- cons: upfront commitment (partial or full upfront payment), less flexibility for changing instance type or region.

*** You’ve locked in compute power at a lower cost because your usage is predictable and consistent.

Spot instance
This is a bidding based pricing model, you can buy unused compute capacity for 90% off of the on-demand pricing. However the instance can be interrupted by the cloud provider with a little notice if the service in requirred elsewhere.
- flexible, fault tolerant workloads ( batch jobs, big data processing, CI/CD pipelines).
- extremely low cost, great for short, stateless tasks.
- cons -> can be terminated at any time, no service level agreement for availability.

*** This is a batch job that runs once a week and can take a few hours. If interrupted, it's no big deal. If AWS needs the capacity back, your job pauses or gets rescheduled. But for massive data scraping and analysis? Huge cost savings.

Savings plan
These are newer price model plans that are offer flexible billing for compute usage for commitment to a consistent amount of usage ($/hr) over 1 or 3 years.
- great for teams needing cost effective and flexibility instance type, region, OS etc.
- long term usage with varying workloads.
Types:

- Compute Savings Plans: Apply to any instance family, OS, or region – most flexible.

- EC2 Instance Savings Plans: Apply to specific instance family and region – more restrictive, but higher savings.

-Cons -> less discount than resrved instances but more flexilibity

*** Best part? If your pricing tool shifts from EC2 to Lambda, the discount still applies.