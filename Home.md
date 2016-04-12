Welcome to the moodle-mod_scavenger wiki!

# Grading of the module
The module should produce a grade for every student running the hunt.
The proposed schema is:
## Grading for individuals
Choose from:
- [ ] Grade from time: the winner of the hunt marks the best time. The grade is calculated by interpolating the finishing time being 50 the end time of the hunt and 100 the best finishing time. The players that did not finish the hunt receive a grade under 50 calculated just by the number of riddles solved.

- [ ] Grade from riddles: each player scores proportionally by number of riddles solved, being 100 when a road is completely solved, and 0 when no riddle is solved.

- [ ] Grade from position: The score is calculated by interpolating the position in the ranking, being 100 the score for the first player and 50 for the last player. The players that did not finish the hunt receive a grade under 50 calculated just by the number of riddles solved.


For all these schemas optionally:
[ ] Penalize failures. _____ penalization.

Penalization is expressed in % of the grade. Per example, if penalization is 5, a player with 3 failures will penalize his grade by 15%, that is, will receive 85% of the grade calculated by the rest of the criteria.


## Team mode
When playing by teams the individual grades is modulated by the contribution of each player.
The individual contribution is calculated by counting the successful and failed guesses of each member and extrapolating the resulting grade proportionally.
The final grade is composed with 50% of the team's grade and 50% of that grade modulated by individual contribution.
Example:


|User     | Guesses   |     | Grade factor| grade*(0.5+gradefactor/2)|
|---------|:---------:|----:|:-----------:|:------------------------:|
|Peter    | 4         |50   |        1    | grade * 1|
|John     | 3         |26.5 |        0.53 | grade * 0.765|
|Rob      | 1         |12.5 |        0.25 | grade * 0.625|
|Total    | 8         | 100 |             |              |


