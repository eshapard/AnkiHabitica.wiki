Welcome to the AnkiHRPG wiki!

# Stable version: ankiHRPG version 2.0

This new version places a progress bar on the bottom of the review screen. 

![](http://virtueacademy.us/images/AnkiHabitica_progbar.png)

* Progress Bar: Progresses as you answer cards, complete decks, etc.
* Health %: Your Habitica avatar's health as a percentage.
* XP %: Your Habitica avatar's experience points as a percentage of points needed to level up.
* Mana %: Your Habitica avatar's mana points as a percentage.

As you review, you earn points by answering questions, (optionally) hitting timeboxes, and (optionally) clearing decks.

As you earn points, your progress bar advances and once it reaches the end, the add-on scores your Anki Points habit on Habitica.com (will be created automatically). You should edit that habit and set it to + only.

After scoring your habit, a pop-up message box will tell you how many XP, HP, Mana, and Gold points you earned (if any) and it will announce if you've leveled up.

![](http://virtueacademy.us/images/AnkiHabitica_msgbox.png)

## Installation
Install [ankiHRPG_v1.2.py](../) to $HOME/Anki/addons/ directory Start Ank and run Tools >> Setup HabitRPG enter userID and apiKey from HabitRPG

Habitica userID and apiKey: These are **NOT** your username and password! See the API section of the settings menu in habitica: [https://habitrpg.com/#/options/settings/api](https://habitrpg.com/#/options/settings/api)

## Configuration
Several options can be configured by editing the addon.
* hrpg_sched = the payout schedule. Set to the number of points needed to score the Habitica habit.
* hrpg_threshold = after your points reach this level, you earn points twice as quickly. Video game research shows that increasing the speed of the progress bar around 80% increases player retention and engagement.
* hrpg_step = how many points are represented by each tick of the progress bar. Increase this if you have a high payout schedule. Aim for a progress bar of 10-15 ticks.
* hrpg_tries_eq = scoring this many cards as incorrect (the again button) is the equivalent of a correct answer (gives you one point on the progress bar).
* hrpg_barcolor = the highlight color of the progress bar
* hrpg_barbgcolor = the background color of the progress bar
* hrpg_timeboxpoints = how many points you earn for hitting a timebox
* hrpg_deckpoints = how many points you earn for finishing a deck (0 by default)

### Notes
Finishing a deck is error-prone. As is, the addon gives you points every time you see the 'no more cards' screen whether that's after finishing a deck, or opening one that has no cards due. For that reason, hrpg_deckpoints is set to 0 (disabled) by default. Getting to that screen is actually pretty rewarding all by itself.

Apparently, video game players start to get impatient when the progress bar is around 80% or so. If you speed up how quickly they retain points after 80%, you'll get a higher retention rate of players. See Tom Chatfield's TED talk for more: [https://www.ted.com/talks/tom_chatfield_7_ways_games_reward_the_brain?language=en](https://www.ted.com/talks/tom_chatfield_7_ways_games_reward_the_brain?language=en)

Once your points cross the hrpg_threshold, you'll get an extra point every time your score increases. This will effectively double the speed of your progress bar at that point.

#### New in version 1.2
Better error handling for when the configuration file is not set up correctly. Add-on now gives informative error messages.