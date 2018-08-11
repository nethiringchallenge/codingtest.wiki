Consider the scenario when a company opens a new office. 

You have information number of employees, number of projects, number of teams in every project, the number of cubicles (cubicle is a block of 4 tables) on every floor. 

It is known that for best performance:
- Teams from one project should be placed together. (Close to each other and on the same floor if possible). 
- Employees from one team should be sitting together
- Employees from the different project should not sit in one cubicle

Taking into account that team size is 7 engineers application should produce seating which maximizes
performance. As a result of seating solution number of free places should be minimal.

All floors are equal.
As a result, your application should display project distribution by floors using convenient formatting.
The application should be the command line. 

Output sample:
We have the projects with 2,3, 6,8, 5 teams

Every floor has 16 cubicles.

Run: planApp -p2,3,6,8,5 -c16

Output:

Floor 1 - project #4 (8 teams)

Floor 2 - project #3 (6 teams); project #1 (2 teams)

Floor 3 - project #5 (5 teams); project #3 (3 teams)

