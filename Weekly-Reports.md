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
1. his week I mainly worked on the design aspect of a new template added in MapMint for 3D visualization using Cesium.
2. Most work has been done as the design is synchronous with other modules.