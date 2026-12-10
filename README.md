# Dear Data Project

## Project Description
I am a big fan of puzzles and own a small collection of Rubik's Cubes. However, due to my extracurricular activities and studies, I haven't had much time to get back into speedsolving. I've therefore decided to challenge myself by solving the largest puzzle in my collection, the Megaminx, almost 100 times, with a minimum of 10 solves per day, to see how much I can improve my solving times.

## How the Code Works

There are a total of four files within this sketch [DearData, Notation, Session, Solve]. The sketch reads each row of Dear Data.csv and makes one Session object for it. Each Session then makes its own 10 Solve objects, one for every solve in that row. Every frame, the sketch tells each Session to draw itself, and each Session tells its Solves to draw themselves. A Notation object draws the key at the bottom.
The data is in the data folder as Dear Data.csv.

## How to Read the Sketch

Each big pentagon is one session, like one face of a megaminx. Each small pentagon around it is one solve from Dear Data.csv. Move the mouse over any small pentagon to see its session, solve number, time, difficulty and time of day, and each time the sketch is opened, the background is one of the 12 colours of a real megaminx.

Solve time:-	
- Size of the small pentagon
  - Bigger = slower solve, smaller = faster solve

Difficulty:-
- Colour of the small pentagon
  - Green = Easy, Amber = Medium, Red = Hard

Faster or slower than the session average:-
- Filled or outline
  - Filled = faster than average, Outline = slower than average

Time of day
- Colour of the big face
  - Dark navy = Night, Pale blue = Day

Session average:-
- Number in the middle of the face
  - The average solve time for that session
