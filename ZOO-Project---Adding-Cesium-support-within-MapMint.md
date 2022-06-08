#Proposal

## Project Description
MapMint is a geographic information system (GIS) software on the Internet designed to facilitate the deployment of spatial data infrastructures (SDI). MapMint is for individuals and organizations wishing to manage and optimize SDI establishment and deployment of dynamic mapping applications. The application centralizes and simplifies a number of GIS and WebGIS functionality. The different levels of user rights divide tasks according to the public (system administrators, GIS specialists, GIS technicians, cartographers, webmasters etc). The SDI comprises users, tools (MapMint web software and MapMint4ME Android app) and the data (currently, images and location ) recorded by the users. MapMint4ME is an Android app for MapMint web-service which is built on top of the ZOO-Project. The ZOO-Project is an SDI manager which gives the users the capability of building their own map and web applications using Mapserver as the Open Geospatial Consortium (OGC) services engine. MapMint allows multiple tasks relating to the implementation of an SDI from a modular and user-friendly administration interface.
The user can use MapMint, according to his rights: 
> > * Import and store vector and raster GIS data
> > * Query database server and WMS / WFS external
> > * Publish geographic data in the form of WMS, WFS and WMTS
> > * Treat, edit and Data Sources style
> > * Compose and save maps in the form of projects (map files)
> > * Configure and generate mapping applications
> > * Configure and run a cartographic portal
> > * Visualize and share maps

MapMint includes several free software in a complete and coherent web mapping platform, whose operation is based on the use of open standards geomatics and the internet. At the heart of MapMint we have the ZOO-Project, an application to simply and efficiently deploy WPS (Web Processing Service) data processing. A set of web services is available to MapMint, from simple display of a web page in the application to complex geographical treatments. Other types of web services are implemented, including visualization and querying spatial data, WMS (Web Map Service). Access to geographic data in vector format is via the WFS (Web Feature Service) or access to image data via WCS (Web Coverage Service). All these web services are provided by MapServer. The various files necessary for the functioning of MapServer and dynamic mapping applications are managed by MapMint services which provide a friendly interface for interacting with these web services. ZOO-Project and MapServer applications based on an Apache web server to access the application via HTTP and HTTPS communication protocols. In the Windows environment, IIS can be used instead of Apache.


***


# Timeline
## Before 20th May:
> > * Go through the documentation of MapMint and understand the various features of the developed web interface.
> > * Go through the cesium documentation and how it can be integrated with MapMint efficiently
> > * Work around the tasks of the project and do some research about the features that need to be developed. 
## Community Bonding period:
> > * Get in touch with the mentors and team members.
> > * Understand the working of the project team.
> > * Get the required knowledge and detailed information about the project.
> > * Understand the expectations and try to plan the milestones accordingly.
## Coding Phase 1 - 
> ### Week 1 - 
> > * Setup MapMint locally.
> > * Read about different file formats supported by cesium.
> > * Work around with different file formats with cesium.
> ### Week 2 -
> > * Design web interface for capturing datasets.
> > * Read Cesium 3D model API documentation.
> > * Learning about various ZOO-Services.
> ### Week 3 - 
> > * Read about ZOO-Project documentation.
> > * Set up a ZOO-Project on a local machine.
> > * Integration with backend API (if available), else work on the service part.
> ### Week 4 - 
> > * Backend API continuation.
> > * Visualize 3D scene dataset processed using OpenDroneMap using cesium.
> ### Week 5 - 
> > * Prepare documentation of the above mentioned work.
> > * Refactor and clean code
> > * Fix any persistent bug.
> ### Evaluation Phase 1 - 
> > * Pull request for mentors and community evaluation
> > * Discuss the progress with the mentors and feedback
> > * Propose further work.
## Coding Phase 2 - 
> ### Week 1 - 
> > * Work on the feedback given in evaluation 1
> > * Generalize cesium code for loading different files for 3D visualization.
> ### Week 2-3 -
> > * Integrate sample ZOO-Service within MapMint.
> > * Integrate ZOO-Service with cesium based web interface
> ### Week 4 - 
> > * Integrate database
> > * Refactor and clean code 
> ### Week 5 -
> > * Prepare documentation
> > * Fix any persistent bug for evaluation
### > Evaluation 2 - 
> > * Pull request for mentors and community evaluation
> > * Discuss the progress and receive feedback
> > * Propose further work.
## Coding Phase 3 - 
> ### Week 1 - 
> > * Work on the feedback given in evaluation 2.
> > * Setup cesium inside a working repository.
> ### Week 2 -
> > * Testing modules of different file formats.
> > * Add any more features to the UI if required.
> ### Week 3 - 
> > * Look forward to further suggestions from the mentors.
> > * Finish implementing all the remaining tasks and any backlog tasks.
> ### Week 4-5 -
> > * Prepare complete documentation for added features on the wiki page.
> > * Prepare final phase submission along with detailed final phase report.
> > * Refactor and clean code for final submission.
> > * Check for bugs and fix if found any.
> > * Final Evaluation - 
> > * Pull request for final work evaluation by mentors.
> > * Final evaluation of all features/tasks and documentation.


***

# Slides
> ## To be added

***
# Final Report
> ## To be added

***
# Weekly Report
> ## To be added


***

# Community Bonding Period Checklist
- [x] Request writing access to the OSGeo wiki, for editing all info related to my project.
- [ ] Set up the development environment.
- [ ] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- [x] Set up a wiki page to keep track of weekly progress.
- [x] Add a wiki link to OSGeo's accepted student's wiki page.
- [x] Study GSoC students guide and the OSGeo recommendations for students.
- [ ] Introduce myself and my project on OSGeo's SOC mailing list and the ZOO-Project's Slack.
- [ ] Study the code-base for the QGIS processing framework.
- [x] Create a public repository [GSOC-Mapmint](https://github.com/bhupendra1324/mapmint) where all my works are reflected in the GSoC period.





