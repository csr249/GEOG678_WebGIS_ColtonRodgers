# Lab 6 - Advanced JavaScript Mapping

**Course:** GEOG 678 - Web GIS  
**University:** Texas A&M University

## Overview

The purpose of this lab is to expand upon introductory JavaScript web mapping concepts by developing more advanced interactive mapping applications.

## Objectives

- Expand knowledge of JavaScript web mapping.
- Complete two advanced web mapping tutorials.
- Develop a custom interactive web map.
- Incorporate geographic data into web mapping applications.
- Test and display web maps in a browser.
- Document and organize project files using GitHub.

## Advanced JavaScript Mapping Tutorials

Two tutorials introduce additional techniques for developing interactive web maps.

### Tutorial 1 - Using GeoJSON with Leaflet

Created a Leaflet map centered on Denver, Colorado, displaying GeoJSON point, line, and polygon features. The map includes a point at Coors Field, a demonstration line, and a demonstration polygon. Each feature has a popup. The code also demonstrates feature styling and filtering.

**HTML File:** [Tutorial1GeoJSON.html](Tutorial1GeoJSON.html)

**Screenshot:**

![Tutorial 1 - GeoJSON point, line, and polygon map](Tutorial_1.png)

### Tutorial 2 - Interactive Choropleth Map

Created a choropleth map displaying U.S. population density using external GeoJSON data. States are colored by density and highlighted when hovered over. An information control displays the selected state's name and density, clicking a state zooms to its boundaries, and a legend explains the colors.

**HTML File:** [Tutorial2Choropleth.html](Tutorial2Choropleth.html)

**Data File:** [us-states.js](us-states.js)

**Screenshot:**

![Tutorial 2 - Choropleth map](Tutorial_2.png)

## Custom JavaScript Web Map

The final exercise involves developing a custom web map using the techniques introduced in the tutorials. The map is centered on the Texas A&M University campus and displays external building GeoJSON data in maroon. Hovering over a building highlights it and displays its name and abbreviation in an information control. Moving the mouse away resets the building's style, and clicking a building zooms to it.

**HTML File:** [Custom_Map.html](Custom_Map.html)

**Data File:** [tamubuildings.js](tamubuildings.js)

### Custom Web Map Screenshot

The screenshot below documents the completed custom JavaScript web map displayed in a browser.

![Custom TAMU Map - Campus buildings and building information](Custom_Map.png)

## Deliverables

- Two tutorial HTML files
- One custom web map HTML file
- Supporting JavaScript data files
- Two tutorial screenshots
- One custom web map screenshot
- GitHub README documentation
- Link to the Lab_06 GitHub folder for submission through Canvas
