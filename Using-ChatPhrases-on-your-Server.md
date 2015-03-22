The ChatPhrases plugin makes it easy for your server to globalise messages and to override messages. This prevents a strange mix of different error messages and can help point players your website or to another command if something goes wrong.

[Installation Guide](https://github.com/QUFT/ChatPhrases-2/wiki/Installation-guide#installing-on-your-server)

## Editing phrases in the config.yml file

When a plugin registers a phrase it is automatically added to the ChatPhrases config.yml file. It is in this file that you can edit each phrase. A phrase will look like this under the phrases section `example_phrase: example value`. 

If you want to edit what is displayed when the phrase is requested, edit the portion on the right hand side of the colon(:). In the example above, the `example_phrase` part of it is the phrase id. You **must never** edit this as the plugin relies on this to identify it. The `example value` is the phrase value which will be displayed when a plugin requests the phrase. 

You can use any of Minecraft's default chat formatting codes in a phrase. If a phrase contains a variable (which is two % symbols with a value in-between them such as `%variable_name%`) you should keep it in place or move it around so that it's value is still displayed in the same context.

## Overriding messages

ChatPhrases has the ability to override messages that are not registered phrases. This includes ban, kick and server close messages. 