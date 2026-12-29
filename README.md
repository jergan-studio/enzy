# Enzy — 2D Engineering Sandbox

Enzy is a browser-based 2D electronics and engineering sandbox. Build circuits by placing components, connecting their pins with wires, and running a live logic simulation.

## Features
- Place switches, lights, batteries, AND / OR / NOT / XOR gates, timers, counters, and screens.
- Connect output pins to input pins with the wire tool.
- Select and move components around the workspace.
- Toggle switches and inspect component labels and timer duration.
- Run or pause the simulation (Space).
- Save and load circuits in the current browser using local storage.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required.

## Controls
- Choose a component, then click the workspace to place it.
- Choose **Wire tool**, click an output pin, then an input pin.
- Choose **Select / move** to drag components.
- Click a switch while simulation is stopped to toggle it.
- Press **Run simulation** or Space to run / pause.
- Press Delete to remove the selected component.
- Escape cancels a pending wire.
