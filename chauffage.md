<a name="top"></a>
<a href="#getAll">1. recuperer tous les parametres de chauffage</a><br>
<a href="#add">2. ajouter une ligne de parametre au chauffage</a><br>
<a href="#UpdateAll">3. modifier tous les parametres de chauffage</a><br>
<a href="#UpdateTouteLannee">4. modifier tous les parametres de chauffage pour toute annee</a><br>
<a href="#getEtatChauffage">5. recuperer l'etats et le facon d'etre controle de chauffage</a><br>
<a href="#changeControleInterrupteur">6. changer le facon de controler le chauffage(manuellement ou programmablement)</a><br>
<a href="#changeEtatInterrupteurManuellement">7. change l'etat de chauffage quand il est controle manuellement</a><br>

<a name="getAll"></a>
#### URL  
/terrarium/chauffage/getAll  
#### Utilisation
recuperer tous les parametres de chauffage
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

<a name="add"></a>

#### URL  
/terrarium/chauffage/add   
#### Utilisation
ajouter une ligne de parametre au chauffage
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
<a name="updateAll"></a>

#### URL  
/terrarium/chauffage/UpdateAll
#### Utilisation
modifier tous les parametres de chauffage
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

<a name="UpdateTouteLannee"></a>

#### URL  
/terrarium/chauffage/UpdateTouteLannee

modifier tous les parametres de toute l'annee de chauffage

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
            <th>max</th>
            <th>key:double</th>
            <th>oui</th>
            <th>le max de temperature</th>
            <th>"max":40</th>
 </tr><tr>
           <th>min</th>
            <th>key:double</th>
            <th>oui</th>
            <th>le min de temperature</th>
            <th>"min":30</th>
</tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 5,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 0,
            "heureFin": 23,
            "min": 32,
            "max": 45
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