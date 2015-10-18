## What is this?
phpFFL is a open source fantasy football project that has not been updated for a few years.  For the small community still using it, the statistics must be scraped from CBS Sports live game pages which is obviously less than ideal.  

Phpffl-gamestats is an ad hoc script I've been using the past couples years in order to get the necessary statistics from nfl.com via the awesome python nflgame package.


## How to get phpffl stats.

1. Install prerequisite python packages: nflgame, argparse, MySQLdb

2. Put your phpFFL database credentials in config.py (this is used by update_player_ids.py)

3. Run gamestats.py
`python gamestats.py`


### Other Info

To update the player lookup data:
`python update_player_ids.py`

A `gamestats_error.log` file will contain any players not found.

Sometimes the `update_player_ids.py` script is unable to determine who a player is due to players first names being nicknames, etc.  You may have to manually find and add player ids to the `playerids.txt` file, feel free to do so.