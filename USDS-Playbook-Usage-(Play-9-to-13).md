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
