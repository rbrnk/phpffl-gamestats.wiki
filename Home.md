## What is this?
phpFFL is a open source fantasy football project that has not been updated for a few years.  For the small community still using it, the statistics must be scraped from CBS Sports live game pages which is obviously less than ideal.  

phpffl-gamestats is an ad hoc script I've been using the past couples years in order to get the necessary statistics from nfl.com via the awesome python nflgame package.


## How to get phpffl stats.

1. Install prerequisite python packages: nflgame, argparse, MySQLdb

2. Put your phpFFL database credentials in config.py (this is used by update_player_ids.py)

3. Run gamestats.py
`python gamestats.py`

4. Text files will be created in the directory `gamestats`.

5. There is a simple gameStats.php file included which displays any phpFFL requested stat file.  Just update `Stats_Base_URL` in your phpFFL's `config_global` to be the aforementioned gameStats.php location.


### Other Info

* To get help:

 `python gamestats.py -h`

* By default the script gets stats for the current week.  But you can also specify a past year, week, and phase to get stats for:

 To get stats for week 1 of the 2015 season:

 `python gamestats.py -w 1 -y 2015`

 To get pre-season week 1 stats of the 2015 season:

 `python gamestats.py -w 1 -y 2015 -p PRE` 

* You'll need to periodically update the player lookup data:
`python update_player_ids.py`

* A `gamestats_error.log` file will log any players not found when `gamestats.py` runs.

* Sometimes the `update_player_ids.py` script is unable to determine who a player is due to players first names being nicknames, etc.  You may have to manually find and add player ids to the `playerids.txt` file, feel free to do so.