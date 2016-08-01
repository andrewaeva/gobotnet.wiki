#Admin API

#### POST /api/v1/admin/auth

> Аутентитификация, получение jwt токена


Parameters 
* username(POST)
* password(POST)

Response
* "jwt_token":"токен"

***

#### GET /api/v1/admin/get_active_users

> Получение списка активных зараженных машин

Response
* [{"uuid":"","ip":"","name":"","command":"","time":"","information":""},{}]

***

#### POST /api/v1/admin/set_command/:uuid

> Установка команды для машины

Parameters
* command (POST)
* command_param (POST) в base64

Response
* "status":"ok"

***

#### POST /api/v1/admin/set_file/:uuid

> Установка файла для машины

Parameters
* data (POST) - файл в base64

Response
* "status":"ok"

***

#### POST /api/v1/admin/deactivate_users

> "Обнуление" активности машин 

Response
* "status":"ok"

***

#### POST /api/v1/admin/deactivate_user/:uuid

> "Обнуление" конкретной машины

Response
* "status":"ok"

***

#### GET /api/v1/admin/get_files/:uuid

> Получение списка файлов для uuid

Parameters
* uuid

***

#### GET /api/v1/admin/get_screenshots/:uuid

> Получение списка скриншотов для uuid

Parameters
* uuid

***

#### GET /api/v1/admin/get_output_command/:uuid

> Получение списка команд для uuid

Parameters
* uuid

***