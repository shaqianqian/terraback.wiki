<a name="top"></a>
<a href="#getAll">1. recuperer tous les parametres de terrarium</a><br>
<a href="#add">2. ajouter une ligne de parametre au terrarium</a><br>
<a href="#update">3. modifier une ligne de parametre au terrarium</a><br>
<a href="#delete">4. supprime une ligne de parametre au terrarium</a><br>
<a href="#getCurrentParametres">5. recuperer les lignes des parametres recents</a><br>
<a href="#getCurrentTemperaturesVO">6. recuperer les temperatures recentes, maximal et minimal</a><br>
<a href="#getCurrentHumiditesVO">7. recuperer les humidites recentes, maximal et minimal</a><br>
<a href="#getCurrentParametresVO">8. recuperer les donnees de tous les sensors</a><br>
<a href="#getCurrentParametresGenereVO">9. recuperer les donnees de tous les sensors pour les graphe</a><br>
<a href="#listSensors">10. recuperer la liste de sensor</a><br>
<a href="#listSensorsbyid">11. recuperer les donnees d'un sensor </a><br>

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
            <th>int</th>
            <th>oui</th>
            <th>l'id de la ligne de parametre que vous voulez supprimer</th>
            <th>2</th>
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
<a name="getCurrentParametres"></a>

#### URL  
/terrarium/getCurrentParametres   
#### Utilisation
recuperer les lignes des parametres recents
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
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
        </tr>

</table>

#### exemple de valeurs retournés en JSON

``` json

{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 20,
            "temperature": 36.06,
            "humidite": 51.64,
            "createTime": "2018-11-01 19:55:24",
            "updateTime": "2018-11-01 19:55:24"
        },
        {
            "id": 19,
            "temperature": 35.5,
            "humidite": 88.81,
            "createTime": "2018-11-01 19:55:19",
            "updateTime": "2018-11-01 19:55:19"
        }]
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
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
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
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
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
#### URL 
/terrarium/humidite/getCurrentParametresVO
#### Utilisation
recuperer les donnees de tous les sensors 
#### Type de request
get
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
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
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
                "type": "temperature",
                "symbol": "°C",
                "name": "Temperature",
                "id": 1,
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
                ]
            },
            {
                "type": "humidite",
                "symbol": "%",
                "name": "Humidite",
                "id": 2,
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
            
                ]
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---
<a name="getCurrentParametresGenereVO"></a>

#### URL 
/terrarium/humidite/getCurrentParametresGenereVO 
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
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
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
                "type": "temperature",
                "symbol": "°C",
                "name": "Temperature",
                "id": 1,
                "max": {
                    "y": 36.06,
                    "x": "2018-11-01 19:55:24"
                },
                "min": {
                    "y": 33,
                    "x": "2018-11-01 19:55:09"
                },
                "values": [
                    {
                        "y": 33.22,
                        "x": "2018-11-01 19:54:59"
                    },
                    {
                        "y": 35.97,
                        "x": "2018-11-01 19:55:04"
                    },
                    {
                        "y": 33,
                        "x": "2018-11-01 19:55:09"
                    },
                    {
                        "y": 35.89,
                        "x": "2018-11-01 19:55:14"
                    },
                    {
                        "y": 35.5,
                        "x": "2018-11-01 19:55:19"
                    },
                    {
                        "y": 36.06,
                        "x": "2018-11-01 19:55:24"
                    }
                ]
            },
            {
                "type": "humidite",
                "symbol": "%",
                "name": "Humidite",
                "id": 2,
                "max": {
                    "y": 89.59,
                    "x": "2018-11-01 19:55:09"
                },
                "min": {
                    "y": 51.64,
                    "x": "2018-11-01 19:55:24"
                },
                "values": [
                    {
                        "y": 57.8,
                        "x": "2018-11-01 19:54:59"
                    },
                    {
                        "y": 76.67,
                        "x": "2018-11-01 19:55:04"
                    },
                    {
                        "y": 89.59,
                        "x": "2018-11-01 19:55:09"
                    },
                    {
                        "y": 87.05,
                        "x": "2018-11-01 19:55:14"
                    },
                    {
                        "y": 88.81,
                        "x": "2018-11-01 19:55:19"
                    },
                    {
                        "y": 51.64,
                        "x": "2018-11-01 19:55:24"
                    }
                ]
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>

---

<a name="listSensors"></a>

#### URL 
/terrarium/listSensors
#### Utilisation
recuperer la liste de sensor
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
                "type": "temperature",
                "symbol": "°C"
            },
            {
                "id": 2,
                "type": "humidity",
                "symbol": "%"
            }
        ]
    }
}
```
---

<a name="listSensorsbyid"></a>

#### URL 
/terrarium/listSensors/{id}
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
            <th>2</th>
        </tr>
        <tr>
            <th>quantite</th>
            <th>int</th>
            <th>non</th>
            <th>vous voulez obtenir combien de donnees ,default est 6</th>
            <th>10</th>
        </tr>
  
  
  
</table>

#### exemple de valeurs retournés en JSON

``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 1,
        "measurments": [
            {
                "x": "2018-11-12 23:05:05",
                "y": 31.54
            },
            {
                "x": "2018-11-12 23:05:10",
                "y": 30.28
            },
            {
                "x": "2018-11-12 23:05:15",
                "y": 33.57
            },
            {
                "x": "2018-11-12 23:05:20",
                "y": 36.09
            },
            {
                "x": "2018-11-12 23:05:25",
                "y": 32.2
            },
            {
                "x": "2018-11-12 23:05:30",
                "y": 32.58
            }
        ]
    }
}
```
<a href="#top">comme back to catalogue</a><br>
