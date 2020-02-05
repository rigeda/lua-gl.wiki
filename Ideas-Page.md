This page was created for guidance of the students participating in [Google Summer of Code 2020](https://summerofcode.withgoogle.com/).

# Project Proposal Guidelines
Having some familiarity with [Lua](https://www.lua.org/) and [IUP Toolkit](https://www.tecgraf.puc-rio.br/iup/) is desirable. This project lists some ideas that we have decided would be most apt for Google Summer of Code development. If you have any of your own awesome ideas that you think would be a great fit for the project, discuss with us either on [gitter](https://gitter.im/Lua-GL) or send us an email at lua-gl-dev[AT]amved.com.

Please remember to follow the GSoC 2020 timelines and submit your final application at the [Google Summer of Code homepage](https://summerofcode.withgoogle.com/)

# Project Ideas
## Create Undo Redo functionality
* Idea Tags: New Feature
* Description: This feature aims to develop a methodology to allow the library to provide redo and undo functionality API to any action performed using the Lua-GL API. For example if a connector is drawn between 2 objects in 1 step a simple call to undo API should remove the connector. Or as a complex example suppose a connector segment was dragged to alter the shape of the connector the undo call should reset the connector shape back to what it was.
* Mentor: Deepak Rathore [dsrdeepak8 ( at gmail.com )]

## Create a Schematic Editor
* Idea Tags: New Application, Sub-Organization
* Description: This is a new application leveraging the Lua-GL API that would allow design and storage of electronic schematics. This application would provide functionality similar and in some cases better than software like: [eeschema](https://kicad-pcb.org/discover/eeschema/) or [LTSpice](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html) or [QUCS](http://qucs.sourceforge.net/screenshots.html).
* Mentor: Milind Gupta [milind.gupta ( at gmail.com )]

## Create a Block Diagram Editor
* Idea Tags: New Application, Sub-Organization
* Description: This is a new application leveraging the Lua-GL API that would allow design and storage of block diagrams, flowcharts. This application would provide functionality similar and in some case better than software like [Dia](https://wiki.gnome.org/Apps/Dia/Screenshots) or [Draw.io](https://www.draw.io/)
* Mentor: Deepak Rathore [dsrdeepak8 ( at gmail.com )]

