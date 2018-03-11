## Comment s'authentifier ?

**POST**

DEV URI : http://localhost:3001/app_dev.php/login_check

PROD URI : http://10.1.4.21:3001/app_dev.php/login_check

PARAMETERS : 
* _username : email de l'utilisateur
* _password : password de l'utilisateur

RESPONSE : 

{token: %TOKEN ID%}

## Utilisateur par défault : 

* _username = test@test.fr
* _password = p@ssword

## Mot de passe oublié

/resetpassword/{email}

Envoie le nouveau password par mail.