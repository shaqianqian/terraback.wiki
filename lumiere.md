<a name="top"></a>
<a href="#getAll">1. recuperer tous les parametres de lumiere</a><br>
<a href="#add">2. ajouter une ligne de parametre au lumiere</a><br>
<a href="#UpdateAll">3. modifier tous les parametres de lumiere</a><br>
<a href="#UpdateTouteLannee">4. modifier tous les parametres de lumiere de toute lannee</a><br>
<a href="#getEtatLumiere">5. recuperer l'etats et le facon d'etre controle de lumiere</a><br>
<a href="#changeControleInterrupteur">6. changer le facon de controler le lumiere(manuellement ou programmablement)</a><br>
<a href="#changeEtatInterrupteurManuellement">7. change l'etat de lumiere quand il est controle manuellement</a><br>

<a name="getAll"></a>
#### URL  
/terrarium/lumiere/getAll  
#### Utilisation
recuperer tous les parametres de lumiere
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
            "id": 1,
            "moisDebut": 5,
            "moisFin": 6,
            "heureDebut": 6,
            "heureFin": 9
        },
        {
            "id": 2,
            "moisDebut": 10,
            "moisFin": 12,
            "heureDebut": 6,
            "heureFin": 9
        },
        {
            "id": 3,
            "moisDebut": 10,
            "moisFin": 12,
            "heureDebut": 16,
            "heureFin": 20
        }
    ]
}
``` 

<a name="add"></a>

#### URL  
/terrarium/lumiere/add   
#### Utilisation
ajouter une ligne de parametre au lumiere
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
            <th>Lumiere</th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de lumiere</th>
            <th> 

``` json

{ "moisDebut":10,
      "moisFin":12,
      "heureDebut":21,
      "heureFin":23}
	
``` 
</tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 4,
        "moisDebut": 10,
        "moisFin": 12,
        "heureDebut": 21,
        "heureFin": 23
    }
}
``` 
<a name="updateAll"></a>

#### URL  
/terrarium/lumiere/UpdateAll
#### Utilisation
modifier tous les parametres de lumiere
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
            <th> List "Lumiere" </th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de lumiere</th>
            <th>

``` json
 	[{ "moisDebut":10,
      "moisFin":12,
      "heureDebut":21,
      "heureFin":23
		
	},
	{ "moisDebut":10,
      "moisFin":12,
      "heureDebut":5,
      "heureFin":7
		
	},
	{ "moisDebut":6,
      "moisFin":9,
      "heureDebut":5,
      "heureFin":6
		
	},
	{ "moisDebut":6,
      "moisFin":9,
      "heureDebut":7,
      "heureFin":15
		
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
            "id": 8,
            "moisDebut": 6,
            "moisFin": 9,
            "heureDebut": 7,
            "heureFin": 15
        },
        {
            "id": 7,
            "moisDebut": 6,
            "moisFin": 9,
            "heureDebut": 5,
            "heureFin": 6
        },
        {
            "id": 6,
            "moisDebut": 10,
            "moisFin": 12,
            "heureDebut": 5,
            "heureFin": 7
        },
        {
            "id": 5,
            "moisDebut": 10,
            "moisFin": 12,
            "heureDebut": 21,
            "heureFin": 23
        }
    ]
}
``` 

<a name="UpdateTouteLannee"></a>

#### URL  
/terrarium/lumiere/UpdateTouteLannee

modifier tous les parametres de toute l'annee de la lumiere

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
            <th>List<Lumiere></th>
            <th>List<Lumiere></th>
            <th>oui</th>
            <th>le max de temperature</th>
            <th> [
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
    ]</th>
 </tr>
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 22,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 12,
            "heureFin": 20
        },
        {
            "id": 21,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 2,
            "heureFin": 10
        }
    ]
}
``` 

<a name="getEtatLumiere"></a>

#### URL  
/terrarium/lumiere/getEtatLumiere
#### Utilisation
recuperer l'etats et le facon d'etre controle de lumiere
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
        "type": "lumiere",
        "etat": false,
        "prog": false
    }
}
``` 

<a name="changeControleInterrupteur"></a>

#### URL  
/terrarium/lumiere/changeControleInterrupteur
#### Utilisation
changer le facon de controler le lumiere(manuellement ou programmablement)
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
            <th>key:boolean</th>
            <th>oui</th>
            <th>Le facon de controller le lumiere, manuellement ou programmblement</th>
            <th>"isProg":true</th>
        </tr>
  
</table>


#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 2,
        "type": "lumiere",
        "etat": true,
        "prog": false
    }
}
``` 

<a name="changeEtatInterrupteurManuellement"></a>

#### URL  
/terrarium/lumiere/changeEtatInterrupteurManuellement
#### Utilisation
change l'etat de lumiere quand il est controle manuellement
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
            <th>key:boolean</th>
            <th>oui</th>
            <th>l'etat de lumiere quand il est controle manuellement</th>
            <th>"etat":true</th>
        </tr>
  
</table>


#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 2,
        "type": "lumiere",
        "etat": false,
        "prog": false
    }
}
``` 