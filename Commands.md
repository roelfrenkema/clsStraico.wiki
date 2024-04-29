## Description

These commands differ from the Assistant commands in that they do not call upon the API on a user request. Where necessary this has already be done when starting the class. Thse have been updated as of v1.10.1.
<br><br>

### /baserole

Return from one of the conversational assistants.

### /exit

Exit the program. 

### /getpage \<url\>

Retrieve a webpage use full <url> and stores it in property $Straico::webPage. From here it can be used in method Straico::agentHTML2MD() or as a token _PAGE_ in your prompt. The usability of the retrieved content is up to you. Calling a PDF for instance will not work well as you can imagine. I will be working on this. For now as a little extra, this command would also read a local text based file.

### /helpme

Shows the help page

### /histdelete

Destroy current chat history. Be aware that you need to turn of history if you want to prevent stacking again.
.
### /histload \<name\>

Load history. Only use a name. The extension will be added automagically as is the path. The file is saved in the logPath

### /histon

Enable history

### /histoff

Disable history 

### /histsave \<name\>

Save history. Only use a name. The extension will be added automagically as is the path. The file loaded the logPath

### /listmodels

List available models in a nice form like:

```
Model 20
Name: Perplexity: Sonar 8x7B Online
Model: perplexity/sonar-medium-online
Coins: 1 - Words: 100
```
The number behind model, here 20, is the number to use in the command /setmodel.

### /logoff

Stop logging

### /logon

Start logging
 
### /loop \<prompt\>

Loop will run your prompt through all available models. Nice if you don't know which model might give you best results.

### /setmodel <int>

Set the active model to number of model found in /listmodels. See command [/listmodels](https://github.com/roelfrenkema/clsStraico/wiki/Commands/_edit).

### /setpipe

Set a new pipe string

### /version

Show current version
 
### /setwrap

Set line lenght. Default = 0 equal to no wrapping. To facilitate devices like phones or tables you can set an environment variable in your terminal with the name 'WORD_WRAP' to set it as a default when you start the class.

### /unsetpipe

Unset pipe string effectively stop pipping.

### /websearch <term>

Do websearch on a given term. You can use this to find a page you want to retrieve with [/getpage](https://github.com/roelfrenkema/clsStraico/wiki/Commands/_edit)

