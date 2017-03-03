[Go to Play 1 - 8](https://github.com/ibmbluemixgarage/shiny-fawn/wiki/USDS-Playbook-Usage-%28Play-1-to-8%29)

## Play 9: Deploy in a flexible hosting environment

### CHECKLIST

***

**Play 9.Checklist 1 - Resources are provisioned on demand**

Since the application is built on IBM Bluemix you can automatically manage your application capacity. By using the Auto-Scaling service to automatically increase or decrease the compute capacity of the application. The number of application instances are adjusted dynamically based on the Auto-Scaling policy that is defined


***

**Play 9.Checklist 2 - Resources scale based on real-time user demand**

Same as above.  Since the application is built on IBM Bluemix you can automatically manage your application capacity. By using the Auto-Scaling service to automatically increase or decrease the compute capacity of the application. The number of application instances are adjusted dynamically based on the Auto-Scaling policy that is defined


***

**Play 9.Checklist 3 - Resources are provisioned through an API**

Part of Bluemix Garage methodology is continuous deployment which provides a tool chain to automate the continuous deployment of the application. In IBM Bluemix DevOps Services, the Build & Deploy feature, which is also known as the pipeline, automates the continuous deployment of your projects. In a project's pipeline, sequences of stages retrieve input and run jobs, such as builds, tests, and deployments.  Bluemix provides a DevOps Tool chain to support the developer in continuous deployment.


***

**Play 9.Checklist 4 - Resources are available in multiple regions**

Not required for this prototype since there is minimal load on the system.  When needed for production, our data centers are on cloud and hosted in multiple regions to cover 24/7 run time.  


***

**Play 9.Checklist 5 - We only pay for resources we use**

The prototype application team only paid for resources that were used.  In this context, the resources included are as follows:  
1 GB of Bluemix runtime capacity, a basic tier of Postgres (for database), and Twilio (paid per message).

***

**Play 9.Checklist 6 - Static assets are served through a content delivery network**

Currently, our Rails app is serving up assets from in memory, as is typical for an MVP.  In the future, we would use the CDN (Content Delivery Network) service on Bluemix.


***

**Play 9.Checklist 7 - Application is hosted on commodity hardware**

Yes, it is.  Our application is hosted on Bluemix (a hybrid platform), which runs on a local, dedicated commodity hardware/environment of the SoftLayer cloud infrastructure.

***




### KEY QUESTION

***

**Play 9.Key Question 1 - Where is your service hosted?**

The service is hosted on Bluemix Public platform with CloudFoundry.


***

**Play 9.Key Question 2 - What hardware does your service use to run?**

PureApplication System on POWER® are cloud-in-a-box configurations. They are fully integrated systems that include hardware, software, hypervisors, and network devices, all converged in a single physical box and managed through a unified console.


***

**Play 9.Key Question 3 - What is the demand or usage pattern for your service?**

Bluemix provides services such as AutoScaling which allow for dynamic scalability both vertically and horizontally across multiple instances. 


***

**Play 9.Key Question 4 - What happens to your service when it experiences a surge in traffic or load?**

Since the application is built on IBM Bluemix you can automatically manage your application capacity. By using the Auto-Scaling service to automatically increase or decrease the compute capacity of the application. The number of application instances are adjusted dynamically based on the Auto-Scaling policy that is defined

***

**Play 9.Key Question 5 - How much capacity is available in your hosting environment?**

Since the application is built on IBM Bluemix with data centers across North America, Europe and Asia compute capacity is almost limitless since you can provision cloud resources when and where you need them. Each data center is connected to our global private network, making data transfers faster and more efficient anywhere in the world.


***

**Play 9.Key Question 6 - How long does it take you to provision a new resource, like an application server?**

To provision a new resource only takes minutes in Bluemix.  


***

**Play 9.Key Question 7 - How have you designed your service to scale based on demand?**

Yes. Bluemix provides a mechanism to deploy additional, identical nodes of your application by autoscaling. Autoscaling is an elastic process whereby more resources are provisioned as the load increases and deprovisioned as the demand for the resource slackens. Autoscaling is designed to optimize performance to meet the SLAs without overprovisioning resources.

***

**Play 9.Key Question 8 - How are you paying for your hosting infrastructure (e.g., by the minute, hourly, daily, monthly, fixed)?**

There are multiple options available for usage which can be negotiated.  Generally, it is by the minute.


***

**Play 9.Key Question 9 - Is your service hosted in multiple regions, availability zones, or data centers?**

Yes. IBM Bluemix has data centers across the globe in North America, Europe, and Asia, customers can provision cloud resources where (and when) they need them. Each data center is connected to our global private network, making data transfers faster and more efficient anywhere in the world. 
IBM has over 30 data centers across the world; locations are added periodically.  

***

**Play 9.Key Question 10 - In the event of a catastrophic disaster to a datacenter, how long will it take to have the service operational?**

Because Bluemix has over 30 datacenters located across the world, multiple instances of applications can be run across multiple regions so there is no down time.  


***


**Play 9.Key Question 11 - What would be the impact of a prolonged downtime window?**

There is no impact since the application can run across multiple regions in Bluemix. IBM has invested in creating data centers across the world to prevent the impacts of prolonged down time.  


***

**Play 9.Key Question 12 - What data redundancy do you have built into the system, and what would be the impact of a catastrophic data loss?**

High availability for applications is a core feature of the Bluemix Platform based on the core capabilities of Cloud Foundry.  Bluemix constantly monitors the health of running applications and restarts automatically on failure.

Examples of features for High Availability and Disaster Recover (DR) Features such as Active/Active include the following:

• Active/Active Configuration across Primary Site and Secondary Site

• Microservices deployed across two Bluemix regions provides 99.95% availability

• Recovery Time Objective: Negligible; Global load balancer will identify primary site loss and automatically route traffic secondary site

• Recovery Point Objective: Negligible; No data loss due to the services Continuous Replication


***

**Play 9.Key Question 13 - How often do you need to contact a person from your hosting provider to get resources or to fix an issue?**

There are multiple options for provider services based on Severity issues.  For Premier service response objectives are 15 minutes to Standard as one hour.  This is a one phone call service available 24x7


***


## Play 10: Automate testing and deployments

### CHECKLIST

***

**Play 10.Checklist 1 - Create automated tests that verify all user-facing functionality**

The tests were written based on features.  These tests were then automated and applied to the build pipeline using Bluemix DevOps pipeline.


***

**Play 10.Checklist 2 - Create unit and integration tests to verify modules and components**

We used rspec and capybara to run our unit testing, and capybara to run integration test


***

**Play 10.Checklist 3 - Run tests automatically as part of the build process**

Bluemix build and deploy are being utilized to run the test scripts as part of the build process.


***

**Play 10.Checklist 4 - Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques**

Bluemix build and deploy are being utilized to run the test scripts as part of the build process.  The build and deploy are based on manifest file.


***

**Play 10.Checklist 5 - Conduct load and performance tests at regular intervals, including before public launch**

We are currently only monitoring memory, CPUs, and response time for the prototype phase.  Theoretically we could perform load and performance testing at regular intervals when deploying the system in production.


***




### KEY QUESTION

***

**Play 10.Key Question 1 - What percentage of the code base is covered by automated tests?**

We used Test Driven Development (TDD) as part of our prototype development effort;  that is, we write test scripts for each feature.  All tests run automatically.


***

**Play 10.Key Question 2 - How long does it take to build, test, and deploy a typical bug fix?**

Typically, it is less than a day in the Bluemix garage environment.


***

**Play 10.Key Question 3 - How long does it take to build, test, and deploy a new feature into production?**

Typically, it is less than a day in the Bluemix garage environment.


***

**Play 10.Key Question 4 - How frequently are builds created?**

Builds are created multiple times a day.


***

**Play 10.Key Question 5 - What test tools are used?**

We are using Request Specification (RSpec) and Capybara testing tools for automation and integration test.   

RSpec is a testing tool for Ruby, created for behavior-driven development (BDD). RSpec is the most frequently used testing library for Ruby in production applications. Even though RSpec  has a rich and powerful DSL (domain-specific language), it is a simple tool which can be used quickly.  

Capybara is a web-based test automation software that simulates scenarios for user stories and automates web application testing for behavior-driven software development.   Capybara is part of the Cucumber testing framework written in the Ruby programming language that simulates various aspects of a web browser from the perspective of a real user.


***

**Play 10.Key Question 6 - Which deployment automation or continuous integration tools are used?**

Bluemix build and deploy which are based on Jenkins, which is an open source tool.


***

**Play 10.Key Question 7 - What is the estimated maximum number of concurrent users who will want to use the system?**

This is not a live system, therefore it's N/A.


***

**Play 10.Key Question 8 - How many simultaneous users could the system handle, according to the most recent capacity test?**


This is not a live system, therefore it's N/A.

***

**Play 10.Key Question 9 - How does the service perform when you exceed the expected target usage volume? Does it degrade gracefully or catastrophically?**

This is not a live system, therefore it's N/A.


***

**Play 10.Key Question 10 - What is your scaling strategy when demand increases suddenly?**

Bluemix allows automatic vertical scaling.

***


## Play 11: Manage security and privacy through reusable processes

### CHECKLIST

***

**Play 11.Checklist 1 - Contact the appropriate privacy or legal officer of the department or agency to determine whether a System of Records Notice (SORN), Privacy Impact Assessment, or other review should be conducte**

As part of the Prototype submission, we contacted the privacy/legal officer of IBM and determined that a System of Records Notice is not required.  However, if this work were for a federal government organization, we evaluated the Systems of Records notice published at the Department of Homeland Security for the Federal Emergency Management Agency as guidance for our effort (link:  https://www.dhs.gov/system-records-notices-sorns) .  Per the federal definition, " A system of records is a group of any records under the control of any agency from which information is retrieved by the name of the individual or by some identifying number, symbol, or other identifier assigned to the individual."  There are many scenarios in which FEMA uses person data.  For example,  the primary function of the National Emergency Family Registry 
and Locator System (NEFRLS) System of Record is to reunify families, anyone who may have trouble locating a family member during a disaster is welcome to register. NEFRLS is a nationally accessible and web-based system that allows adults, including medical patients, who have been displaced by a disaster or emergency to voluntarily enter personal information into a database to assist with the reunification process.


***

**Play 11.Checklist 2 - Determine, in consultation with a records officer, what data is collected and why, how it is used or shared, how it is stored and secured, and how long it is kept**

For the prototype project data is collected related to resident location information including street address, zip code and cell phone number for texting.  We did not address this item for the prototype.  However, if this application were used in a production environment, policies would need to be developed regarding privacy protections, the length of time the data is saved and updated.  Because the number of notifications a user may receive may vary, it may be desirable to send a notification on an annual basis or some other period, requesting that users confirm their information used for notification.  


***

**Play 11.Checklist 3 - Determine, in consultation with a privacy specialist, whether and how users are notified about how personal information is collected and used, including whether a privacy policy is needed and where it should appear, and how users will be notified in the event of a security breach**

As part of the production deployment of the notification application, the project team would finalize the approach for collection personal information and identifying to users how the information used.  A Privacy Policy would need to be provided. Additionally, policies would need to be identification regarding how users are notified in the event of a security breach.  Presumably, the security breach notification approach would align with the particular organization/government who adopted the notification application.  


***

**Play 11.Checklist 4 - Consider whether the user should be able to access, delete, or remove their information from the service**

The user will be able to add, modify, or delete information from the service.  We have Manage Profile feature for the users, who can access and edit/change their profiles.  Delete account feature from the service will be added into the future release.


***

**Play 11.Checklist 5 - “Pre-certify” the hosting infrastructure used for the project using FedRAMP**

IBM Bluemix data centers for government workloads were designed and built to meet the strictest standards of the U.S. government. We’ve employed the security and privacy controls, and all IBM Bluemix data centers for government use meet FedRAMP standards and are audited regularly in our SOC 2, Type II reports.


***

**Play 11.Checklist 6 - Use deployment scripts to ensure configuration of production environment remains consistent and controllable**

We use the CloudFoundry manifest file to maintain our deployment configuration.
Cloud Foundry is an open source cloud platform as a service (PaaS) on which developers can build, deploy, run and scale applications on public and private cloud models. VMware originally created Cloud Foundry and it is now part of Pivotal Software.  


***




### KEY QUESTION

***

**Play 11.Key Question 1 - Does the service collect personal information from the user? How is the user notified of this collection?**

Users go through a sign-up process and voluntarily provides information to the notification of service.   The user is notified via text message after registering for the application.  


***

**Play 11.Key Question 2 - Does it collect more information than necessary? Could the data be used in ways an average user wouldn't expect?**

We plan to only collect phone number, home address and other addresses of interest, email, and name.  Beyond that, we are not collecting any other information.  Also, beyond the use of this prototype, we are not using the data in any way an average user would not expect.

***

**Play 11.Key Question 3 - How does a user access, correct, delete, or remove personal information?**

In the application, there is an edit/manage profile feature, where the user can access, correct, delete, or remove their personal information.  They can also cancel their account from the service.

***

**Play 11.Key Question 4 - Will any of the personal information stored in the system be shared with other services, people, or partners?**

The information in the system will not be shared with anyone other than the reviewers of the prototype application.  We are using open source technologies, including Twilio which will also have access to the data, but they will not be able to share stored data.


***

**Play 11.Key Question 5 - How and how often is the service tested for security vulnerabilities?**

The application is hosted on a secured Bluemix platform.  We run cloud application security scan before every major release, and not in the prototype phase.  


***

**Play 11.Key Question 6 - How can someone from the public report a security issue?**

The application will support the ability for the public to report a security issue.  The user will be able to click the 'I' (for 'Information') button and send an email via the form provided in the application.   The ability to demonstrate this feature was part of the Minimum Viable Product (MVP).  The capability of capturing the email, responding to the email, and managing the emails was not part of the Minimum Viable Product and would be built if the prototype were accepted and a decision made to continue to build out the product.


***




## Play 12: Use data to drive decisions

### CHECKLIST

***

**Play 12.Checklist 1 - Monitor system-level resource utilization in real time**

We are monitoring the service using the following tools: New Relic, Bluemix service, ELK stack logging, and the Bluemix autoscale service.


***

**Play 12.Checklist 2 - Monitor system performance in real-time (e.g. response time, latency, throughput, and error rates)**

We are monitoring system performance using New Relic, Bluemix service, and ELK stack logging.

(LISA:  Please add this link to New Relic:
https://ibm.box.com/s/5lylzlu0s448ukba9bs8z7ld8gp8mfww)


***

**Play 12.Checklist 3 - Ensure monitoring can measure median, 95th percentile, and 98th percentile performance**

This type of monitoring could be established when the software is planned for production after evaluating and estimating metrics for production volumes.  Monitoring tools we use could measure performance at the levels identified

***

**Play 12.Checklist 4 - Create automated alerts based on this monitoring**

Automated Alerts can be auto-generated by the service.  This could be established when deploying the system in production.


***

**Play 12.Checklist 5 - Track concurrent users in real-time, and monitor user behaviors in the aggregate to determine how well the service meets user needs**

We are currently only monitoring memory, CPUs, and response time for the prototype phase.  Theoretically we could track and monitor users in real-time when deploying the system in production.


***

**Play 12.Checklist 6 - Publish metrics internally**

We are currently monitoring memory, CPUs, and response time metrics for the prototype phase.

***

**Play 12.Checklist 7 - Publish metrics externally**

We are currently monitoring memory, CPUs, and response time metrics for the prototype phase.

***

**Play 12.Checklist 8 - Use an experimentation tool that supports multivariate testing in production**

Not applicable in prototype phase.  Theoretically we could set this up when deploying the system in production.

***





### KEY QUESTION

***

**Play 12.Key Question 1 - What are the key metrics for the service?**

A variety of key metrics are available for the service.  These include, for example: 

- how long it takes for users to sign up for the notification service
- the number of emergency and non-emergency notifications sent in various time intervals (e.g., weekly, monthly, annually)  

- the number of notifications sent via geographic area (e.g., weekly, monthly, annually) 

- the number of notifications that did not reach the intended users (failed delivery attempts) 

- the number of notifications by type (e.g., emergency - earthquake, flood, etc. and/or non-emergency, civic actions, etc.) 

- how many sign up via a conversion approach for other emergency management systems vs. visit to the application

- how long does the average page take to respond.  

We would establish metrics to evaluate the usage of the application when deploying the system in production.

For the prototype, the super admin user (developer team) is able to see the number of sign-ups.


***

**Play 12.Key Question 2 - How have these metrics performed over the life of the service?**

The prototype timeframe was only four weeks.  We did not evaluate this metric during the life of the prototype.  As indicated from the previous question, however, various metrics would be collected related to the notification service and measured over time when deploying the system in production.  


***

**Play 12.Key Question 3 - Which system monitoring tools are in place?**

We have set up new relic, Bluemix service, ELK stack logging, and the Bluemix autoscale service for monitoring system performance.


***

**Play 12.Key Question 4 - What is the targeted average response time for your service? What percent of requests take more than 1 second, 2 seconds, 4 seconds, and 8 seconds?
**

We use new relic tool that can provide the average response time for the service.  Theoretically we could define the targeted average response time for the service requests when deploying the system in production.


***

**Play 12.Key Question 5 - What is the average response time and percentile breakdown (percent of requests taking more than 1s, 2s, 4s, and 8s) for the top 10 transactions?**

We are using New Relic, which is a performance monitoring tool that can provide these metrics.  We will run the report once we have enough users to generate meaningful report.


***

**Play 12.Key Question 6 - What is the volume of each of your service’s top 10 transactions? What is the percentage of transactions started vs. completed?**

Not applicable in prototype phase, due to insufficient data.


***

**Play 12.Key Question 7 - What is your service’s monthly uptime target?**

The Bluemix Platform has a runtime of 99.9 percent uptime target, which is stated in the SLO documentation. 


***

**Play 12.Key Question 8 - What is your service’s monthly uptime percentage, including scheduled maintenance? Excluding scheduled maintenance?**

Not applicable in prototype phase, due to insufficient historical data.  


***



**Play 12.Key Question 9 - How does your team receive automated alerts when incidents occur?**

Not applicable in prototype phase, due to insufficient historical data.

***

**Play 12.Key Question 10 - How does your team respond to incidents? What is your post-mortem process?**

Theoretically we could set up Help Desk procedures for reporting incidents and post-mortem process.


***

**Play 12.Key Question 11 - Which tools are in place to measure user behavior?**

Not applicable in prototype phase.


***

**Play 12.Key Question 12 - What tools or technologies are used for A/B testing?**

We use InVision tool for A/B testing. (https://www.invisionapp.com/)

***

**Play 12.Key Question 13 - How do you measure customer satisfaction?
**

We conducted usability and usefulness testing with the users, interviews them and solicit their feedback to understand what worked and what could be improved on the next builds.


***


### KEY QUESTION

***

**Play 11.Key Question 1 - xxxx**

yyy

***

**Play 11.Key Question 2 - xxxx**

yyy

***

**Play 11.Key Question 3 - xxxx**

yyy

***

**Play 11.Key Question 4 - xxxx**

yyy

***

**Play 11.Key Question 5 - xxxx**

yyy

***

**Play 11.Key Question 6 - xxxx**

yyy

***




## Play ###: ABC

### CHECKLIST

***

**Play 9.Checklist 1 - XYZ**

yyy

***

**Play 9.Checklist 2 - XYZ**

yyy

***

**Play 9.Checklist 3 - XYZ**

yyy

***

**Play 9.Checklist 4 - XYZ**

yyy

***

**Play 9.Checklist 5 - XYZ**

yyy

***

**Play 9.Checklist 6 - XYZ**

yyy

***

**Play 9.Checklist 7 - XYZ**

yyy

***

**Play 9.Checklist 8 - XYZ**

yyy

***

**Play 9.Checklist 9 - XYZ**

yyy

***

**Play 9.Checklist 10 - XYZ**

yyy

***


### KEY QUESTION

***

**Play 9.Key Question 1 - xxxx**

yyy

***

**Play 9.Key Question 2 - xxxx**

yyy

***

**Play 9.Key Question 3 - xxxx**

yyy

***

**Play 9.Key Question 4 - xxxx**

yyy

***

**Play 9.Key Question 5 - xxxx**

yyy

***

**Play 9.Key Question 6 - xxxx**

yyy

***

**Play 9.Key Question 7 - xxxx**

yyy

***

**Play 9.Key Question 8 - xxxx**

yyy

***

**Play 9.Key Question 9 - xxxx**

yyy

***

**Play 9.Key Question 10 - xxxx**

yyy

***



[Go to Play 1 - 8](https://github.com/ibmbluemixgarage/shiny-fawn/wiki/USDS-Playbook-Usage-%28Play-1-to-8%29)
