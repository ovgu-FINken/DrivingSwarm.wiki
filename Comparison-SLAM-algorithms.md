# Based on running locally on turtlebots

## Cartographer

## Hector

## Karto

## Gmapping


# Theory
Bei der Auswertung der SLAM-Algorithmen wurde sich aufgrund unvollständiger Funktionalität auf veröffentlichte Testwerten, allen voran dem Paper "An  Evaluation  of  2D  SLAM  Techniques  Available in  Robot  Operating  System" von Santos, Portugal und Rocha (https://core.ac.uk/download/pdf/29175747.pdf) orientiert.

In diesem werden 5 gebräuchliche Slam-Algorithmen miteinander nach verschiedenen Kriterien verglichen.
Dabei handelt es sich um die Folgenden:
1. GMapping
2. HectorSLAM
3. KartoSLAM
4. CoreSLAM
5. LagoSLAM


Die Ergebnisse lassen sich wie folgt zusammen fassen:
SLAM-Gmapping und Karto-SLAM sind die im Allgemeinen genauesten Algorithmen, sind allerdings abhängig von der Odometrie des Roboters.

Abläufer von fastSLAM sollten nicht verwendet werden, da diese sehr ungenau sind.