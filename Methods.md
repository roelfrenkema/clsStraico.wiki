## Description

Here you will find the methods used in the class. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>


### \_\_construct()

|   |   |
|---|---|
|Input  |not applicable|
|Output |none|
|Purpose|Sets default values on instantiated object.|
|Remarks|At this moment do not fiddle with it for settings. They will be overwritten in new releases.|

### userPrompt()

|   |   |
|---|---|
| Visibility|public|
|Input  |user input will be gathered through readline|
|Output |no direct output|
|Purpose|gathering user prompt and either act on it as a command or as prompt|
|Remarks|none|

### apiCompletion($aiMessage)

|   |   |
|---|---|
| Visibility|public|
|Input  |prompt  |
|Output |api response|
|Purpose|communicates with the api  |
|Remarks|none|

### agentChat($name,$input)

|   |   |
|---|---|
| Visibility|private|
|Input  |$name lowercase prompt name|
|       |$input userprompt|
|Output | n/a |
|Purpose|create chat environment|
|Remarks|none|


### agentDo($name,$input)

|   |   |
|---|---|
| Visibility|private|
|Input  |$name lowercase prompt name|
|       |$input userprompt|
|Output |n/a |
|Purpose|execute a prompt|
|Remarks|none|


### addHistory($user,$assistant)

|   |   |
|---|---|
| Visibility|private|
|Input  |$user userline|
|       |$assistant assistant line|
|Output |n/a |
|Purpose|build history|
|Remarks|none|

### apiModels()

|   |   |
|---|---|
| Visibility|private |
|Input  |none|
|Output |api models |
|Purpose|gets called once by \_\_construct and models are stored|
|Remarks|none|

### apiUser()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |api user data |
|Purpose|gets called once by \_\_construct and data is stored|
|Remarks|has an apikey check that can quit the class|

### changeModel($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |integer for the model|
|Output |reports new model set |
|Purpose|switch to other model|
|Remarks|the integer can be found by [/listmodels](https://github.com/roelfrenkema/clsStraico/wiki/Commands#listmodels) |

### chatTime()

|   |   |
|---|---|
| Visibility|private|
|Input  |n/a|
|Output |n/a |
|Purpose|add date and time to history|
|Remarks||

### debugCompletion()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |reports completion info of last call|
|Purpose|debugging class|
|Remarks|none|

### debugInternals()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |reports class state |
|Purpose|debugging class|
|Remarks|none|


### debugHandeling($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a debug class. see commands|
|Output |debug info |
|Purpose|debugging class|
|Remarks|none|

### debugPrice()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |reports price of last call |
|Purpose|debugging class|
|Remarks|none|

### debugUser()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |reports current user data |
|Purpose|debugging class|
|Remarks|none|

### debugWords()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |reports words used in last call |
|Purpose|debugging class|
|Remarks|none|

### getWebpage($url)

|   |   |
|---|---|
| Visibility|private|
|Input  |url of page|
|Output |report if page was collected |
|Purpose|retrieve a webpage for usage|
|Remarks|none|


### getInput()

|   |   |
|---|---|
| Visibility|private|
|Input  |n/a|
|Output |string with input |
|Purpose|retrieve userinput|
|Remarks|none|

### initChat()

|   |   |
|---|---|
| Visibility|private|
|Input  |n/a|
|Output |n/a |
|Purpose|clears chat history|
|Remarks|none|

### listModels()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |report models available |
|Purpose|Show a list of all models with an integer to switch|
|Remarks|none|

### listHelp()

|   |   |
|---|---|
| Visibility|private|
|Input  |none|
|Output |help page |
|Purpose|Show help for commands|
|Remarks|none|

### loadHistory($name)

|   |   |
|---|---|
| Visibility|private|
|Input  |$name is history file name without extension|
|Output |n/a |
|Purpose|Load History|
|Remarks|none|

### saveHistory($name)

|   |   |
|---|---|
| Visibility|private|
|Input  |$name is history file name without extension|
|Output |n/a |
|Purpose|save current history|
|Remarks|none|

### stopPrompt()

|   |   |
|---|---|
| Visibility|private|
|Input  |none (yet) 
|Output |goodbye |
|Purpose|Ordely leave class|
|Remarks|none|

### webSearch( $strQ )

|   |   |
|---|---|
| Visibility|private|
|Input  |websearch term| 
|Output |search results |
|Purpose|Find webpages to use|
|Remarks|none|



