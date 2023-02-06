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