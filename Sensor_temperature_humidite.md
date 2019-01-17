<a name="top"></a>
<a href="#getAll">1. recuperer tous les parametres du terrarium(humidite et temperature)</a><br>
<a href="#add">2. ajouter une ligne de parametre au terrarium(pas important)</a><br>
<a href="#update">3. modifier une ligne de parametre au terrarium(pas important)</a><br>
<a href="#delete">4. supprime une ligne de parametre au terrarium(pas important)</a><br>
<a href="#getCurrentTemperaturesVO">5. recuperer les temperatures recentes, maximale et minimale</a><br>
<a href="#getCurrentHumiditesVO">6. recuperer les humidites recentes, maximale et minimale</a><br>
<a href="#getCurrentParametre">7. recuperer les donnees les plus recentes pour les graphes</a><br>
<a href="#getParametres">8. recuperer les donnees de tous les sensors pour les graphes</a><br>
<a href="#getParametresbyid">9. recuperer les donnees d'un sensor </a><br>
<a href="#getParametresUneSemaine">10. recuperer les donnees d'une semaine </a><br>
<a href="#getTemperaturesUneSemaine">11. recuperer les donnees de temperatures d'une semaine </a><br>
<a href="#getHumiditeUneSemaine">12. recuperer les donnees d'humidite d'une semaine </a><br>
<a href="#getParametresUnMois">13. recuperer les donnees d'un mois </a><br>
<a href="#getTemperaturesUnMois">14. recuperer les donnees de temperature d'un mois </a><br>
<a href="#getHumiditeUnMois">15. recuperer les donnees d'humidite d'un mois </a><br>



<a name="getAll"></a>
#### URL  
/terrarium/getAll 

#### Utilisation 
recuperer tous les parametres de terrarium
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
            "temperature": 31.12,
            "humidite": 88.09,
            "createTime": "2018-11-01 19:53:49",
            "updateTime": "2018-11-01 19:53:49"
        },
        {
            "id": 2,
            "temperature": 35.61,
            "humidite": 78.35,
            "createTime": "2018-11-01 19:53:54",
            "updateTime": "2018-11-01 19:53:54"
        }]
  }
``` 
<a href="#top">comme back to catalogue</a><br>

---
<a name="add"></a>

#### URL  
/terrarium/add   
#### Utilisation
ajouter une ligne de parametre au terrarium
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
            <th>temperature</th>
            <th>double</th>
            <th>oui</th>
            <th>la temperature qui est recupere par le sensor</th>
            <th>35</th>
        </tr>
         <tr>
            <th>humidite</th>
            <th>double</th>
            <th>oui</th>
            <th>la humidite qui est recupere par le sensor</th>
            <th>60</th>
        </tr>     
</table>

#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 21,
        "temperature": 28,
        "humidite": 70,
        "createTime": "2018-11-02 16:26:25",
        "updateTime": "2018-11-02 16:26:25"
    }
}

``` 

<a href="#top">comme back to catalogue</a><br>

---
<a name="update"></a>

#### URL
/terrarium/update/{id}    
#### Utilisation 
modifier une ligne de parametre au terrarium
#### Type de request
put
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
            <th>id</th>
            <th>int</th>
            <th>oui</th>
            <th>l'id de la ligne de parametre que vous voulez modifiez</th>
            <th>2</th>
        </tr>
         <tr>
            <th>temperature</th>
            <th>double</th>
            <th>non</th>
            <th>la temperature que vous voulez modifiez</th>
            <th>35</th>
        </tr> 
      <tr>
            <th>humidite</th>
            <th>double</th>
            <th>non</th>
            <th>la humidite que vous voulez modifier</th>
            <th>60</th>
        </tr>  
 
</table>

#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 21,
        "temperature": 28,
        "humidite": 69,
        "createTime": "2018-11-02 16:26:26",
        "updateTime": "2018-11-02 16:27:17"
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---
<a name="delete"></a>

#### URL
/terrarium/delete/{id} 
#### Utilisation
supprime une ligne de parametre au terrarium
#### Type de request
get

#### Parametres de request

<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>id</th>
            <th>key:int</th>
            <th>oui</th>
            <th>l'id de la ligne de parametre que vous voulez supprimer</th>
            <th>"id":2</th>
        </tr>
   
</table>

#### exemple de valeurs retournés en JSON

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": "vous avez reussi de supprimer : 22"
}
```
<a href="#top">comme back to catalogue</a><br>

---

<a name="getCurrentTemperaturesVO"></a>
#### URL 
/terrarium/temperature/getCurrentTemperaturesVO 
#### Utilisation
recuperer les temperatures recentes, maximal et minimal
#### Type de request
get

#### Paramtres de request

<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>quantite</th>
            <th>key:int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>"quantite":10</th>
        </tr>
  
  
</table>

#### exemple de valeurs retournés en JSON
 ``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "type": "Temperature",
        "symbol": "°C",
        "max": {
            "value": 36.06,
            "time": "2018-11-01 19:55:24"
        },
        "min": {
            "value": 33,
            "time": "2018-11-01 19:55:09"
        },
        "values": [
            {
                "value": 33.22,
                "time": "2018-11-01 19:54:59"
            },
            {
                "value": 35.97,
                "time": "2018-11-01 19:55:04"
            },
            {
                "value": 33,
                "time": "2018-11-01 19:55:09"
            },
            {
                "value": 35.89,
                "time": "2018-11-01 19:55:14"
            },
            {
                "value": 35.5,
                "time": "2018-11-01 19:55:19"
            },
            {
                "value": 36.06,
                "time": "2018-11-01 19:55:24"
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---

<a name="getCurrentHumiditesVO"></a>

#### URL 
/terrarium/humidite/getCurrentHumiditesVO   
#### Utilisation
recuperer les humidites recentes, maximal et minimal
#### Type de request
get

#### Parametres de request
<table>
        <tr>
            <th>nom de parametre</th>
            <th>type</th>
            <th>obligatoire</th>
            <th>discription</th>
            <th>exemple</th>
        </tr>
        <tr>
            <th>quantite</th>
            <th>key:int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>"quantite":10</th>
        </tr>
  
  
</table>

#### exemple de valeurs retournés en JSON

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "type": "Humidite",
        "symbol": "%",
        "max": {
            "value": 89.59,
            "time": "2018-11-01 19:55:09"
        },
        "min": {
            "value": 51.64,
            "time": "2018-11-01 19:55:24"
        },
        "values": [
            {
                "value": 57.8,
                "time": "2018-11-01 19:54:59"
            },
            {
                "value": 76.67,
                "time": "2018-11-01 19:55:04"
            },
            {
                "value": 89.59,
                "time": "2018-11-01 19:55:09"
            },
            {
                "value": 87.05,
                "time": "2018-11-01 19:55:14"
            },
            {
                "value": 88.81,
                "time": "2018-11-01 19:55:19"
            },
            {
                "value": 51.64,
                "time": "2018-11-01 19:55:24"
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---  

<a name="getParametre"></a>

#### URL 
/terrarium/terrarium/getCurrentParametre
#### Utilisation
recuperer les donnees les plus recents pour la graphe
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
            "name": "temperature",
            "symbol": "°C",
            "isProg": "true",
            "isOn": "false",
            "y": 34.94,
            "t": "2019-01-01 15:08:42"
        },
        {
            "id": 2,
            "name": "humidity",
            "symbol": "%",
            "isProg": "true",
            "isOn": "true",
            "y": 73.86,
            "t": "2019-01-01 15:08:42"
        }
    ]
}
```
<a href="#top">comme back to catalogue</a><br>

---  
<a name="getParametres"></a>

#### URL 
/terrarium/getParametres 
#### Utilisation
recuperer les donnees de tous les sensors pour les graphe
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
            <th>quantite</th>
            <th>key:int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>"quantite":10</th>
        </tr>
  
</table>

#### exemple de valeurs retournés en JSON

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "sensors": [
            {
                "id": 1,
                "name": "Temperature",
                "symbol": "°C",
                "isProg": "true",
                "isOn": "true",
                "values": [
                    {
                        "y": 30.12,
                        "t": "2018-11-20 22:22:10"
                    },
                    {
                        "y": 32.89,
                        "t": "2018-11-20 22:22:15"
                    },
                    {
                        "y": 34.41,
                        "t": "2018-11-20 22:22:20"
                    },
                    {
                        "y": 33.97,
                        "t": "2018-11-20 22:22:25"
                    },
                    {
                        "y": 34.73,
                        "t": "2018-11-20 22:22:30"
                    },
                    {
                        "y": 40,
                        "t": "2018-11-21 15:22:30"
                    }
                ]
            },
            {
                "id": 2,
                "name": "Humidite",
                "symbol": "%",
                "isProg": "true",
                "isOn": "true",
                "values": [
                    {
                        "y": 52.36,
                        "t": "2018-11-20 22:22:10"
                    },
                    {
                        "y": 65.1,
                        "t": "2018-11-20 22:22:15"
                    },
                    {
                        "y": 52.23,
                        "t": "2018-11-20 22:22:20"
                    },
                    {
                        "y": 98.62,
                        "t": "2018-11-20 22:22:25"
                    },
                    {
                        "y": 53.49,
                        "t": "2018-11-20 22:22:30"
                    },
                    {
                        "y": 78,
                        "t": "2018-11-21 15:22:30"
                    }
                ]
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---

<a name="getParametresbyid"></a>

#### URL 
/terrarium/getParametres/{id}
#### Utilisation
recuperer les donnees d'un sensor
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
            <th>id</th>
            <th>int</th>
            <th>oui</th>
            <th>l'id de la ligne de parametre que vous voulez modifiez</th>
            <th>"id":2</th>
        </tr>
        <tr>
            <th>quantite</th>
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>"quantite":10</th>
        </tr>
  
  
  
</table>

#### exemple de valeurs retournés en JSON

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 1,
        "values": [
            {
                "y": 30.12,
                "t": "2018-11-20 22:22:10"
            },
            {
                "y": 32.89,
                "t": "2018-11-20 22:22:15"
            },
            {
                "y": 34.41,
                "t": "2018-11-20 22:22:20"
            },
            {
                "y": 33.97,
                "t": "2018-11-20 22:22:25"
            },
            {
                "y": 34.73,
                "t": "2018-11-20 22:22:30"
            },
            {
                "y": 40,
                "t": "2018-11-21 15:22:30"
            }
        ]
    }
}
```

---

<a name="getParametresUneSemaine"></a>

#### URL 
/terrarium/getParametresUneSemaine
#### Utilisation
recuperer les donnes d'une semaine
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
        "sensors": [
            {
                "id": 1,
                "name": "Temperature",
                "symbol": "°C",
                "isProg": "true",
                "isOn": "false",
                "values": [
                    {
                        "y": 35.03,
                        "t": "2018-12-26 19:14:47"
                    },
                    {
                        "y": 35.71,
                        "t": "2018-12-26 19:15:07"
                    },
                    {
                        "y": 35.17,
                        "t": "2018-12-26 19:15:27"
                    },
                    {
                        "y": 31.1,
                        "t": "2018-12-26 19:15:47"
                    },
                    {
                        "y": 32.16,
                        "t": "2018-12-26 19:16:07"
                    },
                    {
                        "y": 36.5,
                        "t": "2019-01-01 15:07:07"
                    },
                    {
                        "y": 32.13,
                        "t": "2019-01-01 15:07:27"
                    },
                    {
                        "y": 35.65,
                        "t": "2019-01-01 15:07:47"
                    },
                    {
                        "y": 30.07,
                        "t": "2019-01-01 15:08:07"
                    },
                    {
                        "y": 30.99,
                        "t": "2019-01-01 15:08:27"
                    }
                ]
            },
            {
                "id": 2,
                "name": "Humidite",
                "symbol": "%",
                "isProg": "true",
                "isOn": "false",
                "values": [
                    {
                        "y": 77.17,
                        "t": "2018-12-26 19:14:47"
                    },
                    {
                        "y": 53.53,
                        "t": "2018-12-26 19:15:07"
                    },
                    {
                        "y": 81.81,
                        "t": "2018-12-26 19:15:27"
                    },
                    {
                        "y": 52,
                        "t": "2018-12-26 19:15:47"
                    },
                    {
                        "y": 80.3,
                        "t": "2018-12-26 19:16:07"
                    },
                    {
                        "y": 87.58,
                        "t": "2019-01-01 15:07:07"
                    },
                    {
                        "y": 95.72,
                        "t": "2019-01-01 15:07:27"
                    },
                    {
                        "y": 70.96,
                        "t": "2019-01-01 15:07:47"
                    },
                    {
                        "y": 91.99,
                        "t": "2019-01-01 15:08:07"
                    },
                    {
                        "y": 92.68,
                        "t": "2019-01-01 15:08:27"
                    }
                ]
            }
        ]
    }
}
```
---

<a name="getTemperaturesUneSemaine"></a>

#### URL 
/terrarium/getTemperaturesUneSemaine  

/terrarium/getParametresUneSemaine/1
#### Utilisation
recuperer les donnes de temperature d'une semaine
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
        "name": "Temperature",
        "symbol": "°C",
        "isProg": "true",
        "isOn": "false",
        "values": [
            {
                "y": 35.03,
                "t": "2018-12-26 19:14:47"
            },
            {
                "y": 35.71,
                "t": "2018-12-26 19:15:07"
            },
            {
                "y": 35.17,
                "t": "2018-12-26 19:15:27"
            },
            {
                "y": 31.1,
                "t": "2018-12-26 19:15:47"
            },
            {
                "y": 32.16,
                "t": "2018-12-26 19:16:07"
            },
            {
                "y": 36.5,
                "t": "2019-01-01 15:07:07"
            },
            {
                "y": 32.13,
                "t": "2019-01-01 15:07:27"
            },
            {
                "y": 35.65,
                "t": "2019-01-01 15:07:47"
            },
            {
                "y": 30.07,
                "t": "2019-01-01 15:08:07"
            },
            {
                "y": 30.99,
                "t": "2019-01-01 15:08:27"
            }
        ]
    }
}
```
---

<a name="getHumiditeUneSemaine"></a>

#### URL 
/terrarium/getHumiditeUneSemaine   

/terrarium/getParametresUneSemaine/2
#### Utilisation
recuperer les donnes de humidite d'une semaine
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
        "name": "Humidite",
        "symbol": "%",
        "isProg": "true",
        "isOn": "false",
        "values": [
            {
                "y": 77.17,
                "t": "2018-12-26 19:14:47"
            },
            {
                "y": 53.53,
                "t": "2018-12-26 19:15:07"
            },
            {
                "y": 81.81,
                "t": "2018-12-26 19:15:27"
            },
            {
                "y": 52,
                "t": "2018-12-26 19:15:47"
            },
            {
                "y": 80.3,
                "t": "2018-12-26 19:16:07"
            },
            {
                "y": 87.58,
                "t": "2019-01-01 15:07:07"
            },
            {
                "y": 95.72,
                "t": "2019-01-01 15:07:27"
            },
            {
                "y": 70.96,
                "t": "2019-01-01 15:07:47"
            },
            {
                "y": 91.99,
                "t": "2019-01-01 15:08:07"
            },
            {
                "y": 92.68,
                "t": "2019-01-01 15:08:27"
            }
        ]
    }
}
```
---

<a name="getParametresUnMois"></a>

#### URL 
/terrarium/getParametresUnMois
#### Utilisation
recuperer les donnes d'un mois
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
        "sensors": [
            {
                "id": 1,
                "name": "Temperature",
                "symbol": "°C",
                "isProg": "true",
                "isOn": "false",
                "values": [
                    {
                        "y": 32.31,
                        "t": "2018-12-17 22:13:50"
                    },
                    {
                        "y": 34.04,
                        "t": "2018-12-17 22:14:30"
                    },
                    {
                        "y": 36.39,
                        "t": "2018-12-17 22:15:10"
                    },
                    {
                        "y": 33.49,
                        "t": "2018-12-18 16:01:12"
                    },
                    {
                        "y": 30.21,
                        "t": "2018-12-18 16:01:52"
                    },
                    {
                        "y": 35.03,
                        "t": "2018-12-26 19:14:47"
                    },
                    {
                        "y": 35.17,
                        "t": "2018-12-26 19:15:27"
                    },
                    {
                        "y": 32.16,
                        "t": "2018-12-26 19:16:07"
                    },
                    {
                        "y": 32.13,
                        "t": "2019-01-01 15:07:27"
                    },
                    {
                        "y": 30.07,
                        "t": "2019-01-01 15:08:07"
                    }
                ]
            },
            {
                "id": 2,
                "name": "Humidite",
                "symbol": "%",
                "isProg": "true",
                "isOn": "false",
                "values": [
                    {
                        "y": 76.06,
                        "t": "2018-12-17 22:13:50"
                    },
                    {
                        "y": 74.78,
                        "t": "2018-12-17 22:14:30"
                    },
                    {
                        "y": 96.59,
                        "t": "2018-12-17 22:15:10"
                    },
                    {
                        "y": 78.98,
                        "t": "2018-12-18 16:01:12"
                    },
                    {
                        "y": 98.8,
                        "t": "2018-12-18 16:01:52"
                    },
                    {
                        "y": 77.17,
                        "t": "2018-12-26 19:14:47"
                    },
                    {
                        "y": 81.81,
                        "t": "2018-12-26 19:15:27"
                    },
                    {
                        "y": 80.3,
                        "t": "2018-12-26 19:16:07"
                    },
                    {
                        "y": 95.72,
                        "t": "2019-01-01 15:07:27"
                    },
                    {
                        "y": 91.99,
                        "t": "2019-01-01 15:08:07"
                    }
                ]
            }
        ]
    }
}
```
---

<a name="getTemperaturesUnMois"></a>

#### URL 
/terrarium/getTemperaturesUnMois  
 
/terrarium/getParametresUnMois/1
#### Utilisation
recuperer les donnes de temperature d'un mois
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
        "name": "Temperature",
        "symbol": "°C",
        "isProg": "true",
        "isOn": "false",
        "values": [
            {
                "y": 32.31,
                "t": "2018-12-17 22:13:50"
            },
            {
                "y": 34.04,
                "t": "2018-12-17 22:14:30"
            },
            {
                "y": 36.39,
                "t": "2018-12-17 22:15:10"
            },
            {
                "y": 33.49,
                "t": "2018-12-18 16:01:12"
            },
            {
                "y": 30.21,
                "t": "2018-12-18 16:01:52"
            },
            {
                "y": 35.03,
                "t": "2018-12-26 19:14:47"
            },
            {
                "y": 35.17,
                "t": "2018-12-26 19:15:27"
            },
            {
                "y": 32.16,
                "t": "2018-12-26 19:16:07"
            },
            {
                "y": 32.13,
                "t": "2019-01-01 15:07:27"
            },
            {
                "y": 30.07,
                "t": "2019-01-01 15:08:07"
            }
        ]
    }
}
```
---

<a name="getHumiditeUnMois"></a>

#### URL 
/terrarium/getHumiditeUnMois  

/terrarium/getParametresUnMois/2
#### Utilisation
recuperer les donnes de humidite d'une mois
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
        "name": "Humidite",
        "symbol": "%",
        "isProg": "true",
        "isOn": "false",
        "values": [
            {
                "y": 77.17,
                "t": "2018-12-26 19:14:47"
            },
            {
                "y": 53.53,
                "t": "2018-12-26 19:15:07"
            },
            {
                "y": 81.81,
                "t": "2018-12-26 19:15:27"
            },
            {
                "y": 52,
                "t": "2018-12-26 19:15:47"
            },
            {
                "y": 80.3,
                "t": "2018-12-26 19:16:07"
            },
            {
                "y": 87.58,
                "t": "2019-01-01 15:07:07"
            },
            {
                "y": 95.72,
                "t": "2019-01-01 15:07:27"
            },
            {
                "y": 70.96,
                "t": "2019-01-01 15:07:47"
            },
            {
                "y": 91.99,
                "t": "2019-01-01 15:08:07"
            },
            {
                "y": 92.68,
                "t": "2019-01-01 15:08:27"
            }
        ]
    }
}
```
---

<a href="#top">comme back to catalogue</a><br>
