# Comment utiliser les INR

**Tip:** toutes les URLs sont disponibles sur l'APIDOC à l'adresse suivante: [https://beta-secure-lab.ubilab.io/apidocs](https://beta-secure-lab.ubilab.io/apidocs).

## Étape 1
Avant toute chose, il faut être connecté à Ubilab pour pouvoir utiliser les services des INR (Sauf pour poster une INR où il faudra utiliser un token). Pour pouvoir tester correctement, il faut s'assurer d'avoir créer un utilisateur Ubilab, avoir remplis le code informatique, et s'assurer que lorsqu'on poste une INR (voir ci dessous), les infos de cet utilisateur soient correct.

Il faut commencer par créer un token qui sera utilisé pour pouvoir poster une INR.

URL pour créer un token (requête POST)



```shell
https://beta-secure-lab.ubilab.io/access/token
```
Il est possible de créer autant de tokens souhaité.
Pour lister les tokens, l'url est la suivante (requête GET):
```shell
https://beta-secure-lab.ubilab.io/access/laboratory/tokens/1/10
```
Pour invalider un token (requête DELETE) :

```shell
https://beta-secure-lab.ubilab.io/access/token/[token]
```
## Étape 2 : Envoyer des messages INR

Il est maintenant possible de poster une INR en utilisante le token dans l'URL. Pour ça, il suffit de faire une requête POST sur l'adresse suivante:

```shell
https://beta-secure-lab.ubilab.io/input/message/[token]/[id du laboratoire]
```
Le body de la requête doit contenir un JSON avec toutes les informations demandées.
Ci-dessous, un exemple du JSON à mettre dans le body de la requête

```JSON
{
  "msg_type": "inr_simple",
  "correspondent": {
    "idCorrespondent": "codeInformatique",
    "profil": "ide",
    "firstName": "John",
    "lastName": "Doe",
    "mobile": "0677777777",
    "email": "test@test.com" //optionnel
  },
  "patient": {
    "idPatient": "-1",
    "firstName": "Patient",
    "lastName": "lastName",
    "birthdayDate": "06-02-1955",
    "socialSecurityId": "123434564758" //optionnel
  },
  "result": {
    "idResult": "idresultat",
    "dateOfResult": 1487775692,
    "msg_type": "inr_simple",
    "msg_raw": "message INR"
  }
}
```

Maintenant que l'INR est créée, il est possible de la lister, (ainsi que toutes les INR du laboratoire

La requête (GET)

```shell
https://beta-secure-lab.ubilab.io/result/next/0/20
```

# Étape 3 : Tester l'envoi des push INR