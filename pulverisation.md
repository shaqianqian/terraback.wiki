<a name="top"></a>
<a href="#getAll">1. recuperer la configuration de pulverisation</a><br>
<a href="#add">2. configurer la pulverisation en mode horaire</a><br>
<a href="#UpdateAll">3. modifier tous les parametres de chauffage</a><br>
<a href="#getEtatChauffage">4. recuperer l'etats et le facon d'etre controle de chauffage</a><br>
<a href="#changeControleInterrupteur">5. changer le facon de controler le chauffage(manuellement ou programmablement)</a><br>
<a href="#changeEtatInterrupteurManuellement">6. change l'etat de chauffage quand il est controle manuellement</a><br>

<a name="getAll"></a>
#### URL  
/terrarium/pulverisation/getConfiguration
#### Utilisation
recuperer la configuration de pulverisation
#### Type de request
get
#### Parametre de request
null
#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 1,
        "moisDebut": 1,
        "moisFin": 6,
        "mode": "hygrometrie",
        "duree_hygrometrie": 4,
        "pulverisationheure": [
            {
                "id": 7,
                "heure": 23,
                "duree": 4
            }
        ],
        "taux_hygrometrie_min": 97,
        "taux_hygrometrie_max": 0
    }
}
``` 

<a name="add"></a>

#### URL  
/terrarium/pulverisation/configureModeHoraire   
#### Utilisation
configurer la pulverisation en mode horaire
#### Type de request
post
#### Parametre de request

<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>Pulverisation</th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de pulverisation</th>
            <th> 

``` json

{
    "pulverisationheure": [
        {
            "moisDebut": 1,
            "moisFin": 6,
            "heureDebut": 2,
            "heureFin": 10
        },
        {
            "moisDebut": 1,
            "moisFin": 6,
            "heureDebut": 12,
            "heureFin": 20
        }
    ],
   "moisDebut":1,
   "moisFin":10
}
``` 
</tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 1,
        "moisDebut": 1,
        "moisFin": 10,
        "mode": "",
        "duree_hygrometrie": 0,
        "pulverisationheure": [
            {
                "id": 1,
                "heure": 0,
                "duree": 0
            },
            {
                "id": 2,
                "heure": 0,
                "duree": 0
            }
        ],
        "taux_hygrometrie_min": 0,
        "taux_hygrometrie_max": 0
    }
}
``` 
<a name="updateAll"></a>

#### URL  
/terrarium/chauffage/UpdateAll
#### Utilisation
modifier tous les parametres de chauffage
#### Type de request
get
#### Parametre de request

<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th> List "Chauffage" </th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de chauffage</th>
            <th>

``` json
 [
  {"max":46,
      "min":42,
      "moisDebut":4,
      "moisFin":12,
      "heureDebut":5,
      "heureFin":20
  },{"max":40,
      "min":30,
      "moisDebut":1,
      "moisFin":3,
      "heureDebut":5,
      "heureFin":10},
 {"max":40,
      "min":30,
      "moisDebut":11,
      "moisFin":12,
      "heureDebut":15,
      "heureFin":20
		
 }
]
``` 
</th></tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 38,
            "moisDebut": 11,
            "moisFin": 12,
            "heureDebut": 15,
            "heureFin": 20,
            "min": 30,
            "max": 40
        },
        {
            "id": 37,
            "moisDebut": 1,
            "moisFin": 3,
            "heureDebut": 5,
            "heureFin": 10,
            "min": 30,
            "max": 40
        },
        {
            "id": 36,
            "moisDebut": 4,
            "moisFin": 12,
            "heureDebut": 5,
            "heureFin": 20,
            "min": 42,
            "max": 46
        }
    ]
}
``` 

<a name="getEtatChauffage"></a>

#### URL  
/terrarium/chauffage/getEtatChauffage
#### Utilisation
recuperer l'etats et le facon d'etre controle de chauffage
#### Type de request
get
#### Parametre de request
null
#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 2,
        "type": "chauffage",
        "etat": true,
        "prog": false
    }
}
``` 

<a name="changeControleInterrupteur"></a>

#### URL  
/terrarium/chauffage/changeControleInterrupteur
#### Utilisation
changer le facon de controler le chauffage(manuellement ou programmablement)
#### Type de request
get
#### Parametre de request
<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>isProg</th>
            <th>boolean</th>
            <th>oui</th>
            <th>Le facon de controller le chauffage, manuellement ou programmblement</th>
            <th>true</th>
        </tr>
  
</table>


#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 2,
        "type": "chauffage",
        "etat": true,
        "prog": false
    }
}
``` 

<a name="changeEtatInterrupteurManuellement"></a>

#### URL  
/terrarium/chauffage/changeEtatInterrupteurManuellement
#### Utilisation
change l'etat de chauffage quand il est controle manuellement
#### Type de request
get
#### Parametre de request
<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>etat</th>
            <th>boolean</th>
            <th>oui</th>
            <th>l'etat de chauffage quand il est controle manuellement</th>
            <th>true</th>
        </tr>
  
</table>


#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 2,
        "type": "chauffage",
        "etat": false,
        "prog": false
    }
}
``` 