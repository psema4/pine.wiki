This is a basic description for how we plan submission, updating, and basic structure of games to work. Games will be hosted as Github repositories with a branch called `pine-publish`.

# Submission
A web interface will be set up for developers to submit their games. This interface wil require developers to have an account and log in. (Review process still being worked on, see [Game Review Process](https://github.com/jeremyckahn/pine/wiki/Game-Review-Process) for updates)

# Update
The Github repositories will have a branch called `pine-publish` to which the developer pushes any updates. These updates will be checked for, and the updates will be pulled to the device when the game is not running (users will have the option to manually download updates if they choose).

# Structure
All games need a base html file called `index.html` that loads needed JavaScript and CSS for the game to run.

### Data
There will be a `data` folder in the repo to contain JSON files describing data for the game. It will contain the following files:
* game.json - Data on the game such as name and description ([Game Package](https://github.com/jeremyckahn/pine/wiki/Game-Package))
* changelog.json - An array of updates including version number and description
* achievements.json - An array defning the game's achievements ([Achievements](https://github.com/jeremyckahn/pine/wiki/Achievements))

_Todo: Make example pages for each JSON file to clarify how it should look_