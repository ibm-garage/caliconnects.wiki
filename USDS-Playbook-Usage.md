## Play 1: Understand What People Need

### CHECKLIST

***

**1. Early in the project, spend time with current and prospective users of the service**

_We started interviewing with prospective users early in the project by conducting interviews with various user groups in California._

_Group 1 - The ADPQ prototype team's own experience was our starting point.  After we discussed the application and potential needs, we then contacted other users._

_Group 2 -  We interviewed an IBM employee who moved from Dublin Ireland to San Francisco within the last five years.  This person (Podge) works in a completely different group, or business unit in IBM, so he does not have an association with the team developing the prototype._

_Group 3 - We interviewed people on the street in downtown Sacramento._

_Group 4 - We used Survey Monkey to conduct a survey of potential users in California._

_Group 5 - We interviewed a manager of an emergency management center in a southern California County._

***

**2. Use a range of qualitative and quantitative research methods to determine people’s goals, needs, and behaviors; be thoughtful about the time spent**

_We applied a design thinking methodology to understand the users’ needs and goals, behaviors, and pain points.  We conducted interviews with the users, sent surveys, and ran workshops using the following methods:_

_1. Ideation of Alert types_

_2. Personas + Empathy Maps_

_3. Pain Point Identification_

_4. To-Be Storyboards_

_5. Vision Statements_

_6. Assumptions + Risks_

_7. Hypothesis_

_8. MVP (Minimum viable product) Definition_

_Understand (1-3), Explore (4), and Define (5-8)._

***

**3. Test prototypes of solutions with real people, in the field if possible**

_We used clickable prototypes to test and validate design direction with the admin and resident users. This was done through task analysis with 3 users for the Brenda (resident) sign-up flow, and we validated usefulness with an industry expert and a State Administrator for the Alan (admin) side of the application._

***

**4. Document the findings about user goals, needs, behaviors, and preferences**

_We posted our findings about user goals, needs, behaviors and preferences on the Github project repository._

***

**5. Share findings with the team and agency leadership**

_Retrospectives were conducted periodically throughout the prototype.  We learned what worked and what could be improved._

_We had weekly playbacks to share with the larger team how the working prototype was being developed. In addition, we used Slack and SameTime (our online collaboration tools) to share findings with the whole team; then we did daily stands up and team calls.   We shared our notes with the Ventura County program manager who was a user, as well._

_Also, the team was very direct with each other if something needed to be addressed immediately._

***

**6. Create a prioritized list of tasks the user is trying to accomplish, also known as “user stories”**

_User stories were created in Trello, and were prioritized during backlog grooming with the Product Owner._

***

**7. As the digital service is being built, regularly test it with potential users to ensure it meets people’s needs**

_We conducted usability and usefulness testing with the users during prototyping._

***


### KEY QUESTION

***


**1. Who are your primary users?**

_Our primary users are:  California Residents and State Officials (Administrators)._

_We created these two personas as the composites of what we learned based on interviews with users who are California residents, including a California County employee in a role similar to the Admin in Prototype B (Ventura County Admin)._

***

**2. What user needs will this service address?**

_The user needs were identified based on the set of activities the team conducted (surveys, and interviews) for the two personas:_

_Persona 1 is "Alan", the System Administrator:_
_This user's needs include the ability to refine the alert process, create and publish alerts, manage different types or categories of alerts, set automatic alerts, and measure notifications (penetration or awareness).  Additionally, the service needs to have improved visualization (able to map an area), analytics (can drill down per street, zip code, city, county, etc.)._

_Persona 2  is "Brenda", a California resident:_
_This user's needs include the ability to control the alerts that she receives, provide additional phone numbers or emails, add family network (be able to track multiple locations), and utilize social media to provide feedback and share alerts._



_Based on the prioritization, our prototype MVP is as follows (other features will be for the future releases):_

_For Alan:_

_- Login using a valid credential_

_- Create new alert notification (we call it 'Campaign')_

_- Send notification for an area (using street, zip, or city level)_

_- View created alerts (message, date & time, and recipients)_

_- View alerts events based on alert category_

_For Brenda:_

_- Sign up or Login (if user has signed up)_

_- Password setting is validated_

_- Enter profile info (phone, email, and address)_

_- Manage profile (edit phone, email, and address)_

_- Receive alerts via email and phone (based on provided address)_

_- Can view the alert and click the link provided in email or text_

_- Cancel account_




***

**3. Why does the user want or need this service?**

_We created an empathy map that was used to gain insight into our customers.  In this instance, while we used individuals for our empathy map, it also represents a group of users or customer segment.  The four quadrants of the empathy map include what the customers say, think, feel, and do.  Each member of the team used sticky notes to identify their perspectives regarding the customer.  Then, the team grouped these into similar categories._

_For Alan:_
_This user needs the service to publish concise event based alerts to engage California residents and continuously improve communication for safety and awareness._

_For Brenda:_
_This user needs the service to subscribe to receive alerts from the state based, on the location that she cares about and appropriately act on the alerts._

***

**4. Which people will have the most difficulty with the service?**

_Users who do not have access to a computer or a phone capable of receiving text messages, and users whose devices are offline would have the most difficulty with the service and would not be able to use the service._

***

**5. Which research methods were used?**

_A variety of research methods were used including  1) In person interviews 2) Surveys 3) Phone interviews with California County emergency management staff and residents.  We engaged users during the design and development of the prototype, and conducted usability and usefulness testing using a clickable prototype.  Using their feedback, we made ongoing adjustments to the prototype._

_We applied our design thinking methodology and conducted workshops using the following methods:_

_1. Ideation of Alert types (Emergency and Non-Emergency)_

_2. Personas + Empathy Maps_

_3. Pain Point Identification_

_4. To-Be Storyboards_

_5. Vision Statements_

_6. Assumptions + Risks_

_7. Hypothesis_

_8. MVP (Minimum viable product) Definition_

_These methods map to the Garage process as follows:  Understand (1-3), Explore (4), and Define (5-8)._

***

**6. What were the key findings?**

_We interviewed users from both an administrative and resident perspective to solicit their understanding of what constitutes notifications, emergency & non-emergency, as well as their pain points and opportunities._

_Our key findings:_

_- Brenda (resident user):  would like to be educated more on California alert system (who sends it, why, and what steps to be taken).  For example, some of the users do not know what Amber Alert is, when they get the notification on their phone from the state iPAWS (Integrated Public Alert and Warning System).  Residents would also like to be able to see alerts for their loved ones, who lives separately in other parts of California.  They would like to be able to have the option to opt-in or opt-out on various methods (e.g., opt to receive via email only, via phone numbers only, or both)._

_- Alan (admin user): would like to able to create and send alerts based on location proximity of the users addresses, see maps of all alert types, and maintain historical data of the alerts.  In addition, able to see the penetration rate of the alerts for analysis (e.g.,  confirmation rates, or number of unreachable users due to invalid phone numbers).  Currently, it is hard to get accurate penetration rate, since phone numbers may be landlines, which have to be removed._ 

***

**7. How were the findings documented? Where can future team members access the documentation?**

_We documented our findings in the following format:_
_- videos and photos (e.g., of the interviews and workshops)_
_- notes and reporting from the conversation with the California County rep_
_- links (e.g., websites, survey, and the survey results)_

_This information is posted in GitHub._

***

**8. How often are you testing with real people?**

_We performed the testing with real people during three weeks, once or twice a week.  We interviewed the IBM employee from a different business unit in IBM to get his feedback on our initial prototype, conducted usability testing from people on the street, and regularly have playbacks with manager of an emergency management center in a southern California County as well as with  the IBM employee._

***


## Play 2: Address the Whole Experience, from Start to Finish

### CHECKLIST

***

**1. Understand the different points at which people will interact with the service – both online and in person**

_There are various touchpoints in the process for the two types of users; resident, and public officials (administrators)._

_The resident interacts in the following ways: signing-up (after receiving notice of the application via public education or word of mouth or advertising), managing profile(s), testing SMS alerts, and, ultimately, receiving SMS alerts when the administrator user pushes a notification using our system._

_The administrative interaction with the system is through the log-in to the system when actions may be created:  create alert, view active campaigns, end a campaign, etc._

***

**2. Identify pain points in the current way users interact with the service, and prioritize these according to user needs**

_The users pain points that we identified are based on our interviews with the users, the Empathy Maps and Vision Statements through our persona Brenda (the resident), and Alan (the administrator)._

_For Brenda, the pain points are:_
_- Need better education on the state alert/notification system.  For example, currently there is a Federal system to send alert/notification through IPAWS (integrated Public Alert and Warning System) for AMBER alert.  However, many users are not aware of what AMBER alert is, why it was sent, and who sent it.  Also, it is not clear what steps that need to be taken upon receiving alert._

_For Alan, the pain points are:_
_- Current process of notifications could be simpler_
_- Number of character limit on the text message, means shorter message may not be as clear as longer ones_
_- Text messages for mobile phone may be truncated, or may be delivered out of order (as message being broken down by provider)_
_- Time consuming when analyzing penetration rate, since some #s are unreachable due to landlines, which have to be removed_


***

**3. Design the digital parts of the service so that they are integrated with the offline touch points people use to interact with the service**

_The prototype is a fully online product and there is no offline capability in the prototype, it is a responsive web application.  The administrative user must be online for access to the web application.  The resident user must be online when using the web application either when signing up for alerts, viewing or alerts or managing or view other information.  The resident user must have a cell phone capable of receiving text alerts.  In the future, the application could be expanded beyond the Minimum Viable Product, so that those users who are not capable of receiving alerts on a cell phone capable of text alerts, through other means, such as a phone call or other notification approach._

_We considered a few offline scenarios, such as a user seeing an incident and reporting it through our application for a System Administrator to be able to draft alerts or analyze data offline.  These offline scenarios are a nice-to-haves, but due to time constraints we are not implementing offline features at this time in the Minimum Viable Product (MVP)._


***

**4. Develop metrics that will measure how well the service is meeting user needs at each step of the service**

_Defined metrics are as follows (to be monitored after deployment):_

_Quantitatively:_
_Saved time for admin user.  Penetration metrics for admin user (% of user response)._

_Qualitatively:_
_How CA residents feel the safeness by using this system._


***

### KEY QUESTION

***

**1. What are the different ways (both online and offline) that people currently accomplish the task the digital service is designed to help with?**

_From talking with users, we learned that public education is a big deal.  Based on our interview with a California County Emergency Management Center, we learned that some residents do not know who is sending the alerts or why they are receiving them (i.e. Amber alerts).  Many residents learn of emergency and non-emergency from radio, TV, and other news media.  Some users are willing to sign up / opt-in to receiving weather alerts, as well as sign up for MyHazards/Cal Fires apps that send Emergency and Non-Emergency alert._

_Currently, the Admin user buys data from wireless telephone companies, receive data from white pages and yellow pages, then they send notifications.  The admin users have the ability to use Everbridge / Nixle (Emergency Notification System focusing on public safety), EAS (Emergency Alert System), IPAWS (Integrated Public Alert and Warning System), and other custom systems._


***

**2. Where are user pain points in the current way people accomplish the task?**

_For Brenda, the pain points are:_

_- Need better education on the state alert/notification system.  For example, currently there is a Federal system to send alert/notification through IPAWS (integrated Public Alert and Warning System) for AMBER alert.  However, many users are not aware of what AMBER alert is, why it was sent, and who sent it.  Also, it is not clear what steps that need to be taken upon receiving alert._

_For Alan, the pain points are:_

_- Current process of notifications could be simpler_

_- # of character limit on the text message, means shorter message may not be as clear as longer ones_

_- Text messages for mobile phone may be truncated, or may be delivered out of order (as message being broken down by provider)_

_- Time consuming when analyzing penetration rate, since some #s are unreachable due to landlines, which have to be removed_


***

**3. Where does this specific project fit into the larger way people currently obtain the service being offered?**

_The state has multiple tools it uses to provide emergency and non-emergency notifications.  For example, EAS (Emergency Alert System), WEA/Wireless Emergency Alerts (IPAWs/Integrated Public Alert & Warning System), Radio, Web, and Phone.  In addition, specific agencies have their own custom tools.  This app is more about public education for resident the user and simplifying the send features for the admin user.  However, the tools the state is currently using are pretty sophisticated._


***

**4. What metrics will best indicate how well the service is working for its users?**

_Defined metrics as follows (to be monitored after deployment) that would identify how well the service is meeting the user needs at each step._

_For Administrative user:_

_- The amount of time saved by the administrative user (as a result of having an electronic means of notification and relying on that as a primary means of notification)_

_- The number of notifications that did not reach the intended users (failed delivery attempts)_

_- The degree to which the notification service reaches residents as measured by penetration metrics targeted by the various geographic areas (such as a street level, zip code level, etc.).  Contacting residents through the Notification system will save time for the administrator and potentially save time and lives for the resident._

_For Resident users:_
_- Whether Californians feel safer as a result of using the system (for emergency notifications)_

_- Whether Californians feel the notifications are received in such a manner (timeliness and level of detail) that they are able to receive just the information they need_

_- Whether Californians have acted on the notifications (percentage of time)_

_- The degree to which notifications were received which enabled the resident to not take any action_


***


## Play 3: Make it simple and intuitive

### CHECKLIST

***

**1. Create or use an existing, simple, and flexible design style guide for the service**

_We used a design style guide in addition to the US Web Design Standards._
_We used a design style guide that we created, in addition to the US Web Design Standards._


***

**2. Use the design style guide consistently for related digital services**

_We use the same style guide for both the resident user and the administrator (these were identified by the persona "Brenda" and "Allan")._

***

**3. Give users clear information about where they are in each step of the process**

_Our prototypes for User 1 (Brenda) uses breadcrumbs to know where they are on the sign up process._
_For User 2 (Alan), we use sidebar navigation to help them understand where they are in the system._

***

**4. Follow accessibility best practices to ensure all people can use the service**

_We use the Section 508 of the Rehabilitation Act of 1973 checklist to ensure compliance: http://webaim.org/standards/508/checklist, as well as the IBM FED community’s a11y field guide.   We also searched for recent guidance and for a Technology Accessibility Playbook (https://www.section508.gov/node/320)  which we have posted in our GitHub repository_


***

**5. Provide users with a way to exit and return later to complete the process**

_Users are able to complete process (sign up) at a later time._

***

**6. Use language that is familiar to the user and easy to understand**

_We used conversational UI, that is easy to understand, to guide the users through the process (sign up)._

_The first release will be in English only, and future release could be included in other languages prioritized by the demographics associated with the California population._ 

***

**7. Use language and design consistently throughout the service, including online and offline touch points**

_We are using a Style Guide to keep a consistent language and design throughout the system._

***

### KEY QUESTION

***

**1. What primary tasks are the user trying to accomplish?**

_We identified the primary tasks based on the personas:_

_1 - Brenda (the resident user), needs to be able to create her profile, receive alerts, and click more info links on the alerts_

_2 - Alan (the admin user) needs to be able to publish alerts, manage and update alerts, track metrics of alert penetration, and use existing data to inform publishing of alerts._


***

**2. Is the language as plain and universal as possible?**

_We seek input of the language from the Usability testing and made the adjustment according to users' feedback._

***

**3. What languages is your service offered in?**

_Initially we are using English.  Other languages will be in future releases and prioritized based on demographics in the California population:  Chinese, Russian, Spanish, Vietnamese, Arabic, Armenian, Cambodian, Farsi, Hmong, Korean, Lao, and Tagalog._


***

**4. If a user needs help while using the service, how do they go about getting it?**

_The resident user will be able to send an email, if they have questions about the CaliConnect App.  We tested the help desk feature with users.  When we asked resident users how they would go about getting help, they clicked the "i" (information) icon that displayed on the page._


***

**5. How does the service’s design visually relate to other government services?**

_We are using the federal style guide applied to the State of CA brand guidelines to make the system feel like it belongs to State of CA._


***


## Play 4: Build the service using agile and iterative practices

### CHECKLIST

***

**1. Ship a functioning “minimum viable product” (MVP) that solves a core user need as soon as possible, no longer than three months from the beginning of the project, using a “beta” or “test” period if needed**

_The initial prototype went live on week 2, with limited features for Alan, the administrator.  We completed the MVP of the prototype in three weeks._


***

**2. Run usability tests frequently to see how well the service works and identify improvements that should be made**

_We performed build and deploy daily, and did the usability testing (within the team and/or with the external users) more than once a week._


***

**3. Ensure the individuals building the service communicate closely using techniques such as launch meetings, war rooms, daily standups, and team chat tools**

_The team ran daily standups, and used collaboration tools, such as Slack, Box, and Sametime._

***

**4. Keep delivery teams small and focused; limit organizational layers that separate these teams from the business owners**

_The Product Owner (PO) worked closely with 3 developers and 2 designers on a daily basis.  The PO talked with  them and other team members  on a daily basis._


***

**5. Release features and improvements multiple times each month**

_We performed build and deploy daily._


***

**6. Create a prioritized list of features and bugs, also known as the “feature backlog” and “bug backlog”**

_We have feature backlog and listed the priority for each of the features.  We implemented the XP Agile methodology, which presumes bugs to be fixed immediately after testing.  Therefore, we only track features in Trello, which is our Agile tool to manage the product/features backlog._


***

**7. Use a source code version control system**

_We utilized GitHub to control source code versioning._


***

**8. Give the entire project team access to the issue tracker and version control system**

_We granted the team access to Git (for version control system) and Trello (for issue tracker)._

***

**9. Use code reviews to ensure quality**

_Developers performed code reviews during the paired programming session._

***

### KEY QUESTION

***

**1. How long did it take to ship the MVP? If it hasn't shipped yet, when will it?**

_The prototype was ready in 3 weeks._

***

**2. How long does it take for a production deployment?**

_Running test and deploying to Production using Cloud Foundry takes a few minutes._

***

**3. How many days or weeks are in each iteration/sprint?**

_We use XP (extreme programming), which is an Agile methodology.  We have daily deployments and IPMs (Iteration Planning Meetings) two times a week.  Therefore, we have new code reveals on a daily basis._

***

**4. Which version control system is being used?**

_We are using Git, as the version control system._

***

**5. How are bugs tracked and tickets issued? What tool is used?**

_The XP Agile methodology presumes bugs to be fixed immediately when tested, therefore we only track features in Trello, which is the tool for the product backlog._

***

**6. How is the feature backlog managed? What tool is used?**

_We are using Trello tool, to manage the feature backlog, which are prioritized and groomed by Product Owner frequently.  The team provide status of each of the work item on the backlog accordingly._


***

**7. How often do you review and reprioritize the feature and bug backlog?**

_Daily.  Product Owner will add to the backlog on a daily basis; either via accepting stories and/ or creating new stories.  In addition, the product owner is responsible for updating the backlog, and works with the lead developer to ensure prioritization is taking place on a daily basis, not just in the IPMs.  As a result, we don't have a bug backlog because the bugs have to be addressed immediately (product owner will decline stories in real-time, which the development team will fix asap)._


***

**8. How do you collect user feedback during development? How is that feedback used to improve the service?**

_We conduct usability tests on new wireframes and walk users through the prototype during our playbacks to get feedback from larger team and user testers who are California residents.  One of the testers is from within the company at IBM but work for different business unit (i.e., Podge lives in California and works for Watson Health, which is not our business unit, and he provides weekly feedback on the prototype)._


***

**9. At each stage of usability testing, which gaps were identified in addressing user needs?**

_We conducted a number of usability testing, with the following results:_

_User Test 1 (Podge)_

_- Change language for Brenda account, build in help desk, allow for account creation._

_User Test 2 (Street users from Galvanize office, we tested three users and each provided new insights):_

_- Person 1 - Commented on the need for one screen, even though she enjoyed the conversational UI and thought it was pretty standard.  She also said she didn't like long amounts of text and didn't understand how many steps she would have to go through._

_- Person 2 - Made comments about social media integration.  Said she would sign-up family members and other loved ones._

_- Person 3 - Text boxes.  Didn't understand what types of notifications she would receive and the frequency of those notifications._

_User Test 3 (Ventura County Admin)_

_- Person 1 - change language for alert types, no need to include event types, simplify the UI, ensure there are some visualizations._

***


## Play 5: Structure budgets and contracts to support delivery

### CHECKLIST

***

**1. Budget includes research, discovery, and prototyping activities**

_Our budget for the prototype included time for research, discovery and prototyping activities.  We reviewed our lessons learned regarding the prior submissions and incorporated items for improvement as well.  Our budget for the prototype was completed well in advanced of the release of the Request for Interest so our team was ready to being work immediately upon release of the Request for Interest._   


***

**2. Contract is structured to request frequent deliverables, not multi-month milestones**

_Our contract with the IBM garage team requires frequent deliverables since that is the way the Garage team works.  So, the team was already experienced with the Agile method which included frequent deliverables so we could assess the project status.  Playbacks were conducted weekly to review the work completed to date and to assess our estimates to complete the prototype by March 3.  In addition, we request an Agile Coach from the IBM Competency Center for Agile Development to be part of our team to also provide another opinion regarding our status and any actions needed for improvement._  


***

**3. Contract is structured to hold vendors accountable to deliverables**

_In this case, there was no external contract since all of the work was performed internally by IBM employees. Our project plan and approach identify responsibilities for the various deliverables so everyone knew who was accountable for the various work products.  When team members identify any ambiguities that may have existed these were cleared and clarified so all team members knew their respective responsibilities._ 

***

**4. Contract gives the government delivery team enough flexibility to adjust feature prioritization and delivery schedule as the project evolves**

_In this case, our contract with the various IBM groups and team gave the team full flexibility and accountability to adjust features, prioritization and delivery schedule as the project evolved.  In retrospect, all members of the team were highly responsible and effective in their jobs._  

***

**5. Contract ensures open source solutions are evaluated when technology choices are made**

_The IBM team working on the prototype included several different groups from within IBM including most importantly the IBM Garage. The Garage team works with many open source solutions and we used open source as our de facto standard in developing the prototype.  Example of open source solutions includes Cloud Foundry, Ruby on Rails, and Trello._ 

***

**6. Contract specifies that software and data generated by third parties remains under our control, and can be reused and released to the public as appropriate and in accordance with the law**

_There was no software generated by third parties.  The data sources that were included in our prototype were those identified by the State for use in the prototype (in IBM's case, we selected Prototype B).   We have used the data sources in accordance with the applicable laws as it relates to this prototype._ 

***

**7. Contract allows us to use tools, services, and hosting from vendors with a variety of pricing models, including fixed fees and variable models like “pay-for-what-you-use” services**

_This item is not applicable to the ADPQ prototype.  Many of the tools we used were open source such or free, such as Trello._

_For any tools that required payment, these were handled through IBM company agreements; no specific fees were paid as it relates to the ADPQ prototype._   


***

**8. Contract specifies a warranty period where defects uncovered by the public are addressed by the vendor at no additional cost to the government**

_Typically, IBM contracts include a warranty period.  The ADPQ prototype was provided to enable the State to select a vendor pool and therefore does not include a warrant period; no contract is signed as part of the ADPQ submission.  Contracts awarded through the ADPQ vendor pool will, of course, include a contract that specifies a warranty period._


***

**9. Contract includes a transition of services period and transition-out plan**

_Occasionally, IBM contracts include a transition of services period if IBM is assuming responsibility from an existing, incumbent vendor.  In other cases, IBM transitions our services to other companies as well.  So, IBM has valuable experience with transitional services periods that are sometimes required.  In this case, we envision our Emergency and Non-Emergency Notification system as a new service and no particular transition is required because we are not replacing a system with the prototype submission.  However, if the notification system similar to the prototype were ever implemented, we would envision that some County or even State notification systems may be transition to the new system._ 


***

### KEY QUESTION

***

**1. What is the scope of the project? What are the key deliverables?**

_The scope of the project was a working software prototype to address the requirements of the Request for Interest # CDT–ADPQ–0117 Pre-Qualified Vendor Pool for Digital Services – Agile Development.  IBM submitted the Working Prototype that demonstrates our agile software development capabilities; including a publicly-available URL to the prototype at the top of a README.md file located in the root directory of your repository.  IBM chose Prototype B as part of our response submission.   Prototype B Requirements including a working prototype will be an application that will allow California residents to establish and manage their profile and receive emergency and non-emergency notifications via email, Short Message Service (SMS), and/or push notification based on the location and contact information provided in their profile and/or the geo-location of their cellphone if they have opted in for this service. In addition, the working prototype will provide the authorized administrative users with the ability to publish notifications and track, and analyze and visualize related data. The working prototype does not need to implement any authentication or authorization against an external directory or authentication mechanism per the RFI._

_Key deliverables:_

_1. Working prototype B_

_2. Brief description/narrative, no greater than 2,000 words, of the Technical Approach used to create the Working Prototype and placed this description/narrative in the README.md file located in the root directory of its GitHub repository.   The Documentation shows code flow from client UI, to JavaScript library, to REST service to database, pointing to code in the GitHub repository._

_3.  References as listed in the RFI for the Technical Approach._

_4. We also demonstrated we followed  the US Digital Services Playbook by providing actions taken and answers, including applicable evidence in the repository._

_5. Coding and design assets created for the prototype._


***

**2. What are the milestones? How frequent are they?**

_Week 1 - Understand requirements of RFP. Define and scope problem.  Conduct a design thinking session. Reach out to potential resident and admin users and set-up meetings._

_Week 2 - Spike out maps data provided by states and visualization. Develop some back wireframes for the resident user (Brenda).  Develop code for initial feature of the admin (Alan), specifically around creating a campaign. Learn from potential resident and admin users, by having conversations with California County rep and residents living in California._

_Week 3 - Finalize Alan functionality; develop Alan wireframes; assemble Twilio and Swagger and Devise integrations. User test InVision wireframes and prototypes with resident and Admin users. Develop a sign-up page for Brenda.  Do playbacks and retrospectives. Complete 50+ percent of documentation._

_Week 4- Finalize prototype and document. Complete 100 percent of documentation by mid-week._


***

**3. What are the performance metrics defined in the contract (e.g., response time, system uptime, time period to address priority issues)?**

_The Prototype, Minimum Viable product did not include performance metrics.  Performance metrics would be identified if the prototype were accepted and a decision made to continue to build out the product.  For an application such as an emergency and non-emergency notification system, the system up time should be very high availability, response times would need to be very fast (e.g., < 3 seconds or less), and priority issues would need to be addressed in short time periods.  The specific metrics would be agreed upon with the users, estimates established as to the time required to incorporate the metrics and then built into the application._


***


## Play 6: Assign one leader and hold that person accountable

### CHECKLIST

***

**1. A product owner has been identified**

_Marquis Cabrera is the team Product Owner for the ADPQ Prototype._

***

**2. All stakeholders agree that the product owner has the authority to assign tasks and make decisions about features and technical implementation details**

_The stakeholders all agreed that the product owner has the authority described in the question. The stakeholders for the prototype included IBM executives, managers for the prototype project as well as stakeholders were the users of the application including the administrator and the resident user._


***

**3. The product owner has a product management background with technical experience to assess alternatives and weigh tradeoffs**

_The product owner has the necessary product management background and extensive technical experience required for this project._

***

**4. The product owner has a work plan that includes budget estimates and identifies funding sources**

_The product owner had a work plan with the budget estimated as well as funding sources to develop the prototype.  The prototype funding sources were provided from three organizational units within IBM.  The three units worked together to share the funding for the prototype._  

***

**5. The product owner has a strong relationship with the contracting officer**

_For the prototype project we considered the product owner to be Marquis Cabrera and the contracting officer to be H.T. Vaught, the Engagement Partner; both are IBM employees.  The Product owner has a strong relationship with the partner and worked closely together in planning for the prototype prior to the RFI release and after the RFI was released and the schedule determined._ 


***



### KEY QUESTION

***

**1. Who is the product owner?**

_Marquis Cabrera is the team Product Owner for the ADPQ Prototype._


***

**2. What organizational changes have been made to ensure the product owner has sufficient authority over and support for the project?**

_To allow him to focus on the project, we put away his other commitments, co-located him with the development team, added Pier to the team to support with documentation._


***

**3. What does it take for the product owner to add or remove a feature from the service?**

_The product owner uses Trello to add or remove a feature, and then prioritizes those changes.  If the developers have any questions, they can reach out to the product owner for clarification.  It is a seamless process._

***





## Play #: Abc

### CHECKLIST

***

**1. xxxx**

yyy

***

**2. xxxx**

yyy

***

**3. xxxx**

yyy

***

**4. xxxx**

yyy

***

**5. xxxx**

yyy

***

**6. xxxx**

yyy

***

**7. xxxx**

yyy

***

### KEY QUESTION

***

**1. xxxx**

yyy

***

**2. xxxx**

yyy

***

**3. xxxx**

yyy

***

**4. xxxx**

yyy

***

**5. xxxx**

yyy

***

**6. xxxx**

yyy

***

**7. xxxx**

yyy

***
