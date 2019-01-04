Welcome to the warriorbot wiki!

# WarriorBot

***
A bot created specifically for use within the WarriorMale Discord server.

1. [Purpose](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#purpose)
2. [Commands](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#commands)
3. [Roadmap](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#roadmap)
4. [Change Log](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#change-log)


***

## Purpose
[Return to top](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#warriorbot)

***

The purpose of WarriorBot is to aid in the enjoyment and partial administration of the WarriorMale Discord server. This is accomplished through certain commands that execute code blocks (javascript) and return values or perform tasks that ultimately upholds the WarriorMale Ethos.

***

## Commands
[Return to top](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#warriorbot)
***

Below is a current list of commands and their functions. The prefix for WarriorBot is "wb!".

### wb!help
- Returns the list of commands

### wb!botinfo
- Returns information about the bot

### wb!serverinfo
- Returns information abou the server on which WarriorBot is running

### wb!quote
- Returns a random quote and image from WarriorMale

### wb!workout
- Returns with 3 random exercises to comeplete, along with the number of repetitions per exercise and the number of sets
- [Note: this command is still 'under construction']

### wb!pic
- Returns a random picture

***

## Roadmap
[Return to top](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#warriorbot)
***

The roadmap section is where the future of WarriorBot is outlined. In other words, these are the features to be added/improved upon.

### Improve wb!workout
- Be able to specify a muscle group [arms, back, legs, chest, etc.]
- Be able to specify diffiulty level [beginner, intermediate, advanced, warrior]. This will affect the number of reps/sets based on a given level.

### Improve wb!quote
- Be able to specify a category of quote [inspirational, comfort, vaildation, etc]

### Add some text moderation
- In keeping with the WarriorMale Ethos, this text moderation will scan for and delete certain language such as transphobic/homophobic slurs.
- Will probably need a lot of tweaking so as not to make the feature burdensome.

***

## Change Log
[Return to top](https://github.com/Mr-Andrsn/warriorbot/wiki/_new#warriorbot)
***

Below is a list of dates and changes to WarriorBot in order to chronicle its development. The first few change events have been taken directly from the #change-log channel on the test server and modified slightly for easier reading.

### Dec. 21, 2018:

- WarriorBot is born. Congrats, it's a bot!
- The first round of initial coding, test server creation, adding bot to test server, and a "hello world" message is completed.

### Dec. 23, 2018:

- Made quotes draw from a separate .json file instead of having all the quotes in the main [index] code file
- Added a "hello" message for when WarriorBot comes online [actually says _**"Let's Train and Fight!"**_ ]

### Dec. 24, 2018

- wb!quote now will give random quotes AND a picture (the picture will remain the same for now until I can figure out how to make that random as well.)
- Cleaned up some code.
- Added wb!workout which gives a random number of 3 random exercises as well as a random number of sets. [numbers and exercises to be refined at a later date.]

### Dec. 25, 2018

- Added wb!pic which gives a random picture.

### Dec. 29, 2018

- FINALLY got random pictures to show with random quotes!