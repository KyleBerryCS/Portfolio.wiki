The project builds upon the initial framework developed by Andrew Johnson. See "system.py" for his initial code.  This project written in python, and designed to by used with Omegalib in the UIC CAVE.

This program:
* Allows small multiples of exoplantary systems to be shown on the walls of the cave
* Allows the comparison of one or more systems in 3D in the center of the CAVE.
* Allows for 3D viewing of all of the stars that have known exoplanets, allowing the relative distances between the various systems to be view.

The following link shows the program in action: [Youtube Video](https://www.youtube.com/watch?v=kmeiwvAuM-Q&feature=youtu.be).  I apologize for the sound quality.

### More information on this project:

**Primary Source of Data**
     The systemsNeo displays the contents of the Exoplanet Catalog, although it uses additional equations and heuristics to handle some of the missing data.

Solar System Display
     
The systemsNeo exoplanet simulator will begin with a center area showing a three dimensional simulation of our solar system.  The side areas will contain partially transparent walls, which are described below.   You can change which system is shown in the center area via the menu option "".
The objects are initially shown at the following ratios:

* orbitScaleFactor = 0.00001 * 149597871  #Xml is in Au
* planetScaleFactor = 0.1 * 69911         #Xml is in jupiter radii
* sunScaleFactor = 0.001 * 695500         #XmL is in sun radii
* overallScaleFactor = 0.00025

Outside of our own solar system the planet's are textured based on their mass: with roughly
* Very small planets (<0.000315) used Mercuries' texture
* Earth Mass <= (0.00315*2)) planets #About Earth-Sized "kcloud.png"
* Mass <= (0.00315*10)): #Super Earth "searth.png"
* Mass <= (0.00315*15)): #About Mini-Neptune "uranus.jpg" (Yes, the was not the best image choice.)
* Mass <= (0.00315*30)): #About Neptune "neptune.jpg"
* Mass <= (0.00315*300) #About Jupiter    "jupiter.jpg"
* Mass > (0.00315*300)): #Super-Jupiter "Bdwarf.png"
* Unknown planets are listed as question marks.
* Stars are colored based on their spectral type, with unknown stars being green.

The green area is the habitable zone.  SystemNeo uses a basic habitable zone calculation based on star spectral type.

**Wall of Systems**

The wall of systems displays 48 additional systems at a time in a more symbolic form.  Each sun in any given system (if binary or trinary) takes up an equal portion of the left-hand side of the container, with its planets arranged in front of their sun's bar.  The planet's distance from the bar and size relative to each other is reflective of whatever scale is being used in the center system.  Terrestrial planets use a picture of Mercury, while gas giants use a picture of Jupiter.   The green bar is the habitable zone.  SystemNeo uses a basic habitable zone calculation based on star spectral type.  Stars are colored based on their spectral type, with unknown stars being question marks.

The systems on the wall change whenever "Next" or "Previous" is clicked in the change center systems submenu.  Also, filtering out systems changes which ones appear on the wall.


**Filtering**

It is possible to filter based on the presence or absence of planets, terrestrial planets, and gas giants.  Filtering by number of stars and number of planets is also possible.  Although the program keeps track of several other variables, the filters based on them are still in progress.

**Universe View**

Accessed via the menu, Universe view shows the position of every system in relation to the others.  Each system is labeled, although the systems all use a yellow sun to note their position.  The XML data for distance is in parsecs, and uses a *100 modifier.  Universe view replaces Center System View (The wall is still present).

