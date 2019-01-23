Front 
`<html>`
`<body>`
`<form action="http://127.0.0.1:8080/terrarium/upload" method="POST" enctype="multipart/form-data">`
    `<input type="file" name="file"/>`
    `<input type="submit" value="Upload"/>`
`</form>`
    `<img border="0" src="http://127.0.0.1:8080/terrarium/getImage"width="100"height="100">`
`</a>`
`</body>`
`</html>  `

<a name="top"></a>
<a href="#upload">1.Upload une nouvelle image</a><br>
<a href="#changeMode">2.Obtenir l'image qu'on a ajoute</a><br>

<a name="upload"></a>
#### URL  
/terrarium/upload
#### Utilisation
Upload une nouvelle image
#### Type de request
post
#### Parametre de request
multipart/form-data

<a name="getImage"></a>

#### URL  
/terrarium/getImage"
#### Utilisation
Obtenir l'image qu'on a ajoute
#### Type de request
get
#### Parametre de request
null

