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

### agentAcademic($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user topic|
|Output |a paper or article|
|Purpose|do research on topic and prive the result as an article or paper.|
|Remarks|none|

### 	agentBBlog($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user topic||
|Output |A blog |
|Purpose|Quick create a blog of 1000 words about the topic.|
|Remarks|none|


### agentDream($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user topic|
|Output |a prompt |
|Purpose|create a prompt for stability ai.|
|Remarks|none|

### agentEnhancePrompt($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user prompt|
|Output |a better prompt |
|Purpose|create a prompt for use in ai.|
|Remarks|none|

### agentFactcheck($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user text |
|Output |a factcheck |
|Purpose|Factcheck any given text file.|
|Remarks|can be used in combination with \_PAGE\_ to check webpages|

### agentGist($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user text |
|Output |a gist of the text |
|Purpose|gives a gist of the text with neurodivers people in mind|
|Remarks|can be used in combination with \_PAGE\_ |

### agentHtml2md($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user html text |
|Output |markdown text |
|Purpose|converts a html text to markdown|
|Remarks|can be used in combination with \_PAGE\_ |

### agentMBlog($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user topic|
|Output |A blog |
|Purpose|Quick create a blog of 600 words about the topic.|
|Remarks|none|

### agentMkpwd($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a request to create a password|
|Output |a password tailored to user input |
|Purpose|create a password for user and comment on its strenght|
|Remarks|none|

### agentRegEx($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a request for a regular expression|
|Output |a regular expression |
|Purpose|create a regular expression for user|
|Remarks|none|

### agentSBlog($input)|

|   |   |
|---|---|
| Visibility|private|
|Input  |a user topic|
|Output |A blog |
|Purpose|Quick create a blog of 300 words about the topic.|
|Remarks|none|

### agentTextcheck($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a user text|
|Output |commented better text |
|Purpose|create strong text|
|Remarks|this will use /settone /settarget /setmarkup and /setlanguage and therefor the result will be very dependent on these properties. |

### agentTodo($input)

|   |   |
|---|---|
| Visibility|private|
|Input  |a task|
|Output |a todo list |
|Purpose|create a todo list for task|
|Remarks|none|


### agentTux($input)
|
|   |   |
|---|---|
| Visibility|private|
|Input  |a programming problem|
|Output |a solution |
|Purpose|help user with Linux|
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



