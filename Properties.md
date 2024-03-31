## Description
Here you will find the properties used in the class. Most will be private but the public ones are available to you when using the class in your own programming. Please be aware that any changes to the class itself will be overwritten by updates.
<br><br>

| Property | Description |
| -------- | ----------- |
| public $aiLanguage | Current working language, default **English** set in the construct function. Can be changed from the prompt by command /setlanguage {language}. |
| public $aiMarkup | Current markup for the output, default **plain/text**. Mime types available or other desigations depend on the LLM you use. Can be changed from the prompt by command /setmarkup {type}. |
| public $aiModel | Current working model, default **anthropic/claude-3-haiku:beta**. Can be changed from the prompt by command /setmodel {int} You can retrieve the {int} from the modellist, being the number in front of the model.|
| private $arModels | Filled with available models by construct to avoid unnececary calls. |
| public $aiTarget | The audience you target - default **anybody**. Can be changed from the prompt by command /settarget {target}|
| public $aiTone | the tone used in answers - default **neutral**. Can be changed from the prompt by command /settone {tone}|
| private $apiKey | secure apiKey retrieval by env variable **STRAICO_APIKEY**, Set this before starting the class or better set it in your shell.|
| private $arUser | filled with userdata on construct to avoid unneccacery calls. Can be called by command /userinfo.|
| private $clsVersion | version set in construct to reflect current version. Can be called by command /version|
| private $webPage| filled with data of command /getpage {url} |
| public $aiWrap | The value of the wrap position for the class. **Default 0** = is no wrap.|
| private $aiOutput | The **JASON decoded** array information returned by the LLM |
| private $aiInput | The complete **input string** for the LLM |
| private $aiSkipper | Used to skip user references in some ai calls |
| private $aiLog | Used to log output to file |
