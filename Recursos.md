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
http://52.88.20.109:8080/fabricetas/add-tema-1 (GET) Obtiene las imágenes de la tema cuyo temaId=1<br/><br/>

## Servicios de Reportes

***

Obtener todas las Estampas vendidas por un artista en un rango de fechas<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_artista_fecha/{artistaId}_{fechaInicial}_{fechaFinal}   (GET)<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_artista_fecha/3_2017-01-02_2017-01-05 (debe ser formato yyyy-mm-dd)<br/>
[<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "2",<br/>
    "total": "4000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "2",<br/>
    "total": "4000"<br/>
  }<br/>
]<br/><br/>

Obtener todas las Estampas vendidas por un tema de artista<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_artista_tema/{artistaId}_{temaId}   (GET)<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_artista_tema/3_1<br/>
[<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "4",<br/>
    "total": "8000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "4",<br/>
    "total": "8000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "4",<br/>
    "total": "8000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "4",<br/>
    "total": "8000"<br/>
  }<br/>
]<br/>

Obtener todas las Estampas vendidas<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_estampas   (GET)<br/>
http://52:8080/reporte_estampas<br/>
[<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 1",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 2",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  },<br/>
  {<br/>
    "nombre": "Estampa 2",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "6",<br/>
    "total": "12000"<br/>
  }
]<br/><br/>

Obtener todas las Estampas vendidas por un artista<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_estampas_{artistaId}   (GET)<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_estampas_5<br/>
[<br/>
  {<br/>
    "artista": "Jose",<br/>
    "nombre": "Estampa 2",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "2",<br/>
    "total": "4000"<br/>
  },<br/>
  {<br/>
    "artista": "Jose",<br/>
    "nombre": "Estampa 2",<br/>
    "tema": "Religion",<br/>
    "valor": "2000",<br/>
    "cantidad": "2",<br/>
    "total": "4000"<br/>
  }<br/>
]<br/><br/>


Obtener todas las camisetas vendidas<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_camisetas   (GET)<br/>
http://http://52.88.20.109:8080/fabricetas/reporte_camisetas<br/>
[<br/>
  {<br/>
    "nombre": "Ligera",<br/>
    "color": "Azul",<br/>
    "talla": "L",<br/>
    "valor": "50000",<br/>
    "cantidad": "2",<br/>
    "total": "100000"<br/>
  },<br/>
  {<br/>
    "nombre": "Ligera",<br/>
    "color": "Azul",<br/>
    "talla": "L",<br/>
    "valor": "50000",<br/>
    "cantidad": "2",<br/>
    "total": "100000"<br/>
  }<br/>
]<br/>