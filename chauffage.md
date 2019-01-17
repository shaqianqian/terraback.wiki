<a name="top"></a>
<a href="#getAll">1. recuperer la configuration en mode programmable du chauffage</a><br>
<a href="#add">2. ajouter une ligne de configuration pour le chauffage(pas important)</a><br>
<a href="#UpdateAll">3. modifier toute la configuration du chauffage</a><br>
<a href="#UpdateTouteLannee">4. modifier toute la configuration du chauffage pour toute l'annee</a><br>
<a href="#getEtatChauffage">5. recuperer l'etats et le facon d'etre controle de chauffage</a><br>
<a href="#changeControleInterrupteur">6. changer la facon de controler le chauffage(manuel ou programmable)</a><br>
<a href="#changeEtatInterrupteurManuellement">7. change l'etat du chauffage quand il est controle manuellement</a><br>

<a name="getAll"></a>
#### URL  
/terrarium/chauffage/getAll  
#### Utilisation
recuperer la configuration en mode programmable du chauffage
#### Type de request
get
#### Parametre de request
null
#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 30,
            "moisDebut": 11,
            "moisFin": 12,
            "heureDebut": 15,
            "heureFin": 20,
            "min": 30,
            "max": 40
        },
        {
            "id": 29,
            "moisDebut": 1,
            "moisFin": 3,
            "heureDebut": 5,
            "heureFin": 10,
            "min": 30,
            "max": 40
        },
        {
            "id": 28,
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
<a href="#top">comme back to catalogue</a><br>

<a name="add"></a>

#### URL  
/terrarium/chauffage/add   
#### Utilisation
ajouter une ligne de configuration pour le chauffage(pas important)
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
            <th>Chauffage</th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de chauffage</th>
            <th> 

``` json

{
   "max":46,
   "min":42,
   "moisDebut":4,
   "moisFin":12,
   "heureDebut":5,
   "heureFin":20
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
        "id": 35,
        "moisDebut": 11,
        "moisFin": 12,
        "heureDebut": 10,
        "heureFin": 20,
        "min": 30,
        "max": 40
    }
}
``` 
<a href="#top">comme back to catalogue</a><br>

<a name="updateAll"></a>

#### URL  
/terrarium/chauffage/UpdateAll
#### Utilisation
modifier toute la configuration du chauffage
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

<a href="#top">comme back to catalogue</a><br>

<a name="UpdateTouteLannee"></a>

#### URL  
/terrarium/chauffage/UpdateTouteLannee

modifier toute la configuration du chauffage pour toute l'annee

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
            <th> List "Chauffage" </th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de chauffage</th>
            <th>

``` json
 [
  {"max":46,
      "min":42,
      "heureDebut":5,
      "heureFin":20
  },
 {"max":35,
      "min":30,
      "heureDebut":21,
      "heureFin":23
		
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
            "id": 13,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 21,
            "heureFin": 23,
            "min": 30,
            "max": 35
        },
        {
            "id": 12,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 5,
            "heureFin": 20,
            "min": 42,
            "max": 46
        }
    ]
}
``` 
<a href="#top">comme back to catalogue</a><br>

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
<a href="#top">comme back to catalogue</a><br>

<a name="changeControleInterrupteur"></a>

#### URL  
/terrarium/chauffage/changeControleInterrupteur
#### Utilisation
changer la facon de controler le chauffage(manuel ou programmable)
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
<a href="#top">comme back to catalogue</a><br>

<a name="changeEtatInterrupteurManuellement"></a>

#### URL  
/terrarium/chauffage/changeEtatInterrupteurManuellement
#### Utilisation
change l'etat du chauffage quand il est controle manuellement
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
        "etat": false,
        "prog": false
    }
}
``` 
<a href="#top">comme back to catalogue</a><br>