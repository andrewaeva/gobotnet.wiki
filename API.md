#Api


#### GET /api/v1/register/:name/:information

> Когда бот приходит в первый раз он регистрируется


Parameters 
* name - уникальное имя зараженной машины
* information - данные о машине в кодировке Base64 (вывод команд whoami, ipconfig)


Response
* "token":"uuid"

***


#### GET /api/v1/get_command/:uuid

> Бот получает команду


Parameters 
* uuid - уникальный токен для машины


Response
* "commmand":"команда"
* "command_param": "base64 параметры"


***

#### GET /api/v1/idle/:uuid

> Отстут бота о том что он жив


Parameters 
* uuid - уникальный токен для машины


Response
* "status":"ok"

***

#### POST /api/v1/download/:uuid

> Заливка файла скаченного с зараженной машины


Parameters 
* uuid - уникальный токен для машины
* data (POST) - файл в base64
* file - название файла или директории

Response
* "status":"ok"

***

#### GET /api/v1/upload/:uuid

> Загрузка файла на машину


Parameters 
* uuid - уникальный токен для машины

Response
* "data":"файл в base64"

***

#### GET /api/v1/upload/:uuid

> Загрузка файла на машину


Parameters 
* uuid - уникальный токен для машины

Response
* "data":"файл в base64"

***

#### POST /api/v1/screenshot/:uuid

> Результат выполнения команды на зараженной машине


Parameters 
* uuid - уникальный токен для машины
* output (POST) - результат выполнения команды
* command (POST) - команда

Response
* "status":"ok"

***

#Возможные типы команд

* idle - совершать отстук на /api/v1/idle/:uuid 
* exec "CMD" - выполнить CMD и отправить результат на /api/v1/output_command/:uuid
* download "FILE" - прочитать FILE и отправить его содержимое на /api/v1/download/:uuid
* upload - скачать файл с /api/v1/upload/:uuid и записать на диск
* screenshot - сделать скриншот и отправить на /api/v1/screenshot/:uuid
* destroy - самоуничтожение