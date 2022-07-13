We use an open-source tool called [WireViz](https://github.com/formatc1702/WireViz) to design and document wire harnesses.  This page gives a brief tutorial on how we use WireViz at RespiraWorks.  For full documentation on the WireViz tool, go it its github page.

## How to install WireViz:
* Install [Python](https://www.python.org/downloads/) 3.7 or greater
* Install [GraphViz](https://graphviz.org/download/)
* Ensure Python is in your system PATH variable.
* Run the command `pip3 install wireviz`

## Step 1: Gather information
* Part numbers, datasheets, and pinouts for each connector or termination in the harness.
* Wire type, gauge, and part numbers for the harness.
* Intended connectivity for the harness.

## Step 2: Create a blank [harness name].yml text file or start by copying an existing one
* Names should be descriptive of the harness function, unique, and contain no spaces.
* Place this file within the Ventilator/manufacturing/wiring folder

## Step 3: Define the endpoints (i.e. connectors and terminals) and assign part numbers

## Step 4: Define the wires and assign part numbers

## Step 5: Define the connectivity

## Step 6: Run WireViz

## Step 7: Move the outputs to the docs folder
* Ventilator/docs/wiring
