# Treasurehunt
## Outdoor treasure-chases with geolocation.
This module for Moodle allows to organize outdoor-serious-games with your students.
TreasureHunt implements a browser-based play application (no need to install any native app) and a geographical editor for encoding the stages of the game.
The game can be configured with a range of options that makes the module to be very flexible and useful in many situations: individual/team, moving/desktop-marking, scoring from time, position, completion, etc.
A descriptive page and brief tutorial are available at https://juacas.github.io/moodle-mod_treasurehunt 
Please let me know if further instructions are needed. I also encourage you to participate in the forum about the module  at https://moodle.org/mod/forum/discuss.php?d=354875 and the bug tracker if you find issues (All these links are in the page of the module at https://moodle.org/plugins/mod_treasurehunt )

Installation
=============

1. unzip, and copy into Moodle's /mod folder
2. visit administration page to install module
3. configure default settings for your site
4. use in any course as wished


Operation
==========

1. create an instance of the activity
2. create one or more roads to be followed by your "hunters"
3. create a set of stages in each road.
4. draw the location of the stages with th buil-in GIS editor
5. write smart and educational clues that point to the next stage. Optinally, write a multiple-chice question to double-check the discovery of the stage
6. select the modality of the treasure hunt: individual or grouped (you will need to create the groups and groupings of students).
7. adjust the grading method and penalizations.
8. let your students play the game.

# Grading of the module
The module should produce a grade for every student (or team) running the hunt.
The proposed schema is the following:

Choose from:
* Grade from time: the winner of the hunt marks the best time. The grade is calculated by interpolating the finishing time being 50 the end time of the hunt and 100 the best finishing time. The players that did not finish the hunt receive a grade under 50 calculated just by the number of riddles solved.
* Grade from riddles: each player (or team) scores proportionally by number of riddles solved, being 100 when a road is completely solved, and 0 when no riddle is solved.
* Grade from position: The score is calculated by interpolating the position in the ranking, being 100 the score for the first player and 50 for the last player. The players that did not finish the hunt receive a grade under 50 calculated just by the number of riddles solved.

For all these schemas optionally:
* Penalize failures. 
* Penalize wrong answers.

Penalization is expressed in % of the grade. Per example, if penalization is 5, a player with 3 failures will penalize his grade by 15%, that is, will receive 85% of the grade calculated by the rest of the criteria.
