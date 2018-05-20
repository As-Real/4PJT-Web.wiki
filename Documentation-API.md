# Authentification

L'authentification se fait via passport avec une stratégie Basic.

Il n'y a aucune notion de session au niveau de l'API, c'est à chaque Front (web & mobile) de simuler une session, en gardant en mémoire les informations de l'utilisateur

Chaque requête doit être signée en Basic, deux possibilités :
 + Soit l'outil utilisé pour requêter gère le basic, il faut alors fournir l'username et le password d'un utilisateur
 + Soit vous devez le faire à la main, il faut alors signer la requête dans le header
(pour rappel, il faut mettre `"Basic :" + ((username+password) convertis en base64)` exemple : `Basic YWRtaW46YWRtaW4=` dans le header "Authorization")

Pour faire une session dans un front, requêtez /api/users/auth, si vous recevez une 200 gardez `"Basic :" + ((username+password) convertis en base64)` en mémoire et envoyez le à chaque requête

# Routes de l'API

## Utilisateurs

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

Retourne l'id de l'utilisateur si l'authentification réussit



## Fichiers

Prefixe de la route : /api/files

Note : Toutes les routes de dossier/fichier ont un comportement commun : 

Le dossier de stockage de chaque utilisateur est un dossier ayant pour nom son id, à la racine précisée dans `/config/default.json`  

Lorsqu'il faut chercher un fichier/dossier, le chemin sera construit

+ configPath (chemin racine contenu dans  le fichier de config `/config/default.json` sous la clé `storage.path`)

+ id de l'utilisateur (id correspondant à l'utilisateur qui effectue la requête, pour l'instant sous le parametre id de la requête)

+ path (chemin fourni en paramètre de la requête) 


Exemple :

+ configPath = `E:/Cours/4PJT/Test`

+ id = `1`

+ path = `/dossier/sousdossier`

On aura 

`E:/Cours/4PJT/Test/1/dossier/sousdossier`



### GET /api/files/list

#### Retourne la liste des fichiers/dossiers au sein d'un dossier demandé

Paramètres : 

- id en query : Correspond à l'id de l'utilisateur en base de données
- path en query : Chemin relatif (`/` étant la racine du dossier privé de l'utilisateur) du dossier à explorer. **/!\  Doit donc être le chemin d'un dossier**


##### NOTE : Echapper les  `/` en `%2F`

Exemple : `localhost:3000/api/files/list?id=1&path=%2Fsub%2F`


Exemple :

```
[
    {
        "name": "Git schema.vsdx",
        "path": "/sub/Git schema.vsdx",
        "type": "unknown"
    },
    {
        "name": "Planning des Sprint.docx",
        "path": "/sub/Planning des Sprint.docx",
        "type": "txt"
    },
    {
        "name": "Rapport du Kickoff.docx",
        "path": "/sub/Rapport du Kickoff.docx",
        "type": "txt"
    },
    {
        "name": "Routing.vsdx",
        "path": "/sub/Routing.vsdx",
        "type": "unknown"
    },
    {
        "name": "sub",
        "path": "/sub/sub",
        "type": "folder"
    },
    {
        "name": "Tâches.docx",
        "path": "/sub/Tâches.docx",
        "type": "txt"
    }
]
```


### POST /api/files/rename

#### Renomme ou déplace un fichier donné
 

Renomme le dossier si le path est le même et le nom de fichier différent

Déplace le fichier si le path est différent et le nom de fichier est le même

Renomme et déplace le fichier si le path et le nom sont différents

Paramètres : 

- id en body: Correspond à l'id de l'utilisateur en base de données
- path en body : Chemin actuel et nom du fichier à modifier *avec le nom du fichier*
- newPath en body : Nouveau chemin du fichier *avec le nom du fichier*

Exemple de body de la requête POST : 
```
{
	"id" : "1",
	"path" : "/sub/file.json",
	"newPath" : "/sub/newNameFile.json"
}
```

##### NOTE : Pas besoin d'échapper les  `/` en `%2F`

Retourne un code 400 si erreur de paramètres

Retourne un code 200 en cas de réussite


*Peut être utilisé pour renommer ou déplacer un dossier, mais avec precaution quand aux noms et paths*


### POST ou GET /api/files/download

#### Permet de télécharger un fichier demandé

Paramètres : 

##### GET
- id en query : Correspond à l'id de l'utilisateur en base de données
- path en query : Chemin relatif (`/` étant la racine du dossier privé de l'utilisateur) du dossier à explorer, *avec le nom du fichier*, 

Echapper les  `/` en `%2F`

Exemple : `localhost:3000/api/files/download?id=1&path=%2Fsub%2Fdocument.txt`

##### POST
- id en body: Correspond à l'id de l'utilisateur en base de données
- path en body : Chemin relatif (`/` étant la racine du dossier privé de l'utilisateur) du dossier à explorer, *avec le nom du fichier*

Pas besoin d'échapper les  `/` en `%2F`

Exemple de body de la requête POST : 
```
{
	"id" : "1",
	"path" : "/sub/document.txt"
}
```


Retourne un fichier du type demandé


### POST/api/files/upload

#### Permet d'upload un fichier fourni

Paramètres : 

- id en body : Correspond à l'id de l'utilisateur en base de données
- path en body: Chemin relatif (`/` étant la racine du dossier privé de l'utilisateur) du dossier à explorer, *sans le nom du fichier*
- incoming en body/file : Fichier à envoyer. Note : Cela peut être géré différemment selon l'outil qui envoie la requête. Peut être réalisé avec une requête en `multipart/form-data`

Exemple de body de la requête POST : 
```
{
	"id" : "1",
	"path" : "/sub/",
}
```

## Dossiers

Prefixe de la route : /api/folders

### POST/api/folders/add

#### Crée un dossier

Paramètres : 

- id en body: Correspond à l'id de l'utilisateur en base de données
- path en body: Chemin relatif (`/` étant la racine du dossier privé de l'utilisateur) dans lequel va être crée le dossier *sans le nom du dossier à créer*
- folderName en body: Nom du dossier

Retourne un code 400 si erreur de paramètres

Retourne un code 201 (Created) en cas de réussite

