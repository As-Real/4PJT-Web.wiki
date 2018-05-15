# Routes de l'API

## Users

Prefixe de la route : /api/users

### GET /api/users

#### Retourne la liste complète des utilisateurs

Paramètres : Aucun

Exemple :

```
[
    {
        "id": 1,
        "name": "admin",
        "username": "admin",
        "password": "admin"
    },
    {
        "id": 2,
        "name": "aaa",
        "username": "aaa",
        "password": "aaaa"
    }
]

```


### GET /api/users/:id

#### Retourne l'utilisateur avec l'id demandé

Paramètres : 

- id en params

Exemple :

```
[
    {
        "id": 1,
        "name": "admin",
        "username": "admin",
        "password": "admin"
    }
]

```



### POST /api/users/

#### Ajoute un utilisateur

Paramètres : 

- name en body
- username en body
- password en body

Retourne un code 400 si erreur de paramètres

Retourne un code 201 en cas de réussite

### DELETE /api/users/:id

#### Supprime un utilisateur (via son id)

Paramètres : 

- id en params

Retourne un code 400 si erreur de paramètres

Retourne un code 200 en cas de réussite


### PUT /api/users/:id

#### Met à jour les informations d'un utilisateur (via son id)

Paramètres : 

- id en params
- name en body
- username en body
- password en body

Retourne un code 400 si erreur de paramètres

Retourne un code 200 en cas de réussite

### POST /api/users/auth

#### Utilisé pour l'authentification. Vérifie que la combinaison login/password est correcte

Paramètres : 

- username en body
- password en body

Retourne un code 401 si l'authentification échoue

Retourne un code 200 si l'authentification réussit



## Files & directories