Source: Kaggle (https://www.kaggle.com/datasets/mansiaggarwal88/nfl-injury-reports-dataset-20092025?resource=download)
Size: 90752 x 18

Features:
season: year of season data is taken from
game_type: type of round (ex: SB = super bowl)
team: abbreviation of the team name
week: week number of the season
gsis_id: unique id for the player
position: position that the player plays
full_name: full name
first_name: first name
last_name: last name
report_primary_injury*: location of the main injury 
report_secondary_injury: location of the other injury
report_status: ability to play in the next match
practice_primary_injury**: location of main injury
practice_secondary_injury: location of other injury 
practice_status: ability to play in practice
date_modified: last date and time record was modified
season_source_file: original csv file that data was collected from
season_type: whether it was during the regular season or postseason

*: report_primary_injury represents how much the injury affects the player’s ability to play in upcoming games
**: report_primary_injury represents how much the injury affects the player’s ability to participate in the practices

Potential issues: it doesn’t really say how bad each of the injuries but it is possible to infer that through the status column



