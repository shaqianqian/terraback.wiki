<a name="top"></a>
<a href="#configProfil">1. Configurer l'email de utilisateur </a><br>
<a href="#getEmail">2. Obtenir l'email de utilisateur </a><br>
<a href="#configNotification">3. Configurer les limites pour la configuration(temperature et hygrometrie) </a><br>
<a href="#getConfigNotification">4. Obtenir la configuration pour la notification(temperature et hygrometrie) </a><br>


<a name="configProfil"></a>

#### URL  
/terrarium/alarme/configProfil
#### Utilisation
Configurer l'email de utilisateur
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
            <th> email </th>
            <th>nom:string</th>
            <th>oui</th>
            <th>l'email d'utilisateur</th>
            <th>email:451134922@qq.com</th>
        </tr>
</table>



#### exemple de valeurs retournés en JSON
``` json
{
    "code": 0,
    "msg": "reussi",
    "data": {
        "id": 1,
        "email": "451134922@qq.com"
    }
}
``` 


<a name="configProfil"></a>

#### URL  
/terrarium/alarme/configProfil
#### Utilisation
Configurer les limites pour la configuration(temperature et hygrometrie) 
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
        "email": "451134922@qq.com"
    }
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