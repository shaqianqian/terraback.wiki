<a name="top"></a>
<a href="#configProfil">1. Configurer l'email de utilisateur </a><br>
<a href="#getEmail">2. Obtenir l'email de utilisateur </a><br>
<a href="#configNotification">3. Configurer les limites pour la configuration(temperature et hygrometrie) </a><br>
<a href="#getConfigNotification">4. Obtenir la configuration pour la notification(temperature et hygrometrie) </a><br>
<a href="#detail">5. les details sur la configuration de notification </a><br>

<a name="configProfil"></a>

#### URL  
/terrarium/alarme/configEmail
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


<a name="getEmail"></a>

#### URL  
/terrarium/alarme/getEmail
#### Utilisation
Obtenir l'email de utilisateur 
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

``` json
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


<br><br><br>

<a name="detail"></a>
#### Detaill
Pour la configuration de configuration, on utilise paramtre type pour distinguer temperature et hygrometrie

##### 1.Configurer la temperature et hygrometrie en meme temps

``` json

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

``` 


##### 2.Configurer la temperature, la configuration de hygrometrie ne change pas

``` json 

[
    {
        "duree": 30,
        "max": 50,
        "min": 20,
        "type": "temperature",
        "variation": 10,
        "message": "Bonjour, votre temperature de terrarium est pas normal"
    }
]
Configurer la hygrometrie, la configuration de temperature ne change pas 
   [ {
        "duree": 30,
        "max": 95,
        "min": 70,
        "type": "hygrometrie",
        "variation": 10,
        "message": "Bonjour, votre hygrometrie de terrarium est pas normal"
    }
]

``` 

##### 3. Change pas la configuration
``` json
[ ]
``` 
