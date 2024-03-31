## Description

Here you will find the methods used in the class. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>

| Method | Description |
| ------ | ----------- |
|Function: \_\_construct|Input   : not applicable<br>Output  : none<br>Purpose : sets initial values on instantiating class <br><br>Remarks:<br><br>This is a great place to set your initial values like your own language or the model to work with.|
|Function: apiCompletion($aiMessage)|Input   : $aiMessage - is the prompt<br>Output  : returns response content<br>Purpose : Complete an API call with the prompt info <br><br>Remarks:<br><br>Returns the response content. At later time this will be<br>adjusted to reflect the other information|
|Function: agentFactcheck($input)|Input   : a rumor, news, anything you want to check<br>Output  : returns a fouded opinion<br>Purpose : check if the input has any merit <br><br>Remarks:<br><br>Private function used by $this->userPrompt()<br>Choose your llm wisely<br>TODO: output format choice|
|Function: agentGist()|Input   : first retrieve a page with /getpage<br>Output  : a gist of the document<br>Purpose : Support neurodiversive learning<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: agentTodo($input)|Input   : a task for a todo list<br>Output  : returns a todo list<br>Purpose : Create a Todo list from a given task<br><br>Remarks:<br><br>Private function used by $this->userPrompt()<br>I advise the use anthropic/claude-3-sonnet for this because it<br>seems best up to the task atm.|
|Function: agentTux($input)|Input   : requeston linux related maters<br>Output  : returns a solution<br>Purpose : Help the user with linux problems<br><br>Remarks:<br><br>Private function used by $this->userPrompt()<br>I advise the use a LLM that is specialized in coding.|
|Function: apiModels()|Input   : none<br>Output  : Returns array of models available<br>Purpose : List current models and info<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: apiUser()|Input   : none<br>Output  : Returns array of userinfo<br>Purpose : List current user and info<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: changeModel($input)|Input   : $input - user input string<br>Output  : info on new model<br>Purpose : change llm in use<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: getWebpage($url)|Input   : url of page<br>Output  : Stores retrieved page as string in $this->webPage<br>Purpose : retrieve a webpage to use in a prompt<br><br>Remarks:<br><br>TODO: Private function used by $this->userPrompt(). Need way to<br>      include stored page in prompt.|
|Function: listModels()|Input   : none<br>Output  : print model list<br>Purpose : printing a nicely formated model list with info and <br>          pointer to use for /setmodel<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: listHelp()|Input   : none<br>Output  : Shows a help page <br>Purpose : Help the user with internal commands<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: listUpdates()|Input   : none<br>Output  : Shows a page with updates<br>Purpose : Inform user about changes<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: stopPrompt()|Input   : none<br>Output  : stops execution with errorcode 0<br>Purpose : stop app<br><br>Remarks:<br><br>Private function used by $this->userPrompt()|
|Function: $userPrompt()|Input   : keystrokes<br>Output  : depends on user input<br>Purpose : run the class<br><br>Remarks:<br><br>TODO: public function needs cleanup for readability.| 
|Function: $webSearch($strQ)|Input   : $strQ - search string<br>Output  : result from duckduckgo<br>Purpose : find pages for user<br><br>Remarks:<br><br>private function used by this->userPrompt()|
| private function agentTone|   Find the right tone for your text. Becomes extremely powerfull in combination with /settone, /settarget and even /setlanguage if you are looking for a translation.| private function agentJudge|  Get an opinion on your text. Becomes extremely powerfull in combination with /settone, /settarget and even /setlanguage if you are looking for a translation.|
| private function agentSBlog|  Will return a 300 word test|
| private function agentMBlog|  Will return a 600 word test|
| private function agentBBlog|  Will return a 1000 word test|
| private function debugInternals|  Outputs internals|
| private function debugCompletion|  Outputs the completion info|
| private function debugPrice|  Outputs token costs|
| private function debugWords|  Output information on used words|
| private function agentEnhancePrompt | Takes a prompt and tries to improve on it. Ofcause choice of LLM matters. |
| private function agentAcademic | Do research present in paper |
| private functiom agentRegEx | Help with the often tedious task of making one. Could probably done by /tux too |
| private function agentPwd | Help creating a save password |
| private function agentHTML2MD | gives a markdown presentation of \_PAGE\_ |

