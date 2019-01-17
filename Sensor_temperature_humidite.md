<a name="top"></a>
<a href="#getCurrentParametre">1. recuperer les donnees les plus recentes pour les graphes</a><br>
<a href="#getParametres">2. recuperer les donnees de tous les sensors pour les graphes</a><br>
<a href="#getParametresbyid">3. recuperer les donnees d'un sensor par son id </a><br>
<a href="#getParametresUneSemaine">4. recuperer les donnees d'une semaine </a><br>
<a href="#getTemperaturesUneSemaine">5. recuperer les donnees de temperatures d'une semaine </a><br>
<a href="#getHumiditeUneSemaine">6. recuperer les donnees d'humidite d'une semaine </a><br>
<a href="#getParametresUnMois">7. recuperer les donnees d'un mois </a><br>
<a href="#getTemperaturesUnMois">8. recuperer les donnees de temperature d'un mois </a><br>
<a href="#getHumiditeUnMois">9. recuperer les donnees d'humidite d'un mois </a><br>


---  

<a name="getCurrentParametre"></a>

#### URL 
/terrarium/getCurrentParametre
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
<a href="#top">comme back to catalogue</a><br>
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
<a href="#top">comme back to catalogue</a><br>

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
<a href="#top">comme back to catalogue</a><br>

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
<a href="#top">comme back to catalogue</a><br>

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
<a href="#top">comme back to catalogue</a><br>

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

<a href="#top">comme back to catalogue</a><br>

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
