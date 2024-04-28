## Description

Here you will find the methods used in the class as of v1.10.1. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>

### private function addHistory($user, $assistant)

Add user prompt and model anser to current history

### private function addLog($user, $assistant)

Add user prompt and model anser to current history

### private function agentDo($sysRole, $userInput)

Execute assistant prompts that have no chat need

### private function apiModels()

Retrieves list with current models

### private function apiPipe()

Executes the pipe command

### private function apiUser()

Collects the user data

### private function changeModel($input)

Changes the current model

### private function chatTime()

Obsolete !!!!

### private function getWebpage($url)

Collects a requested Page

### private function initChat()

Resets chathistory

### private function listModels()

Lists available models

### private function loadHistory($name)

Loads a saved history

### private function saveHistory($name)

Save current history

### private function stopPrompt()

Terminates program

### private function webSearch($strQ)

Executes a websearch

### public function apiCompletion($sysRole, $userInput)

Executes the api completion command

### public function getInput()

Readline function to get user input

### public function loopModels($userInput)

Loop a prompt through all available models

### public function userPrompt($input)

Decision model to proccess input
