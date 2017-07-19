1. Provide a 300 to 500 word description of your project

	I am going to use the NFL Fantasy Football API to create a web application for users to select players and teams to follow. Fantasy Football season begins at the end of the summer and many fantasy football players are starting to do their research on what players to pick during drafts. This web application could be used to research previous statistics, find opinions and rumors, as well as create potential teams to be used during drafts. A user could be an analyst, a fantasy football player, or an NFL player. The user could keep track of teams and/or players that he or she is interested in following for the season and research historical performances of these players. These users will be able to create their own personal accounts by registering on the web application and then login and see their previously created teams. Users will be able to use the CRUD actions on their own rosters of players. They can add one player per position, update what player is in that position, delete any player from that position, or just view and research their team. They will be able to search for specific players, positions, or for NFL teams. Users will be able to connect with other users on the web application to see their own custom rosters that each other created. Users are also able to add comments and rankings about players and their performance. An individual will be able to go to a players’ information and give rankings as well as personal opinions about their potential success for the season. Other users can then comment on a someone else’s post about a player. Players will be shown by team as well as by position to see the top performers per team and position. By the end a user will have created a roster of all the potential players he or she wants to follow and draft for the season.

2. Include a problem statement
Fantasy football players and analysts want a place where they can research NFL players, read reviews and rankings, and keep track of potential players to draft and follow during the season while connecting to other fantasy football players and analysts in their network.

3. Include a high level description of your proposed solution
This web application will provide a way for fantasy football players and analysts to research and keep track of players and rosters before and during the NFL football season while also being able to connect with others in their network.

4. Describe at least 3 potential domain objects
1.Rosters
2.Positions
3.Rankings and Comments

5. Describe at least 3 potential human users for your domain
1.Fantasy Football Player
2.Fantasy Football Analyst
3.NFL Player

6. For each human user, list at least 3 goals the user could accomplish using your Website
1.Fantasy Football Player
a.Find players that they are interested in drafting and/or adding to their official team
b.Rank and comment on players
c.Connect with others in the fantasy football players network

2.Fantasy Football Analyst
a.Publish roster of the players they think others should watch
b.Rank players so others can see professional analysts’ opinions and reviews of different players
c.Research players to determine which have the most promising season

3.NFL Player
a.See what other analysts and fantasy football players say about them
b.Research players that they will be playing in future 
c.Create their own roster of players to watch during the season

7. For each human user, list at least 2 relations with other users
1.Fantasy Football Player
a.Connect with other fantasy football players 
b.Follow fantasy football analysts to see their opinions

2.Fantasy Football Analyst
a.Follow other fantasy football analysts
b.Connect with other fantasy football analysts 

3.NFL Player
a.Follow fantasy football analysts
b.Connect with other NFL players on their team

8. For each human user, list at least 2 relations with domain objects
1.Fantasy Football Player
a.Creates a fantasy football roster
b.Comments on a player’s profile

2.Fantasy Football Analyst
a.Creates a fantasy football roster
b.Ranks each player

3.NFL Player
a.Comment on player’s profile
b.Create a fantasy football roster of team

9. For each domain object, list at least 2 relations with other domain objects
1.Rosters
a.A roster contains many players
b.A profile contains one roster

2.Positions
a.A position contains many players
b.A roster has one of each positions

3.Rankings and Comments
a.A player has one ranking
b.A player can contain zero, one, or many comments
