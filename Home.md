# Setup your Discord Application

Create a Discord Application and Bot following these instructions on the [JDA-Wiki](https://jda.wiki/using-jda/getting-started/#creating-a-discord-bot).

Obtain the token and save it in some text file in your system.

# System Requirements

Your system needs a python interpreter, nodejs, opnjdk-17 and kotlin installed, to run the project without any issues.

# Setup the Fidelitas project

## Setup with Intellij Idea (should work with Eclipse too)

1.) Clone the repository:

```
git clone https://github.com/TollerNamen/FidelitasBot
```

2.) If you didn't already: Create a text file and put your token into it (Warning: For git commits you should create the file outside of the project directory to ensure that the token is not publicly accessible).

3.) Open the directory of the project in Intellij Idea.

4.) Enter the the file path in your system into the "tokenFile" variable in Config.kt.

5.) Select to run "Main.kt" in Intellij Idea.

## Setup without an IDE:

1.) Clone the repository:

```
git clone https://github.com/TollerNamen/FidelitasBot
```

2.) If you didn't already: Create a text file and put your token into it (Warning: For git commits you should create the file outside of the project directory to ensure that the token is not publicly accessible)

3.) Enter the the file path in your system into the "tokenFile" variable in Config.kt

4.) Open the command line in the directory and enter:

On Linux Shell: ```./gradlew init```, ```./gradlew build``` and then ```./gradlew run```

On Windows Shell: ```.\gradlew.bat init```, ```.\gradlew.bat build``` and then ```.\gradlew.bat run```

Please notify the project admin if these instructions don't work.


# Add all SlashCommands to your server

## Obtain a guild id (Explanation: JDA-Keyword for a Discord server object)

For that you need to become a Discord Developer:

Go into Settings -> Advanced (In the sidebar under App Settings) -> Enable the first option

![Screenshot from 2023-04-06 17-26-46](https://user-images.githubusercontent.com/96446895/230426018-407f064d-55fc-4d5e-8663-07af66993935.png)

Then right click onto a server icon and choose "Copy Server ID", and there you have the guild id!

![Screenshot from 2023-04-06 17-29-42](https://user-images.githubusercontent.com/96446895/230426964-a8f8636d-f952-473a-84e6-a40114daa264.png)

## Finally add the SlashCommands by configuring `Config.kt`:

```kotlin
import java.awt.Color
import java.io.File

val tokenFile = File("/home/admindavid/IdeaProjects/Token/FidelitasToken.txt")
// Add your guild id in this list
val guildIds: List<String> = listOf("832328391347666964")
// set "addCommandsToGuild" this to true to update and add the commands to the guild for one successful start
// because you don't need to add the commands to the guilds every time you restart the project in Discord!
val addCommandsToGuild = false
val embedColor = Color(0x040791)
```