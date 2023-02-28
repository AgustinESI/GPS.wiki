# API-REST

La aplicación se ha desarrollado utilizando los diferentes servicios de localización que proporciona la API-REST [hereapi](https://developer.here.com/documentation#services). Las llamadas utlizadas son:

# Localizaciones

---

- Localización
    
    ## Localización:
    
    Proporciona un listado de localizaciones en función del filtro por el que se ha introducido.
    
    ### Url
    
    `https://geocode.search.hereapi.com/v1/geocode?apikey=***&q=***`
    
    | Variable | Descripción |
    | --- | --- |
    | apiKey | Valor de la api que proporciona permisos para hacer consultas |
    | q | Valor, ciudad, código postal, longitud/latitud. |
    
    ### Resultado:
    
    ```json
    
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
    
- Localización en un mapa
    
    ## Localización en un mapa
    
    Dados unas geocordenadas se pintan en un mapa.
    
    ### Url
    
    `https://image.maps.ls.hereapi.com/mia/1.6/mapview?apiKey={{api_key}}&ctr=&z=18&poi=&w=600&h=600&ml=es&ppi=200`
    
    | Variable | Descripción |
    | --- | --- |
    | apiKey |  |
    | ctr | Listado de geolocalizaciones separadas por coma. |
    | w | Anchura de la imagen. |
    | h | Altura de la imagen. |
    | ml | Idioma. |
    | ppi | Resolución de la imagen. |
    | z | Zoom sobre la localización. |
    
    ### Resultado
   


| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221961766-aa926dc0-6097-4bc2-9c63-f8d3a30f4c0e.png" width="309" height="309"/></p> |
|:--:|
| *Resultado de la llamada* |


    
- Ruta
    
    ## Ruta
    
    Proporciona una imagen de la ruta partiendo de una latitud y longitud inicial hasta una latitud y longitud de destino.
    
    ### Url
    
    `https://image.maps.ls.hereapi.com/mia/1.6/routing?apiKey=...&waypoint0=...,...&waypoint1=...,...&lc=1652B4&lw=6&t=0&ppi=320&w=800&h=500`
    
    | Variable | Descripción |
    | --- | --- |
    | apiKey | Valor de la api que proporciona permisos para hacer consultas |
    | waypoint0 | valor de 'Latitud,Longitud'. |
    | waypoint1 | valor de 'Latitud,Longitud'. |
    | lc | Código rgb del color de la linea que indica el camino. |
    | lw | Grosor de la linea que indica el camino. |
    | ml | Idioma de las etiquetas. |
    | w | Anchura de la imagen |
    | h | Altura de la imagen |
    | t | Tipo de mapa, (0 = normal) |
    | ppi | Resolución de la imagen que indica el camino. |
    
    ### Resultado
    
    Como resultado se obtiene una image.
    
    # Tiempo
    
    ## Tiempo
    
    Petición que nos proporciona el tiempo de una localización, por nombre o por longitud y latitud.
    
    ### Url
    
    `https://api.weatherapi.com/v1/forecast.json?key=&q=&days=1&aqi=yes&alerts=yes`
    
    | Variable | Descripción |
    | --- | --- |
    | key | Valor de la api que proporciona permisos para hacer consultas |
    | q | Valor, ciudad, código postal, longitud/latitud |
    | days | Número de días que queremos el prónostico |
    
    ### Resultado
    
    ```json
    {
        "location": {
            "name": "string",
            "region": "string",
            "country": "string",
            "lat": 0,
            "lon": 0,
            "tz_id": "string",
            "localtime_epoch": 0,
            "localtime": "string"
        },
        "current": {
            "last_updated_epoch": 0,
            "last_updated": "string",
            "temp_c": 0,
            "temp_f": 0,
            "is_day": 1,
            "condition": {
                "text": "string",
                "icon": "string",
                "code": 0
            },
            "wind_mph": 0,
            "wind_kph": 0,
            "wind_degree": 0,
            "wind_dir": "string",
            "pressure_mb": 0,
            "pressure_in": 0,
            "precip_mm": 0,
            "precip_in": 0,
            "humidity": 0,
            "cloud": 0,
            "feelslike_c": 0,
            "feelslike_f": 0,
            "vis_km": 0,
            "vis_miles": 0,
            "uv": 0,
            "gust_mph": 0,
            "gust_kph": 0,
            "air_quality": {
                "co": 0,
                "no2": 0,
                "o3": 0,
                "so2": 0,
                "pm2_5": 0,
                "pm10": 0,
                "us-epa-index": 0,
                "gb-defra-index": 0
            }
        },
        "forecast": {
            "forecastday": [
                {
                    "date": "2023-02-06",
                    "date_epoch": 0,
                    "day": {
                        "maxtemp_c": 0,
                        "maxtemp_f": 0,
                        "mintemp_c": 0,
                        "mintemp_f": 0,
                        "avgtemp_c": 0,
                        "avgtemp_f": 0,
                        "maxwind_mph": 0,
                        "maxwind_kph": 0,
                        "totalprecip_mm": 0,
                        "totalprecip_in": 0,
                        "totalsnow_cm": 0,
                        "avgvis_km": 0,
                        "avgvis_miles": 0,
                        "avghumidity": 0,
                        "daily_will_it_rain": 0,
                        "daily_chance_of_rain": 0,
                        "daily_will_it_snow": 0,
                        "daily_chance_of_snow": 0,
                        "condition": {
                            "text": "string",
                            "icon": "string",
                            "code": 1000
                        },
                        "uv": 0,
                        "air_quality": {
                            "co": 0,
                            "no2": 0,
                            "o3": 0,
                            "so2": 0,
                            "pm2_5": 0,
                            "pm10": 0,
                            "us-epa-index": 0,
                            "gb-defra-index": 0
                        }
                    },
                    "astro": {
                        "sunrise": "08:18 AM",
                        "sunset": "06:39 PM",
                        "moonrise": "07:21 PM",
                        "moonset": "09:03 AM",
                        "moon_phase": "Waning Gibbous",
                        "moon_illumination": "100",
                        "is_moon_up": 0,
                        "is_sun_up": 0
                    },
                    "hour": [
                        {
                            "time_epoch": 0,
                            "time": "0",
                            "temp_c": 0,
                            "temp_f": 0,
                            "is_day": 0,
                            "condition": {
                                "text": "string",
                                "icon": "string",
                                "code": 1000
                            },
                            "wind_mph": 0,
                            "wind_kph": 0,
                            "wind_degree": 0,
                            "wind_dir": "string",
                            "pressure_mb": 0,
                            "pressure_in": 0,
                            "precip_mm": 0,
                            "precip_in": 0,
                            "humidity": 0,
                            "cloud": 0,
                            "feelslike_c": 0,
                            "feelslike_f": 0,
                            "windchill_c": 0,
                            "windchill_f": 0,
                            "heatindex_c": 0,
                            "heatindex_f": 0,
                            "dewpoint_c": 0,
                            "dewpoint_f": 0,
                            "will_it_rain": 0,
                            "chance_of_rain": 0,
                            "will_it_snow": 0,
                            "chance_of_snow": 0,
                            "vis_km": 0,
                            "vis_miles": 0,
                            "gust_mph": 0,
                            "gust_kph": 0,
                            "uv": 0,
                            "air_quality": {
                                "co": 0,
                                "no2": 0,
                                "o3": 0,
                                "so2": 0,
                                "pm2_5": 0,
                                "pm10": 0,
                                "us-epa-index": 0,
                                "gb-defra-index": 0
                            }
                        }
                    ]
                }
            ]
        },
        "alerts": {
            "alert": []
        }
    }
    
    ```
    
- Indicaciones
    
    ## Indicaciones
    
    Dados unas geocordenadas se pintan en un mapa.
    
    ### Url
    
    `https://image.maps.ls.hereapi.com/mia/1.6/mapview?apiKey={{api_key}}&ctr=&z=18&poi=&w=600&h=600&ml=es&ppi=200`
    
    | Variable | Descripción |
    | --- | --- |
    | apiKey |  |
    | ctr | Listado de geolocalizaciones separadas por coma. |
    | w | Anchura de la imagen. |
    | h | Altura de la imagen. |
    | ml | Idioma. |
    | ppi | Resolución de la imagen. |
    | z | Zoom sobre la localización. |
    
    ### Resultado
    
    ![Untitled](API-REST%20dc5793f6615f4b2ea14582aa7a65d007/Untitled.png)
    

# Tiempo

---

- Tiempo
    
    ## Tiempo
    
    Dados unas geocordenadas se obtiene la informacion meteorológica.
    
    ### Url
    
    `https://api.weatherapi.com/v1/forecast.json?key=***&q=***&days=***&aqi=yes&alerts=yes`
    
    | Variable | Descripción |
    | --- | --- |
    | apiKey |  |
    | q | Valor, ciudad, código postal, longitud/latitud. |
    | days | Número de días de los que se pretende obtener el resultado |
    | aqi | Altura de la imagen. |
    | alerts | Pronóstico desglosado en horas. |
    
    ### Resultado
    
    ```json
    {
        "routes": [
            {
                "id": "String",
                "sections": [
                    {
                        "id": "String",
                        "type": "String",
                        "actions": [
                            {
                                "action": "String",
                                "duration": 0,
                                "length": 0,
                                "instruction": "String",
                                "offset": 0,
                                "direction": "String",
                                "exit": 0
                            }
                        ],
                        "departure": {
                            "time": "String",
                            "place": {
                                "type": "String",
                                "location": {
                                    "lat": 0.0,
                                    "lng": 0.0
                                },
                                "originalLocation": {
                                    "lat": 0.0,
                                    "lng": 0.0
                                }
                            }
                        },
                        "arrival": {
                            "time": "String",
                            "place": {
                                "type": "String",
                                "location": {
                                    "lat": 0.0,
                                    "lng": 0.0
                                },
                                "originalLocation": {
                                    "lat": 0.0,
                                    "lng": 0.0
                                }
                            }
                        },
                    }
                }
            }
        ]
    }
    ```