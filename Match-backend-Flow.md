following is the process for calculating player score and ranking during match

## 1. Lock Tournament at the start of Match
   1. Lock Match.  (Lock, Select Match Id). from Admin process Tab
   2. This will Lock Tournament (So no one will able to change team during that time)
   3. Copy Player Team from Teams to MatchPlayerScore with initial score (0). MatchPlayerScore (Match Id, Player Id, score=0)
   4. Copy User team also with all player Ids and SCore 0 in LeagueUserTeamPerMatch (This will contain User Score)
   5. Set Team Lock
   6. Once this done. (process of match start , match will get lock and will convert into flag Active)

## 2. Unlock Tournament after Match Start
   1. Unlock Tournament from Process Tab, once Match Start
## 3. During Match 
   1. We have 2 option to update player score in match (This will not update user score in LeagueUserTeamPerMatch)
      1. We can update player score from admin, update player score match
      2. We can upload excel, player name, match Id and score. (We can update score multiple times, player score will get replace)
## 4. After Match complete
   1. Upload match Result
   2. Process Calculate score (This will calculate score of each User, and will update it in LeagueUserTeamPerMatch and in UserTeam) (Save last score also)
   3. Process User Ranking



 

 