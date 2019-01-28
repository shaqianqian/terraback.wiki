<a name="top"></a>
<a href="#getMode">1. Recuperer la facon de controler la pulverisation</a><br>
<a href="#changeMode">2. Changer la mode de controle en pulverisation</a><br>
<a href="#getAll">3. Recuperer tous les configuration pour pulverisation selon le mode courant</a><br>
<a href="#UpdateAll">4.configuer la pulverisation selon le mode courant</a><br>
<a href="#getConfigurationHoraire">5. Recuperer la configuration en mode horaire pour pulverisation</a><br>
<a href="#getConfigurationHygrometrie">6. Recuperer la configuration en mode hygrometrie pour pulverisation</a><br>
<a href="#configurermodehoraire">7. configurer la pulverisation en mode horaire</a><br>
<a href="#configureModeHygrometrie">8. configurer la pulverisation en mode hygrometrie</a><br>
<a href="#configureModeHoraireTouteAnnee">9. configurer la pulverisation en mode horaire pour toute l'annee</a><br>
<a href="#configureModeHygrometrieTouteAnnee">10. configurer la pulverisation en mode hygrometrie pour toute l'annee</a><br>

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


<a name="changeMode"></a>

#### URL  
/terrarium/pulverisation/changeMode

#### Utilisation
changer la mode de controle en pulverisation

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
            <th>Mode</th>
            <th>name:valeur</th>
            <th>oui</th>
            <th>Mode de pulverisation</th>
            <th> hygrometrie ou horaire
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
        "mode": "hygrometrie"
    }
}

``` 
<a href="#top">comme back to catalogue</a><br>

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
            "id": 48,
            "moisDebut": 1,
            "moisFin": 5,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 98,
                    "heure": 17,
                    "duree": 17
                },
                {
                    "id": 97,
                    "heure": 16,
                    "duree": 11
                },
                {
                    "id": 96,
                    "heure": 15,
                    "duree": 8
                },
                {
                    "id": 95,
                    "heure": 10,
                    "duree": 6
                },
                {
                    "id": 94,
                    "heure": 23,
                    "duree": 6
                },
                {
                    "id": 93,
                    "heure": 22,
                    "duree": 5
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        },
        {
            "id": 49,
            "moisDebut": 6,
            "moisFin": 9,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 101,
                    "heure": 7,
                    "duree": 3
                },
                {
                    "id": 100,
                    "heure": 3,
                    "duree": 3
                },
                {
                    "id": 99,
                    "heure": 1,
                    "duree": 1
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        }
    ]
}
``` 

<a href="#top">comme back to catalogue</a><br>

<a name="getAll"></a>
#### URL  
/terrarium/pulverisation/getAll
#### Utilisation
Recuperer tous les  configurations pour pulverisation selon son mode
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
            "id": 48,
            "moisDebut": 1,
            "moisFin": 5,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 98,
                    "heure": 17,
                    "duree": 17
                },
                {
                    "id": 97,
                    "heure": 16,
                    "duree": 11
                },
                {
                    "id": 96,
                    "heure": 15,
                    "duree": 8
                },
                {
                    "id": 95,
                    "heure": 10,
                    "duree": 6
                },
                {
                    "id": 94,
                    "heure": 23,
                    "duree": 6
                },
                {
                    "id": 93,
                    "heure": 22,
                    "duree": 5
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        },
        {
            "id": 49,
            "moisDebut": 6,
            "moisFin": 9,
            "heureDebut": 0,
            "heureFin": 0,
            "mode": "horaire",
            "duree_hygrometrie": 0,
            "pulverisationheure": [
                {
                    "id": 101,
                    "heure": 7,
                    "duree": 3
                },
                {
                    "id": 100,
                    "heure": 3,
                    "duree": 3
                },
                {
                    "id": 99,
                    "heure": 1,
                    "duree": 1
                }
            ],
            "taux_hygrometrie_min": 0,
            "taux_hygrometrie_max": 0
        }
    ]
}

``` 

<a href="#top">comme back to catalogue</a><br>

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
<a href="#top">comme back to catalogue</a><br>

<a name="UpdateAll"></a>

#### URL  
/terrarium/pulverisation/UpdateAll 
#### Utilisation
configurer la pulverisation selon le mode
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
            <th>Configuration en mode horaire</th>
            <th>List[Json]</th>
            <th>oui</th>
            <th>Object de pulverisation</th>
            <th> 

``` json

[
        {
            "moisDebut": 1,
            "moisFin": 5, 
            "mode":"horaire",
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
            "mode":"horaire",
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
       <tr>
            <th>Configuration en mode hygrometrie</th>
            <th>List[Json]</th>
            <th>oui</th>
            <th>Object de pulverisation</th>
            <th> 

``` json

  [
        {
            "moisDebut": 1,
            "moisFin": 3,
            "mode":"hygrometrie",
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":90,
            "taux_hygrometrie_min":50,
            "heureDebut":10,
            "heureFin":23
       
        },      {
            "moisDebut": 4,
            "moisFin": 8,
            "mode":"hygrometrie",
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":40,
            "taux_hygrometrie_min":20,
            "heureDebut":10,
            "heureFin":15
       
        }
        ,      {
            "moisDebut": 9,
            "moisFin": 12,
            "mode":"hygrometrie",
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":40,
            "taux_hygrometrie_min":20,
            "heureDebut":10,
            "heureFin":15
       
        }
        ] 

``` 

</th>

</tr>
</table>



#### exemple de valeurs retournés en JSON

##### mode horaire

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

##### mode hygrometrie

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 45,
            "moisDebut": 9,
            "moisFin": 12,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 44,
            "moisDebut": 4,
            "moisFin": 8,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 43,
            "moisDebut": 1,
            "moisFin": 3,
            "heureDebut": 10,
            "heureFin": 23,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 50,
            "taux_hygrometrie_max": 90
        }
    ]
}

``` 
<a href="#top">comme back to catalogue</a><br>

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
</th>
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

<a href="#top">comme back to catalogue</a><br>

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

``` json

                       [
        {
            "moisDebut": 1,
            "moisFin": 3,
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":90,
            "taux_hygrometrie_min":50,
            "heureDebut":10,
            "heureFin":23
       
        },      {
            "moisDebut": 4,
            "moisFin": 8,
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":40,
            "taux_hygrometrie_min":20,
            "heureDebut":10,
            "heureFin":15
       
        }
        ,      {
            "moisDebut": 9,
            "moisFin": 12,
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":40,
            "taux_hygrometrie_min":20,
            "heureDebut":10,
            "heureFin":15
       
        }
        ] 

``` 
</th>
</tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 45,
            "moisDebut": 9,
            "moisFin": 12,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 44,
            "moisDebut": 4,
            "moisFin": 8,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 43,
            "moisDebut": 1,
            "moisFin": 3,
            "heureDebut": 10,
            "heureFin": 23,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 50,
            "taux_hygrometrie_max": 90
        }
    ]
}
``` 

<a name="configureModeHoraireTouteAnnee"></a>
#### URL  
/terrarium/pulverisation/configureModeHoraireTouteAnnee
#### Utilisation
Recuperer la configuration en mode horaire pour pulverisation pour toute l'annee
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

       {
            "pulverisationheure": [
                {
                  
                    "heure": 5,
                    "duree": 5
                },
                {
                    "heure": 7,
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
       
        }

``` 

</th>
</tr>
       
</table>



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
<a name="configureModeHygrometrieTouteAnnee"></a>

<a href="#top">comme back to catalogue</a><br>

#### URL  
/terrarium/pulverisation/configureModeHygrometrieTouteAnnee
#### Utilisation
configurer la pulverisation en mode hygrometrie pour toute l'annee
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
            [
        {
            
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":90,
            "taux_hygrometrie_min":50,
            "heureDebut":16,
            "heureFin":23
       
        },      {
        
            "duree_hygrometrie":6,
            "taux_hygrometrie_max":40,
            "taux_hygrometrie_min":20,
            "heureDebut":10,
            "heureFin":15
       
        }
     
        ]

</th>
</tr>
       
</table>


#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 47,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 10,
            "heureFin": 15,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 20,
            "taux_hygrometrie_max": 40
        },
        {
            "id": 46,
            "moisDebut": 1,
            "moisFin": 12,
            "heureDebut": 16,
            "heureFin": 23,
            "mode": "hygrometrie",
            "duree_hygrometrie": 6,
            "pulverisationheure": null,
            "taux_hygrometrie_min": 50,
            "taux_hygrometrie_max": 90
        }
    ]
}
``` 
<a href="#top">comme back to catalogue</a><br>
