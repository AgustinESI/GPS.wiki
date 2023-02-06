La aplicación se ha desarrollado utilizando los diferentes servicios de localización que proporciona la API-REST `hereapi`. Las llamadas utlizadas son:


## Localización:

Proporciona un listado de localizaciones en función del filtro por el que se ha introducido.

### Url

`https://geocode.search.hereapi.com/v1/geocode?apikey=***&q=***`


| **Variable** | **Descripción**                                               |
|--------------|---------------------------------------------------------------|
| apiKey       | Valor de la api que proporciona permisos para hacer consultas |
| q            | Valor, ciudad, código postal, longitud/latitud                |

### Resultado:

``` json

{
    "items": [
        {
            "title": "string",
            "id": "string",
            "resultType": "string",
            "localityType": "string",
            "address": {
                "label": "string",
                "countryCode": "string",
                "countryName": "string",
                "stateCode": "string",
                "state": "string",
                "county": "string",
                "city": "string",
                "postalCode": "string"
            },
            "position": {
                "lat": 0,
                "lng": 0
            },
            "mapView": {
                "west": 0,
                "south": 0,
                "east": 0,
                "north": 0
            },
            "scoring": {
                "queryScore": 0,
                "fieldScore": {
                    "postalCode": 0
                }
            }
        }
    }
```

## Ruta

Proporciona una imagen de la ruta partiendo de una latitud y longitud inicial hasta una latitud y longitud de destino.

### Url

`https://image.maps.ls.hereapi.com/mia/1.6/routing?apiKey=...&waypoint0=...,...&waypoint1=...,...&lc=1652B4&lw=6&t=0&ppi=320&w=800&h=500`

| **Variable** | **Descripción**                                               |
|--------------|---------------------------------------------------------------|
| apiKey       | Valor de la api que proporciona permisos para hacer consultas |
| waypoint0    | valor de 'Latitud,Longitud'.                                  |
| waypoint1    | valor de 'Latitud,Longitud'.                                  |
| lc           | Código rgb del color de la linea que indica el camino.        |
| lw           | Grosor de la linea que indica el camino.                      |
| ml           | Idioma de las etiquetas.                                      |
| w            | Anchura de la imagen                                          |
| h            | Altura de la imagen                                           |
| t            | Tipo de mapa, (0 = normal)                                    |
| ppi          | Resolución de la imagen que indica el camino.                 |

### Resultado

Como resultado se obtiene una image.



