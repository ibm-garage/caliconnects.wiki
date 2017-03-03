a.    Assigned one (1) leader and gave that person authority and responsibility and held that person accountable for the quality of the prototype submitted; 
        Marquis Cabrera has been assigned to this role.

    b.    Assembled a multidisciplinary and collaborative team that includes, at a minimum, five (5) of the labor categories as identified in Attachment B: ADPQ Vendor Pool Labor Category Descriptions; 

1. Product Manager:  Marquis Cabrera            
2. Technical Architect:  Kirk Garner            
3. Interaction Designer/User Researcher/Usability Tester:  Adam Williams, Rebekah Olsen
4. Writer/Content Designer/Content Strategist:  Mary-Sara Jones
5. Visual Designer:  Lisa Nemecek
6. Front End Web Developer:  Savannah Worth, Andy Nguyen, Alex Emrie
7. Backend Web Developer: Savannah Worth, Andy Nguyen, Alex Emrie
8. DevOps Engineer : Savannah Worth, Andy Nguyen, Alex Emrie
9. Security Engineer: Savannah Worth, Andy Nguyen, Alex Emrie
10. Delivery Manager:  Hobson Vaught
11. Agile Coach:  Andrew Cahoon
12. Business Analyst:  Erin Dyer
13. Digital Performance Analyst:  Erin Dyer
14. Writer:  Pier Dinan

    c.    Understood what people needed, by including people in the prototype development and design process; 
        We conducted a design thinking workshop to understand our users’ needs, explore potential solutions, and define an MVP to build.  Throughout the process, we included someone from the same company (not part of the project team) and who is from a different business unit, and lives in California.  In addition, some of our project team members live in California.  This allowed us to keep a user at the center of any potential solution. 

Additionally, we used clickable prototypes to further test and validate design direction with the admin and resident users. This was done through task analysis with 3 users for the Brenda sign-up flow, and we validated usefulness with an industry expert and a California State Official Admin for the Alan side of the application.

    d.    Used at least a minimum of three (3) “user-centric design” techniques and/or tools; 
We are using the following "user-centric design" techniques and/or tools:
1. Ideation of Alert types
2. Personas + Empathy Maps
3. Pain Point Identification
4. To-Be Storyboards
5. Vision Statements
6. Assumptions + Risks
7. Hypothesis
8. MVP (Minimum viable product) Definition

Understand (1-3), Explore (4), and Define (5-8)

    e.    Used GitHub to document code commits; 
        Github repo is set up to document code commits. 

    f.    Used Swagger to document the RESTful API, and provided a link to the Swagger API; 
        We are using this library (https://github.com/fotinakis/swagger-blocks) for the swagger documentation, which will generate the documentation for us.  Also we are using this library (https://github.com/d4be4st/swagger-ui_rails) to give us a URL to present that documentation.

    g.    Complied with Section 508 of the Americans with Disabilities Act and WCAG 2.0; 
        To comply with this requirement, we are using the guidelines from this checklist: http://webaim.org/standards/508/checklist , as well as the IBM FED community’s a11y field guide. 

    h.    Created or used a design style guide and/or a pattern library; 
        We created a design style guide (https://ibm.box.com/s/fq8hwgcl2ikratctd5wo70b2z44rxzkt), and use Web Design Standards ( https://github.com/18F/web-design-standards ) and https://github.com/thoughtbot/bourbon and have already integrated these libraries into the code base. 

    i.    Performed usability tests with people; 
We performed usability tests with someone from within the company (an IBMer) who is from a different business unit and who lives in California, a California County rep (as Admin user) and three street users (as resident users).

    j.    Used an iterative approach, where feedback informed subsequent work or versions of the prototype; 
        We created user stories based on our findings from the users goals, needs and pain points.  We are able to collect feedback at all stages and respond to that feedback instantly, because we worked in week long iterations, practice story acceptance, have regular retros, and operate off a prioritized backlog rather than assigning tasks or operating off rigid requirements documents.  

    k.    Created a prototype that works on multiple devices, and presents a responsive design; 
        Our prototype is designed to be responsive, and include both desktop and mobile web versions.  We utilized Bourbon Neat tool to provide a responsive grid framework to help with the implementation. 

    l.    Used at least five (5) modern and open-source technologies, regardless of architectural layer (frontend, backend, etc.); 
        The following are the open-source technologies we use to build the prototype:   ruby, rails, postgres, rspec, devise, capybara, docker, bourbon and neat, us web standards, jquery, bundler, dotenv, swagger ui, and cloud foundry.

Many of these technologies were conceived of more than five years ago but all have had major releases within the last five years.  

    m.    Deployed the prototype on an Infrastructure as a Service (IaaS) or Platform as Service (PaaS) provider, and indicated which provider they used; 
We deployed the prototype on IBM Bluemix (Platform as a Service) built on Cloud Foundry open source technology.

    n.    Developed automated unit tests for their code; 
        This will be provided by the rspec/capybara libraries. The test framework is already setup and integrated with the ci pipeline, with an example spec located in the spec directory.

    o.    Developed automated security tests for their code
        Capybara has been set up to provide security testing related to user authorization/authentication, and the Application Security on Cloud Bluemix service has also been set up to run scans for major security vulnerabilities.

    p.    Setup or used a continuous integration system to automate the running of tests and continuously deployed their code to their IaaS or PaaS provider; 
        We have the Bluemix pipeline service set up, with the typical 3 stages (build/test/deploy) set up for both the staging and master environments (Note that the Bluemix pipeline is built on top of Jenkins, which is an open source technology)

    q.    Setup or used configuration management; 
        We are using three services to manage our application environment: the dotenv ruby gem, cloud foundry’s vcap services, and ruby’s gemfile.

    r.    Setup or used continuous monitoring; 
        We use the new relic, Bluemix service, ELK stack logging, and the Bluemix autoscale service, which are all set up already. 

    s.    Deployed their software in a Docker container (i.e., utilized operating-system-level virtualization); 
        Docker container is setup for development environment, whereas production environment is in Cloud Foundry container. 

    t.    Provided sufficient documentation to install and run their prototype on another machine
        Refer to the setup instructions in Readme.

    u.    Prototype and underlying platforms used to create and run the prototype are openly licensed and free of charge. 
        Most everything we are using aside from Bluemix itself, is free and open source. 