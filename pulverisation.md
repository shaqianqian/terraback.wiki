<a name="top"></a>
<a href="#getConfiguration">1. recuperer la configuration de pulverisation</a><br>
<a href="#configurermodehoraire">2. configurer la pulverisation en mode horaire</a><br>
<a href="#ajouteuneheuremodehygrometrie">3. ajouter un nouvelle heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)</a><br>
<a href="#deleteHeureModeHoraire">4.  supprime un heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)</a><br>
<a href="#changeControleInterrupteur">5. changer le facon de controler le chauffage(manuellement ou programmablement)</a><br>
<a href="#changeEtatInterrupteurManuellement">6. change l'etat de chauffage quand il est controle manuellement</a><br>

<a name="getConfiguration"></a>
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

<a name="configurermodehoraire"></a>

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
            "duree": 5,
            "heure": 8
        },
        {
           
            "duree": 3,
            "heure": 20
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
                "id": 4,
                "heure": 8,
                "duree": 5
            },
            {
                "id": 5,
                "heure": 20,
                "duree": 3
            }
        ],
        "taux_hygrometrie_min": 0,
        "taux_hygrometrie_max": 0
    }
}
``` 
<a name="ajouteuneheuremodehygrometrie"></a>

#### URL  
/terrarium/pulverisation/addHeureModeHoraire
#### Utilisation
ajouter un nouvelle heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)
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
            <th> duree et heure </th>
            <th>key:value</th>
            <th>oui</th>
            <th>une heure en configuration</th>
            <th>
            "duree":1,
            "heure":6
           </th>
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
                "id": 4,
                "heure": 8,
                "duree": 5
            },
            {
                "id": 5,
                "heure": 20,
                "duree": 3
            },
            {
                "id": 6,
                "heure": 1,
                "duree": 6
            }
        ],
        "taux_hygrometrie_min": 0,
        "taux_hygrometrie_max": 0
    }
}
``` 

<a name="deleteHeureModeHoraire"></a>

#### URL  
/terrarium/pulverisation/deleteHeureModeHoraire
#### Utilisation
recuperer l'etats et le facon d'etre controle de chauffage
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
            <th> duree et heure </th>
            <th>key:value</th>
            <th>oui</th>
            <th>une heure en configuration</th>
            <th>
            "heure":1
           </th>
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
                "id": 4,
                "heure": 8,
                "duree": 5
            },
            {
                "id": 5,
                "heure": 20,
                "duree": 3
            }
        ],
        "taux_hygrometrie_min": 0,
        "taux_hygrometrie_max": 0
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