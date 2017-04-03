## SERVICIOS WEB

***

http://52.88.20.109:8080/fabricetas/user                Lista todos los usuarios del sistema<br/>
http://52.88.20.109:8080/fabricetas/user/1              Detalle del usuario con id=1<br/>
http://52.88.20.109:8080/fabricetas/camiseta            Lista todas las camisetas del sistema<br/>
http://52.88.20.109:8080/fabricetas/camiseta/1          Detalle de la camiseta con id=1<br/>
http://52.88.20.109:8080/fabricetas/estampa             Lista todas las estampas del sistema<br/>
http://52.88.20.109:8080/fabricetas/estampa/1           Detalle de la estampa con id=1<br/>
http://52.88.20.109:8080/fabricetas/tema                Lista todos los temas del sistema<br/>
http://52.88.20.109:8080/fabricetas/tema/1              Detalle del tema con id=1<br/>
http://52.88.20.109:8080/fabricetas/texto                Lista todos los textos del sistema<br/>
http://52.88.20.109:8080/fabricetas/texto/1              Detalle del texto con id=1<br/>

⁠⁠⁠http://52.88.20.109:8080/estampa POST crear estampa <br/>
Json<br/>
{<br/>
  "userId":"2131",<br/>
  "temaId":"2",<br/>
  "nombre":"Estampa 1",<br/>
  "descripcion":"Descripcion Estampa 1",<br/>
  "urlEstampa":"https://jollyjoker.co/tshirtecommerce/uploaded/cliparts/514/print/dg-designer-5c6287be147892351658358183410311937.svg",<br/>
  "precio":"2000"<br/>
}<br/>

⁠⁠⁠http://52.88.20.109:8080/estampa/id PUT Actualizar estampa<br/>
Json<br/>
{<br/>
  "estampaId":123,<br/>
  "nombre":"Estampa 1",<br/>
  "descripcion":"Descripcion Estampa 1",<br/>
  "urlEstampa":"https://jollyjoker.co/tshirtecommerce/uploaded/cliparts/514/print/dg-designer-5c6287be147892351658358183410311937.svg",<br/>
  "temaId":"2",<br/>
  "rating":"",<br/>
  "precio":"2000"<br/>
}<br/><br/>

http://52.88.20.109:8080/fabricetas/add-document-{userId} (POST) Subir imagen <br/>
http://52.88.20.109:8080/fabricetas/add-document-8 <br/><br/>
BODY <br/>
{ <br/>
file: 'image', (enctype="multipart/form-data") <br/>
description: 'text' <br/>
} <br/> <br/>
http://52.88.20.109:8080/fabricetas/add-document-{userId} (GET) listar todas las imágenes de un usuario <br/>
http://52.88.20.109:8080/fabricetas/add-document-8 <br/><br/>
http://52.88.20.109:8080/fabricetas/download-document-{userId}-{docId} (GET) Descargar una imagen de un usuario <br/>
http://52.88.20.109:8080/fabricetas/download-document-8-17<br/><br/>
http://52.88.20.109:8080/fabricetas/delete-document-{userId}-{docId} (GET) Borrar una imagen de un usuario <br/>
http://52.88.20.109:8080/fabricetas/delete-document-8-17<br/><br/>
http://52.88.20.109:8080/fabricetas/user/1 (PUT) Actualiza un usuario<br/>
{<br/>
  "userId": 1,<br/>
  "name": "Mariana",<br/>
  "identificationType": "CC",<br/>
  "identificationNumber": "17985632",<br/>
  "tipo": "Cliente",<br/>
  "ssoId": null,<br/>
  "firstName": null,<br/>
  "lastName": null,<br/>
  "email": null<br/>
}<br/><br/>

http://52.88.20.109:8080/fabricetas/user (POST) Crea un usuario<br/>
{<br/>
  "userId": null,<br/>
  "name": "Andres",<br/>
  "identificationType": "CC",<br/>
  "identificationNumber": "171321632",<br/>
  "tipo": "Cliente",<br/>
  "ssoId": null,<br/>
  "firstName": "Andre",<br/>
  "lastName": "Sanchez",<br/>
  "email": "andres@hotmail.com"<br/>
}<br/><br/>
http://52.88.20.109:8080/fabricetas/add-camiseta-1 (GET) Obtiene las imágenes de la camiseta cuyo camisetaId=1<br/>
http://52.88.20.109:8080/fabricetas/add-estampa-1 (GET) Obtiene las imágenes de la estampa cuyo estampaId=1<br/>
http://52.88.20.109:8080/fabricetas/add-tema-1 (GET) Obtiene las imágenes de la tema cuyo temaId=1<br/>