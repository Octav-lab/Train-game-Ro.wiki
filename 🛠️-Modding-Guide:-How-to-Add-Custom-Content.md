# 🛠️ Modding Guide: How to Add Custom Content

The CFR SCADA Simulator is built to be easily expandable. All static map data—such as stations, regions, and tracks—is loaded dynamically from JSON files located in the data/ folder. This means you can add new stations, create new routes, or even build entirely new regions without writing any JavaScript code!

This guide will walk you through the process of adding new stations and railway lines to the map.

## 1. Adding a New Station (stations.json)

To add a new station to the map, open the data/stations.json file. You will see an array named "stations". You need to add a new JSON object to this array.

Station Object Structure

Here is the format required for a station entry:

{

  "id": "XXX",

  "name": "Station Name",

  "x": 1000,

  "y": 2000,

  "hub": false,

  "region": "RegionName"

}


Property Breakdown:

id (String): A unique 3 or 4-letter identifier for the station (e.g., "CJ" for Cluj-Napoca, "BNO" for București Nord). This ID must be unique across the entire file.

name (String): The full display name of the station as it will appear on the map labels and in the UI.

x & y (Number): The coordinates on the 2D SVG canvas.

Note: These are schematic coordinates used for visual layout, not real-world GPS/GIS coordinates. You may need to experiment with these numbers to position the station correctly relative to existing ones.

hub (Boolean): true or false.

Set to true if this is a major dispatching point, junction, or final destination for long-distance trains.

Set to false if it is a minor transit stop (e.g., a small commuter halt).

region (String): The region the station belongs to (e.g., "Moldova", "Transilvania", "Muntenia"). This must match an existing region ID defined in regions.json so the region-filtering camera system works correctly.

Example: Adding "Simeria Triaj"

If we wanted to add a specific marshalling yard near Simeria, we would add this object to the array:

{"id":"SIMT","name":"Simeria Triaj","x":-250,"y":7550,"hub":false,"region":"Transilvania"}


## 2. Adding a New Railway Line (railway-lines.json)

Adding a station isn't enough; trains need tracks to reach it! Once you have your station IDs, you must connect them by editing the data/railway-lines.json file.

Line Object Structure

The file contains an "edges" array. Each object in this array represents a track segment connecting two stations.

{

  "from": "ID1",

  "to": "ID2",

  "double": true,

  "speedLimit": 120

}


Property Breakdown:

from & to (String): The unique IDs of the two stations being connected (must exactly match the id values in stations.json).

double (Boolean): true or false.

true: Creates a double-track line. The renderer will draw two parallel tracks, and two signals will be generated automatically. Trains can pass each other simultaneously.

false: Creates a single-track line. Only one train can safely occupy this segment at a time without causing a deadlock or crash.

speedLimit (Number): The maximum allowed speed on this section of track (in km/h). This affects the physics calculations in SpeedModel.js.

Example: Connecting "Simeria" to "Simeria Triaj"

To connect our newly created yard to the main Simeria station with a single track limited to 40 km/h:

{"from":"SIM","to":"SIMT","double":false,"speedLimit":40}


## 3. Best Practices & Troubleshooting

Always Backup: Before editing JSON files, make a copy of the original just in case you make a syntax error.

JSON Validation: A single missing comma or unclosed quote will break the DataLoader.js and the game will not load. Use a tool like [JSONLint](https://jsonlint.com/?utm_source=gemini) to verify your code before saving.

Routing Logic: The AI routing algorithm (Routing.js) depends on these connections. Ensure that every station you add has at least one valid edge connecting it to the rest of the network, otherwise trains will not be able to find a path to it!