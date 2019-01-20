<a name="top"></a>
<a href="#configNotification">1. Configurer les limites pour la configuration(temperature et hygrometrie) </a><br>
<a href="#getConfigNotification">2. Obtenir la configuration pour la notification(temperature et hygrometrie) </a><br>


<a name="configNotification"></a>

#### URL  
/terrarium/alarme/configNotification
#### Utilisation
Configurer les limites pour la configuration(temperature et hygrometrie) 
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
            <th> List "Alarme" </th>
            <th>Json</th>
            <th>oui</th>
            <th>Object de lumiere</th>
            <th>


[
    {
        "duree": 30,
        "max": 50,
        "min": 20,
        "type": "temperature",
        "variation": 10,
        "message": "Bonjour, votre temperature de terrarium est pas normal"
    },
    {
        "duree": 30,
        "max": 95,
        "min": 70,
        "type": "hygrometrie",
        "variation": 10,
        "message": "Bonjour, votre hygrometrie de terrarium est pas normal"
    }
]


</th></tr>
       
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": [
        {
            "id": 1,
            "type": "temperature",
            "min": 20,
            "max": 50,
            "variation": 10,
            "duree": 30,
            "message": "Bonjour, votre temperature de terrarium est pas normal"
        },
        {
            "id": 2,
            "type": "hygrometrie",
            "min": 70,
            "max": 95,
            "variation": 10,
            "duree": 30,
            "message": "Bonjour, votre hygrometrie de terrarium est pas normal"
        }
    ]
}
``` 

<a name="getConfigNotification"></a>

#### URL  
/terrarium/alarme/getConfigNotification
#### Utilisation
Obtenir la configuration pour la notification(temperature et hygrometrie) 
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
            "id": 5,
            "type": "temperature",
            "min": 20,
            "max": 50,
            "variation": 30,
            "duree": 30,
            "message": "Bonjour, votre temperature de terrarium est pas normal"
        },
        {
            "id": 6,
            "type": "hygrometrie",
            "min": 50,
            "max": 80,
            "variation": 30,
            "duree": 30,
            "message": "Bonjour, votre hygrometrie de terrarium est pas normal"
        }
    ]
}
``` 