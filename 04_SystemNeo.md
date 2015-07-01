The project builds upon the initial framework developed by Andrew Johnson. See "system.py" for his initial code.  This project written in python, and designed to by used with Omegalib in the UIC CAVE.

This program:
* Allows small multiples of exoplantary systems to be shown on the walls of the cave
* Allows the comparison of one or more systems in 3D in the center of the CAVE.
* Allows for 3D viewing of all of the stars that have known exoplanets, allowing the relative distances between the various systems to be view.

The following link shows the program in action: [Youtube Video](https://www.youtube.com/watch?v=kmeiwvAuM-Q&feature=youtu.be).  I apologize for the sound quality.

More information on the program:

Primary Source of Data
     The systemsNeo displays the contents of the Exoplanet Catalog, although it uses additional equations and heuristics to handle some of the missing data.

Solar System Display
![Alt Text!](https://0de1f7d7-a-62cb3a1a-s-sites.googlegroups.com/site/kberrycs526project2/home/features/Neo1.PNG?attachauth=ANoY7cr0FCeCZD0U2pZPbxmZl0l5e8WluFl-jaUL9Vh0ncBgwq0IcRBpBA4YgQPhx3XGhAIfcTrxmFrMQzuz-Xe-528PFeANyiKJ1MDe14s4xt-5k2JqIq6Q8qAvtz4QMlhDb7WMSpJY8NF4AMGGhJMtF1fdGM8oA5SGMN88eI4AM1ToZb18-SA3NC3tEQys7TWSuXvMc86cvIiAMCcxF-pfY11MRwxDggaA7RIL3HMJWa-OVbLjV0Y%3D&attredirects=0)
     
The systemsNeo exoplanet simulator will begin with a center area showing a three dimensional simulation of our solar system.  The side areas will contain partially transparent walls, which are described below.   You can change which system is shown in the center area via the menu option "".
The objects are initially shown at the following ratios:

orbitScaleFactor = 0.00001 * 149597871  #Xml is in Au
planetScaleFactor = 0.1 * 69911                 #Xml is in jupiter radii
sunScaleFactor = 0.001 * 695500              #XmL is in sun radii
overallScaleFactor = 0.00025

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

Wall of Systems
![Alt Text!](https://0de1f7d7-a-62cb3a1a-s-sites.googlegroups.com/site/kberrycs526project2/home/features/Neo2.PNG?attachauth=ANoY7crRVu2AJGJCUuZFLXkZ7JHte01FrNcwnwrg4bwBcZBq0TQlEXhpCbHi98--w7o8zbKEYiwLzK60W37INGER8p5UeXjX91DbE2pxX052uaQoJDGTmntDFxtn8FMrt66h8-At_C74AgMpusLEFUbetbpMb2HnGE6P_eiQ9yo4h1q-bDop9FPdvQW3WPe3gBlb-j-tqm9q8qbvQolQpmrnJffqnudac7nVEJ6JCb0q7pGDmJ6gBzk%3D&attredirects=0)


     The wall of systems displays 48 additional systems at a time in a more symbolic form.  Each sun in any given system (if binary or trinary) takes up an equal portion of the left-hand side of the container, with its planets arranged in front of their sun's bar.  The planet's distance from the bar and size relative to each other is reflective of whatever scale is being used in the center system.  Terrestrial planets use a picture of Mercury, while gas giants use a picture of Jupiter.   The green bar is the habitable zone.  SystemNeo uses a basic habitable zone calculation based on star spectral type.  Stars are colored based on their spectral type, with unknown stars being question marks.

The systems on the wall change whenever "Next" or "Previous" is clicked in the change center systems submenu.  Also, filtering out systems changes which ones appear on the wall.

Filtering
     It is possible to filter based on the presence or absence of planets, terrestrial planets, and gas giants.  Filtering by number of stars and number of planets is also possible.  Although the program keeps track of several other variables, the filters based on them are still in progress.

Universe View
![Alt Text!](https://0de1f7d7-a-62cb3a1a-s-sites.googlegroups.com/site/kberrycs526project2/home/features/Neo3.PNG?attachauth=ANoY7crpd2t13lz2TXNgz5ENWJK5dL86CWnKxWOiHzxPaFFP3gbk4BJ0w_qFsriWX0slYNvF3fWsHuMTWS45esFrRAyq18sKJ9Uhj3CigVeXbyY0ibAllzN_W8cxnpflftq2yVWMSJWkJV1xAQxjzxZUf2d2BR_IZgC6i1lyx_1mCHPkZSiTGe8AKgGSHVHJDS4MGG6SDNLgoOq0tkwK9dzroExMLsl-1yR4d3tqk6wZdeXY4wKtqtM%3D&attredirects=0)

     Accessed via the menu, Universe view shows the position of every system in relation to the others.  Each system is labeled, although the systems all use a yellow sun to note their position.  The XML data for distance is in parsecs, and uses a *100 modifier.  Universe view replaces Center System View (The wall is still present).

