<a name="top"></a>
<a href="#getMode">1. Recuperer la facon de controler la pulverisation</a><br>
<a href="#getConfigurationHoraire">2. Recuperer la configuration en mode horaire pour pulverisation</a><br>
<a href="#getConfigurationHygrometrie">3. Recuperer la configuration en mode hygrometrie pour pulverisation</a><br>
<a href="#configurermodehoraire">4. configurer la pulverisation en mode horaire</a><br>
<a href="#configureModeHygrometrie">5.configurer la pulverisation en mode hygrometrie</a><br>
<a href="#deleteHeureModeHoraire">4.  supprime un heure(le temps ou on lance la hygrometrie) de configuration(mode horaire)</a><br>
<a href="#configurermodehorairetouteannee">5. configurer la pulverisation en mode horaire pour toute l'annee</a><br>
<a href="#changeMode">6.changer la mode de controle en pulverisation</a><br>

<a name="getMode"></a>
#### URL  
/terrarium/pulverisation/getMode
#### Utilisation
recuperer la facon de controler la pulverisation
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
        "mode": "horaire"
    }
}
``` 
<a name="getConfigurationHoraire"></a>
#### URL  
/terrarium/pulverisation/getConfigurationHoraire
#### Utilisation
Recuperer la configuration en mode horaire pour pulverisation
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
            "id": 40,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 83,
                    "heure": 17,
                    "duree": 17
                },
                {
                    "id": 82,
                    "heure": 16,
                    "duree": 11
                },
                {
                    "id": 81,
                    "heure": 15,
                    "duree": 8
                },
                {
                    "id": 80,
                    "heure": 7,
                    "duree": 6
                },
                {
                    "id": 79,
                    "heure": 5,
                    "duree": 5
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        }
    ]
}
``` 

<a name="getConfigurationHygrometrie"></a>
#### URL  
/terrarium/pulverisation/getConfigurationHygrometrie
#### Utilisation
Recuperer la configuration en mode hygrometrie pour pulverisation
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
            "id": 28,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 1,
            "heureFin": 9,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": [],
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 27,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": [],
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 26,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 21,
            "heureFin": 23,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": [],
            "taux_hygrometrie_min": 50,
            "taux_hygrometrie_max": 90
        }
    ]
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
            <th>Configuration</th>
            <th>List[Json]</th>
            <th>oui</th>
            <th>Object de pulverisation</th>
            <th> 

``` json

[
        {
            "moisDebut": 1,
            "moisFin": 5,
            "pulverisationheure": [
                {
                  
                    "heure":22,
                    "duree": 5
                },
                {
                    "heure": 23,
                    "duree": 6
                }, 
                {
                    "heure": 10,
                    "duree": 6
                }, 
                {
                    "heure": 15,
                    "duree": 8
                }, 
                {
                    "heure": 16,
                    "duree": 11
                }
                , 
                {
                    "heure": 17,
                    "duree": 17
                }
            ]
       
        },
          {
            "moisDebut": 6,
            "moisFin": 9,
            "pulverisationheure": [
                {
                  
                    "heure": 1,
                    "duree": 1
                },
                {
                    "heure": 3,
                    "duree": 3
                }
                ,
                {
                    "heure": 7,
                    "duree": 3
                }
            ]
       
        }
        
        
        
        
        ]
``` 
</tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 42,
            "moisDebut": 6,
            "moisFin": 9,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 90,
                    "heure": 1,
                    "duree": 1
                },
                {
                    "id": 91,
                    "heure": 3,
                    "duree": 3
                },
                {
                    "id": 92,
                    "heure": 7,
                    "duree": 3
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        },
        {
            "id": 41,
            "moisDebut": 1,
            "moisFin": 5,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 84,
                    "heure": 22,
                    "duree": 5
                },
                {
                    "id": 85,
                    "heure": 23,
                    "duree": 6
                },
                {
                    "id": 86,
                    "heure": 10,
                    "duree": 6
                },
                {
                    "id": 87,
                    "heure": 15,
                    "duree": 8
                },
                {
                    "id": 88,
                    "heure": 16,
                    "duree": 11
                },
                {
                    "id": 89,
                    "heure": 17,
                    "duree": 17
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        }
    ]
}
``` 
<a name="configureModeHygrometrie"></a>

#### URL  
/terrarium/pulverisation/configureModeHygrometrie
#### Utilisation
configurer la pulverisation en mode hygrometrie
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
            <th>configuration</th>
            <th>List[json]</th>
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
            <th>key:int</th>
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
            <th>key:string</th>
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