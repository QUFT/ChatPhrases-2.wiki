Here are some quick guides on installing ChatPhrases into your plugin or server. When using your ChatPhrases plugin, the ChatPhrases.jar file **must** be installed on your server.

## Installing ChatPhrases in your plugin

1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
2. Add the ChatPhrases.jar file as an external library(or whatever your IDE/compiler calls it)

### In Eclipse

1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
2. In Eclipse right clicking on the project and selecting properties. 
3. Navigate to to "Java Build Path" and pick the "Libraries" tab. 
4. Select the "Add External Jars" option. Browse to where you saved the ChatPhrases.jar file and choose it as        your external library.

### In IntelliJ IDEA

1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
2. In IDEA, go to File>Project Structure
3. Navigate to to "Libraries" tab.
4. Press the plus button and select "Java" from the list that pops down. Browse to where you saved the ChatPhrases.jar file, select it and press "Ok".

## Installing on your server

1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
1. Upload the ChatPhrases.jar file to the /plugins directory of your server.
1. Restart the server, the plugin should be installed.

## Upgrading ChatPhrases

1. Stop your server.
1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
1. Upload the ChatPhrases.jar file to the /plugins directory of your server, completely overwrite the existing file.
1. Open your config.yml file and copy any custom phrases defined in it, then delete the config.yml file.
1. Start your server.
1. Open the newly generated config.yml file and paste in your custom phrases beneath the existing ones.
1. Then type the command "/chatphrases reload" to reload the phrases.

## Further Help

If any of the above process are not working, please carefully follow the instructions again before requesting support [here](http://www.spigotmc.org/threads/chatphrases.10309/).