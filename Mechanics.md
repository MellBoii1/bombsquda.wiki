What's a fun modpack without mechanics? None, I tell you.<br>
# Gameplay Mechanics
## Mean Charges
'Whenever you punch a opponent with enough speed or force, you'll hear a sound and have a number ontop of you. This indicates you have a multiplier, and it'll keep increasing everytime you punch with enough speed. If you do deal a normal punch, you'll deal the same damage albeit multiplied the amount of charges that you racked up. NOTE: If you hold grab while charged, your punch will not count towards the charge increase and instead just release.'<br>
![Player sparking, with '*12*' above them](https://github.com/user-attachments/assets/a41ac28c-c0a5-4f35-9d90-05554c86dad2)<br>
***
Does what it says on the tin.<br>
The formula for multiplying the charged punch is punch power * angular momentum * 110 * (number of charges * 0.5).<br> 
You gain a charge whenever your normal punch power and angular momentum tower up to 210. This can be stopped by holding the pickup button before punching someone.

## Super Form
'Randomly, Chaos Emeralds will spawn around the map and disappear after a while. If you manage to catch all of them, you can unlock your SUPER form by pressing pickup after jumping! This not only gives you some health and a shield, but it allows you to do some moves.'<br>
![Player that obtained 7 emeralds, having their list above them](https://github.com/user-attachments/assets/520614e4-d79d-46ae-aad9-90e4c29a154b)
***
Chaos Emeralds are props that randomly drop around the map (time of 1.0 seconds for checking and 35% chance of appearing when checking on Free-For-All and Teams, and time of 0.9 seconds and chance of 50% on Cooperative) that can be touched by characters, which adds to their list of emeralds that appear above them. As per told, pressing grab while mid-air makes them flash yellow, gives them boxing gloves, a shield (with no decay), gives you 250% maximum HP (and heals ditto), and lets you do parries.

![Player after turning super, flashing yellow and having a shield their color (purple)](https://github.com/user-attachments/assets/56a4f303-ee06-4d50-b893-532f854f520c)<br>
## Parrying
Upon pressing the grab button (or whatever button you set it to in the player-config) whenever you can parry, you'll attempt a parry.<br>
If it successfully hits anything that might be damaging, it'll both or either completely negate all damage, and damage the one responsible for the attack.<br>
A parry can be used just about against ANYTHING. Falling out of bounds, getting shattered by something, even a firework explosion!<br>
Beware, as parrying doesn't seem that simple. A parry's time-window is about 0.2 seconds, and after that it is in a cooldown of 0.6 seconds. 
## SMAAASH!!
Whenever you hit a opponent with your punch, you have a random chance<br>
to deal a lot more than the damage you would originally do.<br>
You deal 1.7 times the damage you would have done in the original punch, including any charges you had or momentum.
## Firework Explode
On a random chance while dying or during certain events, you'll float upwards into the air like a firework, then explode when you reach enough height.<br>
Take advantage of this and grab onto whatever or whoever's near, and blow em with you! Make sure to not hold on anyone when this happens to them!<br>
If you get stuck on a ceiling while this occurs, after a set time you explode manually.<br>
# Cosmetic mechanics

## Wiggle Dance
When you quickly tap left and right repeatedly, you start dancing, sparks come flying out, occasional phrases appear, and [homeroLoop.ogg](https://github.com/MellBoii1/bombsquda/raw/refs/heads/main/ba_data/audio/homeroLoop.ogg) starts playing.<br>
This is a reference to the hit video [Homero si canta](https://www.youtube.com/watch?v=LOeL7WHFuiA) and also BombSquad Explodinary Rebombed, which also has said feature.

https://github.com/user-attachments/assets/def73c78-a278-4702-b8df-026bdb71df94

## ULTRAKILL Style Meter
In co-op modes, a meter shows up that shows how stylish your gameplay has been.<br>
Various things can be taken into account for that determines how much style you'll gain.<br>
![The meter](https://github.com/user-attachments/assets/8a26f176-6453-46b8-a45b-6dddc4b1bb74)<br>
### STYLE POINTS
As per the usual, you can gain style (or style points) by doing various actions that seem stylish.<br>
These mostly being;<br>
\+ KILLED (kill a bot)<br>
\+ PLAYER SCORED (player scores points by killing bot or other action)<br>
\+ SHATTERED (whenever a player or bot shatters into pieces)<br>
\- PLAYER DIED (whenever a player dies)<br>
Notice that one (or some) of these have a minus sign, which means they deduct points instead of giving them.
### RANKINGS
Below the 'NO RANK' text lies a bar. Increasing your style will also increase the bar, but it also decreases over time.<br>
If you get enough length to the point the bar passes it's width, you'll go to the next rank.<br>
If the bar decreases too much to the middle, you go back to the previous rank. These include;
***
- NO RANK
- DESTRUCTIVE
- COOL ONE
- BALLISTIC
- AAAAHHHH!!
- SUPER
- SSPAZBOTTER
- SSSQUDATASTIC
- UNBEATABLE
***
After reaching the last rank, if your bar goes over the width, it'll rapidly start decreasing until going back inside itself to account for the fact it won't reset back to the start to go to the next rank.<br>
Your rank is also shown in the Discord Rich Presence.
### FRESHNESS
Whenever hitting a bot, the game checks whether it's been hit various times with the same hit-type (a punch, a player's bomb exploding, etc) and hit-sub-type (bomb types like ice bombs, land-mines, impact bombs, etc). If they match up with the last, your freshness decreases.<br>
This happens everytime it determines a bot has been hit with the same types, until the point you have 0 freshness. This multiplies how much score you'll gain from actions, meaning that a freshness above 1 (about FRESH, 1.5x) will gain you a bit more style, and ones below 1 (STALE, 0.5x) will decrease the amount of style you gain.
## Saying a catchphrase
Either randomly whenever killing a player, or by jumping after killing a player within a short time period, or whenever bots celebrate after all players die, their character will say a randomly chosen catchphrase/one-liner.<br>
![Orangecap saying one of his one-liners, 'absolute cinnamon.'](https://github.com/user-attachments/assets/96b29238-5ee3-410b-b954-f8415558c4cc)<br>
This can sometimes heal the player, notified by a text saying "The audience cheered 'PlayerName' on!"<br>
This can also be manually triggered by sending a chat message while in a game, in which the character will say whatever the player said.



