# 🎮 Player's Guide: Dispatcher's Manual

Welcome to the CFR SCADA Simulator control room! As the chief dispatcher, your job is to keep the railway network running smoothly, prevent accidents, and manage the dynamic events that occur across the Romanian railway system.

This manual covers the basic controls and mechanics you need to know to master the simulation.

# 🗺️ 1. Camera & Navigation

The map interface is your primary tool. It provides a schematic overview of the entire network or specific regional sectors.

Panning: Click and drag (or touch and drag on mobile) anywhere on the empty map background to move the camera.

Zooming: Use the mouse scroll wheel to zoom in and out.

Regional View: Use the Region Bar at the top/bottom of the screen to focus on a specific area (e.g., Moldova, Transilvania). When a region is selected:

The camera automatically centers on that region.

Stations and tracks outside the region will be visually dimmed.

Note: Traffic is adapted to the active region; trains outside it are temporarily suspended to reduce your workload.

# 🚦 2. Managing Signals & Routing

Your primary interaction with the physical network is through the signaling system.

Signal States

You will see signal icons (MapRenderer.js) positioned along the tracks, particularly on double-track lines and approaching stations.

### 🔴 RED (Stop): Trains will halt at this signal.

### 🟢 GREEN (Clear): Trains will proceed at track speed.

Controlling Signals

Toggle Signals: Click directly on a signal icon on the map to manually toggle it between RED and GREEN. (You will hear an audio confirmation tone).

Routing Trains

The trains in the simulator use an AI (TrainAI.js) to navigate towards their destinations.

Hubs vs. Transit Stops: Trains will automatically calculate routes between major "Hubs" (e.g., București Nord, Brașov). They may pass through smaller transit stops without stopping unless required by their schedule.

Traffic Jams: If you leave too many signals red on a busy mainline, trains will queue up. You must actively manage bottlenecks, especially at major junctions (e.g., Ploiești Sud, Pașcani).

# 🚂 3. Interacting with Trains

You can track and manage individual trains currently active on the network.

Focus Camera: Clicking on a train (or selecting it from the UI panel) will focus the camera on its current position and highlight its route on the map.

Dynamic Paths: When a train is selected, a pulsing, dashed cyan line will appear, showing the exact path the AI has calculated to reach its destination (MapRenderer.js).

Destination Highlights: The final destination station for the selected train will also be highlighted.

# ⚠️ 4. Emergency Events & Failures

Being a dispatcher isn't just about watching trains go by; you have to handle crises.

Weather Events (WeatherEvents.js)

Severe weather (storms, blizzards) can impact the network, potentially reducing train speeds (affecting SpeedModel.js) or causing localized delays.

Technical Failures (Failures.js)

Trains or track infrastructure may occasionally fail.

When a failure occurs, you will be notified via the Radio System and UI alerts.

Repair Minigame: Severe failures may require your direct intervention. You will need to complete a quick interactive minigame (RepairMinigame.js) to clear the line and resume traffic.

# 📻 5. The Radio System

Keep an eye (and ear) on the Radio System (RadioSystem.js). This is where the simulation communicates important lore and gameplay information to you:

Confirmations when you take control of a specific regional sector.

Alerts from drivers regarding track conditions or signal status.

Emergency broadcasts when failures occur.

Dispatcher Tip: Don't try to manage the entire national network at once if it gets too busy. Use the Region filters to manage traffic sector by sector!