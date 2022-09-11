# Week 1
1. Read Cesium JS documentation for 3-D scene building and more about the different file formats supported by Cesium JS. (Datasource example - [1]

2.  Read about the MapMint documentation (ongoing)

***

# Week 2
1. I worked with Cesium ion and Cesium JS ( local dev environment ) and tried to visualize various data formats like 3Dtiles, CityGML, CityJson, GeoJson, KML, KMZ, glTF etc. Please find Github repo here [DataFormatsTrial](https://github.com/bhupendra1324/GSoC2022-MM-DataFormatsTrial).
2. I tried with sample data provided here ([3D Data Example](https://3d.bk.tudelft.nl/opendata/opencities/))
3. One of the major setbacks I got is the data format compatibility with CesiumJS. Although all above data formats are compatible through Cesium Ion, CesiumJS is compatible only with either 3D Tiles or   glTF.
4. As prevalent data is in CityGML, I tried to make it (Cesium JS) compatible with CityGML. For this, I tried another NPM module i.e. citygml-to-3dtiles, however, I am facing projection error in this implementation. It’ll take some time to debug this issue.

***

# Week 3
1. This week I mainly worked on converting CityGML to 3D tiles using the citygml-to-3dtiles library. I somehow managed to convert a couple of files to 3D Tiles, however, some of the conversion failed due to limitations of projections defined in the library. I tried to add projection in the library root file itself, but it is an inefficient method.
2. So, I decided to use 3D tiles only as a datasource for integrating CesiumJS. There are a couple of ways users can provide files, either user upload files on Cesium ion and provide the reference number or upload the file on the server.
3. After that, I have been working on implementing the above ways with the Cheetah template (the documentation is very limited and very poor) and CesiumJS . I have completed the reference id part this week. Please find the link below.

***

# Week 4
1. Started working on integrating Cesium with MapMint.
2. Added a link on the MapMint dashboard for it. [1]
3. Made a new .tmpl file for it and added functionality of providing cesium ion resource reference number to render 3D tiles on it. I have not worked on the design part of it yet.
4. Added new volume to docker-compose.yml
***

# Week 5
1. This week I mainly worked on the design aspect of a new template added in MapMint for 3D visualization using Cesium.
2. Most work has been done as the design is synchronous with other modules.

***
# Week 6
1. I have added a field to enter a custom token and corresponding cesium ion  resource id for rendering. [1]
2. I have also added validations and error alerts if a user enters the wrong resource id or access tokens.
[1] [MapMint](https://github.com/bhupendra1324/localmapmint)

***
# Week 7
1. This week I worked on debugging the lagging issue of Cesium render on MapMint. I optimized the MapMint  side code, however, this lag is mainly because of async rendering. I installed MapMint on another machine just to check whether it is related to my first machine or not. Moreover, in the second machine also the render was lagging a bit.
2. I had also gone through the Cesium Ion documentation to explore the possibility of creating the data conversion pipeline through MapMint itself. Other benefits would be to see all assets available, addition, deletion etc. (I still have to figure out how it can be added to MapMint, I might need some help in this regard.) 
[MapMint](https://github.com/bhupendra1324/localmapmint)

***

# Week 8
1. This week I worked on node.js based service to use the Cesium ion REST API to fetch the assets added to cesium.
2. I have also added a function to upload any local asset directly to cesium ion without uploading it on Cesium ion application. I have also implemented a function to track the upload process and tiling process of resources.
[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)

***
# Week 9
1. This week I worked on express/node.js based service to expose api routes to fetch data from Cesium ion and upload any resources to it.
[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)

***
# Week 10
1. This week I have started working on the UI component to fetch and visualize data received from node service api routes, I have worked on showing all assets through node.js service, however, due to exams and submission in my university, I was unable to complete the task. I’ll try to finish the task in the coming week asap.
[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)

***
# Week 11
1. This week I started working on the UI for node js based application example.
2. Developing the UI using HTML, CSS and JavaScript; Worked on basic UI framework for visualizing 3D data and fetching assetIDs from node.js service.
3. This work was also presented in FOSS4G 2022.
[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)

***
# Week 12
1. I completed the UI, cesium API integration. The following application can do the following:
  1. Shows all the assets uploaded by the user.
  2. Upload any data type to initiate the 3D tiling process. It also shows the tiling update to the user.

[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)

***
# Week 13
1. Updated MapMint repository to the latest version.
2. Added Node.js example for Node.js-Cesium Integration in the MapMint repository.
3. Minor bugs related to upload files for local visualization are fixed.
4. All reports (except this one) are added to the wiki of the repository. I have changed the docker-yaml file which is in the ZOO-Project root directory which needs to be added for future references. I will add a separate link to this document in the Guide to setup a local environment.
5. Final draft of the final report.

[MapMint-Node](https://github.com/bhupendra1324/nodejsGSoC)