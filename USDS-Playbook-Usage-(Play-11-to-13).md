
## Play 11: Manage security and privacy through reusable processes

### CHECKLIST

***

**Play 11.Checklist 1 - Contact the appropriate privacy or legal officer of the department or agency to determine whether a System of Records Notice (SORN), Privacy Impact Assessment, or other review should be conducte**

As part of the Prototype submission, we contacted the privacy/legal officer of IBM and determined that a System of Records Notice is not required.  However, if this work were for a federal government organization, we evaluated the Systems of Records notice published at the [Department of Homeland Security](https://www.dhs.gov/system-records-notices-sorns for the Federal Emergency Management Agency as guidance for our effort) .  Per the federal definition, " A system of records is a group of any records under the control of any agency from which information is retrieved by the name of the individual or by some identifying number, symbol, or other identifier assigned to the individual."  There are many scenarios in which FEMA uses person data.  For example,  the primary function of the National Emergency Family Registry and Locator System (NEFRLS) System of Record is to reunify families, anyone who may have trouble locating a family member during a disaster is welcome to register. NEFRLS is a nationally accessible and web-based system that allows adults, including medical patients, who have been displaced by a disaster or emergency to voluntarily enter personal information into a database to assist with the reunification process.


***

**Play 11.Checklist 2 - Determine, in consultation with a records officer, what data is collected and why, how it is used or shared, how it is stored and secured, and how long it is kept**

For the prototype project data is collected related to resident location information including street address, zip code and cell phone number for texting.  We did not address this item for the prototype.  However, if this application were used in a production environment, policies would need to be developed regarding privacy protections, the length of time the data is saved and updated.  Because the number of notifications a user may receive may vary, it may be desirable to send a notification on an annual basis or some other period, requesting that users confirm their information used for notification.  


***

**Play 11.Checklist 3 - Determine, in consultation with a privacy specialist, whether and how users are notified about how personal information is collected and used, including whether a privacy policy is needed and where it should appear, and how users will be notified in the event of a security breach**

As part of the production deployment of the notification application, the project team would finalize the approach for collection personal information and identifying to users how the information used.  A Privacy Policy would need to be provided. Additionally, policies would need to be identification regarding how users are notified in the event of a security breach.  Presumably, the security breach notification approach would align with the particular organization/government who adopted the notification application.  


***

**Play 11.Checklist 4 - Consider whether the user should be able to access, delete, or remove their information from the service**

The user will be able to add, modify, or delete information from the service.  We have Manage Profile feature for the users, who can access and edit/change their profiles.  Users (residents) can also cancel their account.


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

In the application, there is an edit/manage profile feature, where the user (residents) can access, correct, delete, or remove their personal information.  They can also cancel their account from the service.

***

**Play 11.Key Question 4 - Will any of the personal information stored in the system be shared with other services, people, or partners?**

The information in the system will not be shared with anyone other than the reviewers of the prototype application and anyone with developer access (i.e., the IBM Bluemix Garage).  We are using open source technologies, including Twilio which will also have access to the data, but they will not be able to share stored data.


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

We are monitoring system performance using [New Relic](https://github.com/ibmbluemixgarage/caliconnects/blob/documentation/Metrics%20and%20Research/Metrics%20Report.pdf), Bluemix service, and ELK stack logging.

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

**Play 12.Key Question 4 - What is the targeted average response time for your service? What percent of requests take more than 1 second, 2 seconds, 4 seconds, and 8 seconds?**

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

[We use InVision tool for A/B testing.](https://www.invisionapp.com/)

***

**Play 12.Key Question 13 - How do you measure customer satisfaction?**

We conducted usability and usefulness testing with the users, interviews them and solicit their feedback to understand what worked and what could be improved on the next builds.


***




## Play 13: Default to open

### CHECKLIST

***

**Play 13.Checklist 1 - Offer users a mechanism to report bugs and issues, and be responsive to these reports**

Currently, we capture feedback from the users, and create new stories or chores/tasks on our Product Backlog in Trello (the tool to manage stories and tasks) for issues reported by them.  

With XP (Extreme Programming) Agile method, written test scripts run automatically.  We fix the bugs immediately until the build is clean (i.e., no errors when running and testing the build).

Theoretically we could activate the email link under 'i' icon, for the users to report bugs and issues, when deploying the system in production.  We could also create a FAQ (Frequently Asked Questions) page and/or community page for users to search for solution and collaborate with other users with similar issue.


***

**Play 13.Checklist 2 - Provide datasets to the public, in their entirety, through bulk downloads and APIs (application programming interfaces)**

Not applicable at this time, since we are using government datasets, i.e., not providing our own.   All data used are public and pulled from NOAA (National Oceanic and Atmospheric Administration).

***

**Play 13.Checklist 3 - Ensure that data from the service is explicitly in the public domain, and that rights are waived globally via an international public domain dedication, such as the “Creative Commons Zero” waiver**

Not applicable in prototype phase, since we are not providing a dataset.


***

**Play 13.Checklist 4 - Catalog data in the agency’s enterprise data inventory and add any public datasets to the agency’s public data listing**

We did not catalog any data in any agency's enterprise data inventory as part of the prototype application.  Therefore, it was also not necessary to add any public datasets to the agency's public data listing.  If this application were authorized by a government organization to be used in production, there likely would be a number of enterprise data sets that would be used and could be added to the agency's public data listing.  For example, the California Open Data Portal contains a variety of data sets available to the public (https://data.ca.gov/) categorized by function (e.g., buildings, economy and demographics, fleet and transportation) as well as by organization (e.g., Office of Environmental Health Hazards, and California Environmental Protection Agency).

***

**Play 13.Checklist 5 - Ensure that we maintain the rights to all data developed by third parties in a manner that is releasable and reusable at no cost to the public**

This is not applicable to the prototype.  

For any third party, including but not limited to apps, we could require that the data be shared publicly, if compensated or otherwise.


***

**Play 13.Checklist 6 - Ensure that we maintain contractual rights to all custom software developed by third parties in a manner that is publishable and reusable at no cost**

This is not applicable to the prototype as we did not obtain any custom software developed by third parties.  

As part of the prototype, IBM created the source code, it is open for public use on GitHub and reusable at no cost.  


***

**Play 13.Checklist 7 - When appropriate, create an API for third parties and internal users to interact with the service directly**

We are providing API access to the alerts Alan (the Admin) creates, and documenting this with Swagger (an open source framework to design, build, document, and consume APIs).


***

**Play 13.Checklist 8 - When appropriate, publish source code of projects or components online**

All source codes are published in GitHub. 

LISA:  the link will change (ask Savannah on the final link) (Posted note on SLACK noon central)

***

**Play 13.Checklist 9 - When appropriate, share your development process and progress publicly**

We are using the Twitter hashtag "#adpqrefresh" to  provide information about our development process and progress publicly available.  We have created videos posted on YouTube and provided the committed files in GitHub.  

***



### KEY QUESTION

***

**Play 13.Key Question 1 - How are you collecting user feedback for bugs and issues?**

In general, the prototyping team used a variety of methods for collecting user feedback including from the interviews, surveys, participation in design sessions, usability testing, and response to user tests.

For any issues we collected from the users, we create new stories or chores/tasks on our Product Backlog in Trello (the tool to manage stories and tasks)

With respect to software bugs, we fix those immediately until unit test pass 100%.  We are using XP (Extreme Programming) Agile method, where developers do pair-programming (i.e., check each other's code), and write test scripts for fail scenarios.  The tests will run automatically during the build, and the build cannot be released until the bugs are fixed (in other words, the build must pass a series of verification tests to be in a good state).

***

**Play 13.Key Question 2 - If there is an API, what capabilities does it provide? Who uses it? How is it documented**

We are providing API access to the alerts, and it is documented through Swagger (an open source framework that helps in the design, build, document, and consume APIs).


***

**Play 13.Key Question 3 - If the codebase has not been released under an open source license, explain why.**

All of our project work/code is released under the Apache 2 open source license.


***

**Play 13.Key Question 4 - What components are made available to the public as open source?**

Entire source code repository is available to the public on GitHub.


***

**Play 13.Key Question 5 - What datasets are made available to the public?**

We are not making any datasets available as part of the publication of the prototype.  


***

