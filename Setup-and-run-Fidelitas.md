# Setup your Discord Application

Create a Discord Application and Bot following these instructions on the [JDA-Wiki](https://jda.wiki/using-jda/getting-started/#creating-a-discord-bot).

Obtain the token and save it in some text file in your system.

# Setup the Fidelitas project

## Setup with Intellij Idea (should work with Eclipse too)

1.) Clone the repository:

```git clone https://github.com/TollerNamen/FidelitasBot```

2.) If you didn't already: Create a text file and put your token into it (Warning: For git commits you should create the file outside of the project directory to ensure that the token is not publicly accessible).

3.) Open the directory of the project in Intellij Idea.

4.) Enter the the file path in your system into the "tokenFile" variable in Config.kt.

5.) Select to run "Main.kt" in Intellij Idea.

## Setup without an IDE:

1.) Clone the repo:

```git clone https://github.com/TollerNamen/FidelitasBot```

2.) If you didn't already: Create a text file and put your token into it (Warning: For git commits you should create the file outside of the project directory to ensure that the token is not publicly accessible)

3.) Enter the the file path in your system into the "tokenFile" variable in Config.kt

4.) Open the command line in the directory and enter:

On Linux Shell: ```./gradlew init```, ```./gradlew build``` and then ```./gradlew run```

On Windows Shell: ```.\gradlew.bat init```, ```.\gradlew.bat build``` and then ```.\gradlew.bat run```

Please notify the project admin if these instructions don't work.