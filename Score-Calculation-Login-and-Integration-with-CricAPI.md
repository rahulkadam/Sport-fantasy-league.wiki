1. Fetch Player Ids And map it to Players
2. Fetch Match Ids and map it to Mathes
3. Fetch Squad List and create squad for match (optional)
4. Fetch Match Summary API
   a. Fetch All player stats
   b. map player Id with fantasy player Id
   c. update player score in match Player Score
   d. calculate points also
   5. score  calculate attribute
      1. Bowling
         1. wickets.  (10 per wicket)
         2. economy.  (less than 4 , 20 bonus. , 4-5 15 bonus, less than 6 10 bonus,  greater than 10 (-10))) applies when over > 2
         3. maiden over. (10 point per maiden over)
         4. Bonus on 3/4/5 wicket. (10 for 3, 15 for 4, 20 for 5+)
         5. negative on Economy Rate rate > 10 (-10 points)
         6. dot balls (1 runs per dot)
      2. batting
         1. Runs.  (1 point for 1 runs)
         2. Strike Rate. (100 nothing , 120 + 10 , 140+ 15 , 170+ ) applies when runs > 20 
         3. 4's. (1 point for each fours)
         4. 6's.  (2 point for six)
         5. Bonus on 30/50/100.  (5 point for 30 , 10 point for 50, 20 point for 100)
         6. negative on duck/0.  (-10 for 0 runs scored)
         7. negative on Strike rate < 100  (-5 points)
      3. fielding
         1. catches. (10 point for per catch, 3+ catches  10 point bonus)
         2. runout.  (10 points for per runout, 3+ runout 10 point bonus)
         3. stumping.  (10 point for per stumping, 3+ stumping 10 bonus point)


