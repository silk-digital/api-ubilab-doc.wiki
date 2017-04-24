# Comment utiliser les INR

**Tip:** toutes les URLs sont disponibles sur l'APIDOC à l'adresse suivante: [https://beta-secure-lab.ubilab.io/apidocs](https://beta-secure-lab.ubilab.io/apidocs).

## Étape 1 : Envoyer des messages INR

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

## Étape 2 : Tester l'envoie des push INR

Veuillez vous connecter sur l'instance Ubilab de votre choix (Celle correspondant à votre Token). 
Créez un IDE avec un login / mdp mais surtout avec un code informatique unique, c'est à l'aide du code informatique que vous enverrez dans le webservice que nous allons pouvoir retrouver la personne dans Ubilab. 

### Pour notre exemple nous créons un IDE test nommé : 

**Prénom** : John

**Nom** : Doe

**Code Informatique** : code_info_1

**Mobile** : 0633671086

**Email** : test@silk-digital.com

### Se connecter sur l'application mobile Ubilab (ou l'application mobile personnalisé de votre laboratoire)
Une fois John Doe crée il suffit de d'utiliser les login / mdp pour se logger sur l'application mobile. 
Ensuite n'hésitez pas à aller dans le menu latéral et de cliquer sur INR.
Sur IOS c'est à ce moment la qu'il faut accepter l'activation du PUSH.

Une fois que vous avez accepté  l'activation il suffira d'envoyer des PUSH Inr (CF méthode 2) et vous verrez chaque INR générer un message PUSH sur le téléphone. 



