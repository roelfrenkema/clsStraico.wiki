## Description
Here you will find the properties used in the class as of v1.10.1. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>

### Constants

Except for the HELP constant these are all the main prompts for the several agents.

*  private const ACADEMIC 
*  private const BASEROLE 
*  private const BBLOG 
*  private const DREAM 
*  private const ENHANCE 
*  private const FACTCHECK 
*  private const GIST 
*  private const HELP 
*  private const HTML2MD 
*  private const MBLOG 
*  private const MKPWD 
*  private const PROMPT 
*  private const REGEX 
*  private const SAYLOR 
*  private const SBLOG 
*  private const TEXTCHECK 
*  private const TODO 
*  private const TUX
  
### Private properties

| Property | Description |
| ---  | ---  |
| private $aiAnswer | answer of ai|
| private $aiInput     | complete ai input|
| private $aiOutput    | complete ai output|
| private $aiRole      | Keep track of the role|
| private $apiKey      | secure apiKey|
| private $arModels    | filled with available models|
| private $chatHistory | Keep a history to emulate chat|
| private $chatRoll    | Keep a history use internal|
| private $clsVersion  | version |
| private $userAgent   | Useragent string|
| private $usrPrompt   | userprompt preserved getInput()|

### Public properties

| property | Description |
| --- | --- |
|  public $aiLog         |log convo to file true/false|
|  public $aiModel       |current working model|
|  public $aiWrap        |wrap output.|
|  public $arUser        |filled with userdata|
|  public $historySwitch |use history true/false|
|  public $logPath       |log path also used for history|
|  public $pubRole       |Current chat role|
|  public $userPipe      |user pipecommand|
|  public $webPage       |filled with _PAGE_ data|

