ChatPhrases is a very simple system. If you do experience any issues, please make sure you have followed all instructions on this page, before requesting support [here](http://www.spigotmc.org/threads/chatphrases.10309/).

For a list of all phrases defined in the default config.yml file, please see the [config.yml reference](https://github.com/ZeWildGuy/ChatPhrases/wiki/Config.yml-Reference) page.

## Adding the plugin as a library

1. Download the latest version of ChatPhrases [here](http://www.spigotmc.org/resources/chatphrases.311/).
2. Add the ChatPhrases.jar file as an external library(or whatever your IDE/compiler calls it)
3. Make sure you add the following line to your plugin.yml file `softdepend: [ChatPhrases 2]` so that you can use ChatPhrase methods in your `onEnable()` method.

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

## Creating Phrases

Following these simple steps will guide you through the process of creating phrases.

1. Make sure you are using the latest ChatPhrases version. A download link can be found [here](http://www.spigotmc.org/resources/chatphrases.311/).
1. In your main class, add the `uk.co.quft.chatphrases2.ChatPhrase` file as an import.
1. For each phrase you want to be able to use, use the following method in your `onEnable()` class:<br />
      `ChatPhrase.register("phrase_id", "phrase_content");`<br />
   `phrase_id` is the simple id string, used to find your phrase when using the `getPhrase()` method.<br />
Unless you want another plugin to be able to override your phrase, it is recommend that you use a prefix on your phrase id, to make sure that your plugin is the only plugin using that phrase id. <br />
   `phrase_content` is what is returned when requesting the phrase. You may use any normal Minecraft chat formatting codes. <br />

### Defining variables in your phrase

ChatPhrases offers users the ability to define variables for phrases. Variables are defined in the location that they will be used in the phrase. 

To define a variable, you put down two `%` symbols with the id of the variable between them. This is similar to the syntax used for separating the phrase id and contents, therefore you **must** not use `%b%` as a variable definition. E.g. `This a a phrase with a %variable%` In the example, the name of the variable is "variable", when defining a value to this variable, the variable_name will be the value between the % symbols.

When naming variables, you should try to describe what they do so that others editing or using the phrase know what the value should be.

**NOTE** 
The plugin comes with the following phrases already defined: <br />
`example_phrase`, `phrase_id`, `unknown_command`, `no_permissions`, `no_valid_arguments`, `reloading_plugin`.

## Using Phrases

Using phrases is just as simple as creating them. There is more extensibility however.

1. Make sure you are using the latest ChatPhrases version. A download link can be found [here](http://www.spigotmc.org/resources/chatphrases.311/).
1. In the file that you wish to use the phrase, import the `uk.co.quft.chatphrases2.ChatPhrase` file.
1. Where you want to use the phrase, use the method `ChatPhrase.getPhrase("phrase_id")`, where`phrase_id` is the id of the phrase you would like to use. This will retrieve the phrase and return a string, containing the phrase contents. 
1. If the phrase contains a variable, use the method `ChatPhrase.getPhrase("phrase_id", "map_of_variables")`, where `phrase_id` is the id of the phrase you would like to use and `map_of_variables` is a map of all the variables and their values in the phrase.<br />

### Using variables in your phrase

ChatPhrases offers users the ability to define variables for phrases. Variables are defined in the location that they will be used in the phrase. 

1. To define the value of variables in a phrase, create a HashMap object in the following way: `private static HashMap<String, String> phraseVariables = new HashMap<String, String>();`. **Remember** to define it as public if you plan to use it in different classes from the one it is defined in.
2. To add a value to a variable, use the following statement: `phraseVariables.put(variable_name, variable_value);` Where "variable_name" is the name of the variable you want to add a value to and "variable_value" is the value of the variable. Repeat this for each variable you would like to add a value to.
3. When calling a phrase with `getPhrase(requested_phrase_id, map_of_variables)`. Where the method asks for map_of_variables, you pass in the map object.

**SUGGESTED USES** 
Variables can be used for a number of things. One option is using variables to define colours. Using variables, a phrase can keep it's wording but different colours can be used in different circumstances.