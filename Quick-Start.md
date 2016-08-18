5-min Quick Start of maptalks.js
-----

This QuickStart goal is to help you run a maptalks.js map application and let you warm up for the remaining documentation samples.

You can choose to run with a standalone file or with NPM.

* [Standalone](#standalone)
* [With NPM](#npm)

## Standalone

1. Create a folder 
2. Download [latest release](http://www.maptalks.org/download) into the folder and unzip it.
3. Create a **start.html** in the folder

   ```html
    <!DOCTYPE>
    <html>
    <head>
        <meta charset="UTF-8" />
        <title>Maptalks Quick Start</title>
        <link rel="stylesheet" href="css/maptalks.css">
        <script type="text/javascript" src="maptalks.js"></script>
    </head>
    <body>
    <div style="width:800px;height:600px;" id="map"></div>
    <script type="text/javascript">
      // create map in div 'map'
      var map = new maptalks.Map('map', {
        center: [0, 0],
        zoom: 10,
        baseLayer: new maptalks.TileLayer('base', {
          'urlTemplate' : 'http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
          'subdomains'  : ['a','b','c']
        }),
        attributionControl: {
          'content':'&copy; <a href="http://www.osm.org">OpenStreetMap</a> contributors'
        }
      });
    </script>
    </body>
    </html>
   ```
8. Open the **start.html** directly in the browser and THAT'S IT!

## NPM

1. Install [node.js and npm](http://www.nodejs.org)
2. Install [browserify](http://www.browserify.org)

   ```shell
   npm install browserify -g
   ```

3. Create a folder 
4. Create a **package.json** file in the folder, of course you can use NPM

   ```shell
   npm init
   ```

5. Install maptalks

   ```shell
   npm install maptalks --save
   ```

5. Create a **start.html** in the folder

   ```html
    <!DOCTYPE>
    <html>
    <head>
        <meta charset="UTF-8" />
        <title>Maptalks Quick Start</title>
        <link rel="stylesheet" href="node_modules/maptalks/dist/css/maptalks.css">
        <script type="text/javascript" src="dist/maptalks.js"></script>
    </head>
    <body>
    <div style="width:800px;height:600px;" id="map"></div>
    <script type="text/javascript" src="dist/bundle.js"></script>
    </body>
    </html>
   ```
   bundle.js and maptalks.js doesn't exist now, we will generate them with browserify later.

6. Create an **index.js** file in the folder
   ```javascript
   var maptalks = require('maptalks');
   // create map in div 'map'
   var map = new maptalks.Map('map', {
     center: [0, 0],
     zoom: 10,
     baseLayer: new maptalks.TileLayer('base', {
       'urlTemplate' : 'http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
       'subdomains'  : ['a','b','c']
     }),
     attributionControl: {
       'content' : '&copy; <a href="http://www.osm.org">OpenStreetMap</a> contributors'
     }
   });
   ```
7. Generate **bundle.js**
   
   When running in the browser, module dependencies can be ignored with '--igv buffer', '--im' and '--no-builtins' when packing maptalks to reduce the size.
   ```shell
   browserify --igv buffer --im --no-builtins -r maptalks > maptalks.js
   browserify --external maptalks index.js > bundle.js
   ```

8. Open the **start.html** directly in the browser and THAT'S IT!