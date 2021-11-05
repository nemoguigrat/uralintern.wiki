# Гайд по запросам:
* ### Страницы:
http://<host>/admin - Доступ к странице администратора
* ### Пользватель:
##### GET http://<host>/api/user/login - Запрос для авторизации пользователя
#### Headers:
Content-Type : application/json

#### Тело запроса : 
```
{
    "user" : {
        "email" : "<email>",
        "password" : "<password>"
    }
} 
```
### Тело ответа : 
```
{
    "user": {
        "email": "<email>",
        "username": "<name>",
        "token": "<token>"
    }
}
```
##### GET http://<host>/api/user/login - Запрос для получения пользователя по токену
#### Headers:
Content-Type : application/json
Auhtorization : Token <token>

### Тело ответа : 
```
{
    "user": {
        "email": "<email>",
        "username": "<name>",
        "token": "<token>"
    }
}
```
    * POST http://<host>/api/user/login
    * GET http://<host>/api/stage
    * GET http://<host>/api/grade/description
    * GET http://<host>/api/grade/get/all
    * GET http://<host>/api/grade/get/report
    * POST http://<host>/api/grade/create-update
    * GET http://<host>/api/trainee/team
    * PUTCH http://<host>/api/trainee/image-upload
    * GET http://<host>/api/trainee
    
