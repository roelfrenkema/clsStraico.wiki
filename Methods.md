## Description

Here you will find the methods used in the class. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>


### function \_\_construct()

Input   : not applicable<br>
Output  : none<br>
Purpose : Sets default values on instantiated object.<br>
Remarks : At this moment do not fiddle with it for settings. They will be overwritten in new releases.

### public function userPrompt()

Input   : user input will be gathered through readline    
Output  : no direct output  
Purpose : gathering user prompt and either act on it as a command or as prompt    
Remarks : none

### public function apiCompletion($aiMessage)

Input   : prompt    
Output  : api response  
Purpose : communicates with the api    
Remarks : none

### private function agentAcademic($input)

Input   : a user topic  
Output  : a paper or article  
Purpose : do research on topic and prive the result as an article or paper.  
Remarks : none  

### 	private function agentBBlog($input)

Input   : a user topic  
Output  : A blog   
Purpose : Quick create a blog of 1000 words about the topic.  
Remarks : none  


### private function agentDream($input)

Input   : a user topic  
Output  : a prompt   
Purpose : create a prompt for stability ai.  
Remarks : none  

### private function agentEnhancePrompt($input)

Input   : a user prompt  
Output  : a better prompt   
Purpose : create a prompt for use in ai.  
Remarks : none  

### private function agentFactcheck($input)

Input   : a user text   
Output  : a factcheck   
Purpose : Factcheck any given text file.  
Remarks : can be used in combination with \_PAGE\_ to check webpages

### private function agentGist($input)

Input   : a user text   
Output  : a gist of the text   
Purpose : gives a gist of the text with neurodivers people in mind  
Remarks : can be used in combination with \_PAGE\_ 

### private function agentHtml2md($input)

Input   : a user html text   
Output  : markdown text   
Purpose : converts a html text to markdown  
Remarks : can be used in combination with \_PAGE\_ 

### private function agentMBlog($input)

Input   : a user topic  
Output  : A blog   
Purpose : Quick create a blog of 600 words about the topic.  
Remarks : none  

### private function agentMkpwd($input)

Input   : a request to create a password  
Output  : a password tailored to user input   
Purpose : create a password for user and comment on its strenght  
Remarks : none  

### private function agentRegEx($input)

Input   : a request for a regular expression  
Output  : a regular expression   
Purpose : create a regular expression for user  
Remarks : none

### private function agentSBlog($input)  

Input   : a user topic  
Output  : A blog   
Purpose : Quick create a blog of 300 words about the topic.  
Remarks : none  

### private function agentTextcheck($input)

Input   : a user text  
Output  : commented better text   
Purpose : create strong text  
Remarks : this will use /settone /settarget /setmarkup and /setlanguage and therefor the result will be very dependent on these properties. 

### private function agentTodo($input)

Input   : a task  
Output  : a todo list   
Purpose : create a todo list for task  
Remarks : none


### private function agentTux($input)
  
Input   : a programming problem  
Output  : a solution   
Purpose : help user with Linux  
Remarks : none

### private function apiModels()

Input   : none  
Output  : api models   
Purpose : gets called once by \_\_construct and models are stored  
Remarks : none

### private function apiUser()

Input   : none  
Output  : api user data   
Purpose : gets called once by \_\_construct and data is stored  
Remarks : has an apikey check that can quit the class

### private function changeModel($input)

Input   : integer for the model  
Output  : reports new model set   
Purpose : switch to other model  
Remarks : the integer can be found by [/listmodels](https://github.com/roelfrenkema/clsStraico/wiki/Commands#listmodels) 

### private function debugCompletion()

Input   : none  
Output  : reports completion info of last call  
Purpose : debugging class  
Remarks : none

### private function debugInternals()

Input   : none  
Output  : reports class state   
Purpose : debugging class  
Remarks : none

### private function debugPrice()

Input   : none  
Output  : reports price of last call   
Purpose : debugging class  
Remarks : none

### private function debugUser()

Input   : none  
Output  : reports current user data   
Purpose : debugging class  
Remarks : none

### private function debugWords()

Input   : none  
Output  : reports words used in last call   
Purpose : debugging class  
Remarks : none

### private function getWebpage($url)

Input   : url of page  
Output  : report if page was collected   
Purpose : retrieve a webpage for usage  
Remarks : none

### private function listModels()

Input   : none  
Output  : report models available   
Purpose : Show a list of all models with an integer to switch  
Remarks : none

### private function listHelp()

Input   : none  
Output  : help page   
Purpose : Show help for commands  
Remarks : none

### private function stopPrompt()

Input   : none (yet) 
Output  : goodbye   
Purpose : Ordely leave class  
Remarks : none

### private function webSearch( $strQ )

Input   : websearch term 
Output  : search results   
Purpose : Find webpages to use  
Remarks : none



