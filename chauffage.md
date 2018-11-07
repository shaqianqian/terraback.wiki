#### URL  
/chauffage/getAll  
#### Utilisation
recuperer tous les parametres de chauffage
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
            "id": 35, 
            "dateDebut": "2018-11-01 19:54:09",
            "dateFin": "2018-11-20 19:54:09",
            "min": 25,
            "max": 38,
            "etat": false
        },
        {
            "id": 36,
            "dateDebut": "2018-10-01 18:54:09",
            "dateFin": "2018-02-20 19:54:09",
            "min": 26,
            "max": 38,
            "etat": true
        },
        {
            "id": 37,
            "dateDebut": "2018-11-01 19:54:09",
            "dateFin": "2018-11-20 19:54:09",
            "min": 2,
            "max": 38,
            "etat": true
        }
    ]
}
``` 
#### URL  
/terraium/add   
#### Utilisation
ajouter une ligne de parametre au chauffage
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
            <th>dateDebut</th>
            <th>String</th>
            <th>oui</th>
            <th>le debut du temps</th>
            <th>2018-11-01 19:54:09</th>
        </tr>
         <tr>
            <th>dateDebut</th>
            <th>String</th>
            <th>oui</th>
            <th>le debut du temps</th>
            <th>2018-11-01 19:54:09</th>
        </tr> 
      <tr>
            <th>min</th>
            <th>double</th>
            <th>oui</th>
            <th>le min de temperature</th>
            <th>20</th>
        </tr>  
  <tr>
            <th>max</th>
            <th>double</th>
            <th>oui</th>
            <th>le max de temperature</th>
            <th>40</th>
        </tr> 
  <tr>
            <th>etat</th>
            <th>boolean</th>
            <th>oui</th>
            <th>l'etat de chauffage, on ou off</th>
            <th>false</th>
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

