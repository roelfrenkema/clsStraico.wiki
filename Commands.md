## Description

The commands differ from the Assistant commands in that they do not call upon the API on a user request. Where necessary this has already be done when starting the class.
<br><br>

### /debug {opt}

Debug can take some options. Without any option given it will spill the beans.

Options: 

* completion - the completion info returned by the api call
* internals - the internal property settings
* price - the price of the api call
* words - the words used in the api call
* user - show user data
* version - version of the class

### /helpme

Shows the help page
.
### /getpage \<url\>

Retrieve a webpage use full <url> and stores it in property $Straico::webPage. From here it can be used in method Straico::agentHTML2MD() or as a token _PAGE_ in your prompt. The usability of the retrieved content is up to you. Calling a PDF for instance will not work well as you can imagine. I will be working on this. For now as a little extra, this command would also read a local text based file.

### /histoff

Disable history 

### /histon

Enable history

### /histload \<name\>

Load history. Only use a name. The extension will be added automagically as is the path. The file is saved in the logPath

### /histsave \<name\>

Save history. Only use a name. The extension will be added automagically as is the path. The file loaded the logPath

### /loop \<prompt\>

Loop will run your prompt through all available models. Nice if you don't know which model might give you best results.
 
### /listmodels

List available models in a nice form like:

```
Model 20
Name: Perplexity: Sonar 8x7B Online
Model: perplexity/sonar-medium-online
Coins: 1 - Words: 100
```
The number behind model, here 20, is the number to use in the command /setmodel.

### /setlanguage

Set preferred language for model output. Depending on the model you use the success rate may vary. Not all models speak all language and will fall back to their default language. Also in some cases using a country code might be enough but you are encouraged to us the full name of the language.

### /setmarkup

Set preferred markup for the models output. You can just write markdown or text, but I also had success with mime designators like text/markdown. Machines love that shit so try if your model likes it.

### /setmodel <int>

Set the active model to number of model found in /listmodels. See command [/listmodels](https://github.com/roelfrenkema/clsStraico/wiki/Commands/_edit).

### /settarget

Set the target audience. In most assistants this will influence the output to be better suited for the target. Default is 'anyone'.

### /settone

Set prefered tone for answer. A further enhancement for a preciser answer. The default is 'neutral'.

### /setwrap

Set line lenght. Default = 0 equal to no wrapping. To facilitate devices like phones or tables you can set an environment variable in your terminal with the name 'WORD_WRAP' to set it as a default when you start the class.

### /websearch <term>

Do websearch on a given term. You can use this to find a page you want to retrieve with [/getpage](https://github.com/roelfrenkema/clsStraico/wiki/Commands/_edit)

