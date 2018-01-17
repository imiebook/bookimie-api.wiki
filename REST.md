# REST

## Controller

Exemple d'implementation de l'API REST avec le controller UsersController

* get all users GET /users
* get specific user GET /users/{id}
* add user POST /users
* delete user DELETE /users/{id}

Les routes sont définit dans le fichier routing.yml : 
* routing.yml : definit que le controller est accessible par appel REST
* UsersController : on utilise des annotations pour définir la route exact de chaque action
![](https://image.ibb.co/iUqehR/getUsers.png)

## Validation

La validation est implémentée grâce au fichier UsersValidator et au fichier validation.yml : 
* UsersValidator : permet de générer un formulaire
* validation.yml : définit les règles de validation à respecter
![](https://image.ibb.co/cbWD96/validation.png)


