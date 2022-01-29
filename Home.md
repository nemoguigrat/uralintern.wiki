# Пользватель

***

### Авторизация пользователя
**POST** @host/api/user/login

**Заголовки:**

Content-Type : application/json

**Тело запроса** : 
```
{
    "user" : {
        "email" : *
        "password" : *
    }
} 
```
**Тело ответа** : 
```
{
    "user": {
        "id": *
        "email": *
        "username": *
        "system-role": *
        "token": *
    }
}
```

***

### Данные авторизованного пользователя
**GET** @host/api/user

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** : 
```
{
    "user": {
        "id": *
        "email": *
        "username": *
        "system-role": *
        "token": *
    }
}
```
***

# Стажер

***

### Данные стажера
**GET** @host/api/trainee

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "trainee": {
        "id": *
        "user": {
            "id": *
            "username": *
            "social_url": *
        },
        "team": {
            "team_name": *
            "curator": {
                "user": {
                    "id": *
                    "username": *
                    "social_url": *
                }
            }
        },
        "event": {
            "id": *
            "event_name": *
            "date": YYYY-MM-DD
            "is_active": true/false
        },
        "date_start": YYYY-MM-DD
        "internship": *
        "course": *
        "speciality": *
        "institution": *
        "image": _image-link_
    }
}
```

***

### Состав команды
**GET** @host/api/trainee/team

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "trainee": {
        "id": *
        "username": *
        "internship": *
        "image": _image-link_
        "event": *
        "stages": [
            {
                "id": *
                "stage_name": *
            }
        ]
    },
    "team": [
        {
            "id": *
            "username": *
            "team_name": *
            "internship": *
            "image": _image-link_,
            "social_url": *
            "event": *
            "stages": [
                {
                    "id": *
                    "stage_name": *
                }
            ]
        }
    ]
}
```

***

### Загрузка изображения
**PATCH** @host/api/trainee/image-upload

**Заголовки:**

Content-Type : multipart/form-data

Authorization: Token < token>

**Тело запроса** :

```
{
    "image": `file_form`
}
```

***

# Оценки

***

### Описание оценок
**GET** @host/api/grade/description

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "descriptions": [
        {
            "id": *
            "name": *
            "description": *
        }
    ]
}
```

***

### Оценки, полученные стажером 
**GET** @host/api/grade/get/to

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "grades": [
        {
            "user": *
            "trainee": *
            "team": *
            "stage": *
            "competence1": *
            "competence2": *
            "competence3": *
            "competence4": *
        }
    ]
}
```

***

### Оценки, выставленные стажером
**GET** @host/api/grade/get/from

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "grades": [
        {
            "user": *
            "trainee": *
            "team": *
            "stage": *
            "competence1": *
            "competence2": *
            "competence3": *
            "competence4": *
        }
    ]
}
```

***

### Отчет
**GET** @host/api/grade/get/report

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "rating": {
        "general": {
            "competence1": *
            ....
            "competence4": *
        },
        "self": {
            "competence1": *
            ....
        },
        "team": {
            "competence1": *
            ....
        },
        "expert": {
            "competence1": *
            ....
            "competence4": *
        }
    }
}
```

***

### Оценивание
**POST** @host/api/grade/create-update

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело запроса** :

```
{
    "grade":
        {
            "trainee": * (обязательное поле)
            "stage": * (обязательное поле)
            "competence1": *
            "competence2": *
            "competence3": *
            "competence4": *
        }
}
```

***

# Другие запросы

***

### Состав команд для кураторов, экспертов и администраторов
**GET** @host/api/expert/teams

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "teams": {
        "<team-name>": [
            {
                "id": *
                "username": *
                "team_name": *
                "internship": *
                "image": _image_link_
                "social_url": *
                "event": *
                "stages": [
                    {
                        "id": *
                        "stage_name": *
                    }
                ]
            }
        ]
    }
}

```

***

### Этапы мероприятия
**GET** @host/api/stages/@int:event_id

**Заголовки:**

Content-Type : application/json

Authorization: Token < token>

**Тело ответа** :

```
{
    "stages": [
        {
            "id": *
            "stage_name": *
            "date": YYYY-MM-DD
            "is_active": true/false
            "event": *
        }
    ]
}

```

***