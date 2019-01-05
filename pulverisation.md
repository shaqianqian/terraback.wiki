<a name="top"></a>
<a href="#getConfiguration">1. recuperer la configuration de pulverisation</a><br>
<a href="#configurermodehoraire">2. configurer la pulverisation en mode horaire</a><br>
<a href="#ajouteuneheuremodehygrometrie">3. ajouter un nouvelle heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)</a><br>
<a href="#deleteHeureModeHoraire">4.  supprime un heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)</a><br>
<a href="#configurermodehorairetouteannee">5. configurer la pulverisation en mode horaire pour toute l'annee</a><br>
<a href="#changeMode">6.changer la mode de controle en pulverisation</a><br>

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
            <th>key:int</th>
            <th>oui</th>
            <th>une duree en configuration</th>
            <th>
            "duree":1,
           </th>
</tr>       <tr>
            <th>heure </th>
            <th>key:int</th>
            <th>oui</th>
            <th>une heure en configuration</th>
            <th>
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

<a name="configurermodehorairetouteannee"></a>

#### URL  
/terrarium/chauffage/UpdateTouteLanneeModeHoraire
#### Utilisation
configurer le pulverisation en mode horaire pour toute l'annee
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
            <th>List《pulverisationheure》</th>
            <th>List</th>
            <th>oui</th>
            <th>les listes de heures pour configurer le pulverisation en mode horaire</th>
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
    "data": {
        "id": 1,
        "moisDebut": 1,
        "moisFin": 12,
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

<a name="changeMode"></a>

#### URL  
/terrarium/pulverisation/changeMode
changer la mode de controle en pulverisation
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
            <th>nom de mode</th>
            <th>key:value</th>
            <th>oui</th>
            <th> la mode de controle en pulverisation</th>
            <th>"mode":"horaire"</th>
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
        "moisFin": 12,
        "mode": "horaire",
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