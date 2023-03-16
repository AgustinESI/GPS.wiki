# Descripción del sistema

# Arquitectura

Los principales componentes son:

- **Dispositivo móvil**: Este es el dispositivo utilizado por el usuario para acceder al sistema de localización. Puede ser un teléfono inteligente, una tableta u otro dispositivo móvil con capacidad de conexión a internet y GPS. Al usar un teléfono móvil en lugar de un emulador que proporciona el propio android studio facilita la captura de localizaciones reales, el emulador la simula.
- **API REST**: La API REST es el mecanismo utilizado para la obteción de los datos de las rutas, del tiempo…
- **Aplicación móvil**: La propia aplicación desarrollada para que el usuario pueda acceder al sistema de localización.

No se utilzian servidores ni base de datos ya que todos los datos se obtienen directamente de las ya mencionadas API REST.

# Software

El sofware usado para el desarrollo de la aplicación es:

- **Android Studio** `2022.1.1`: Para el desarrollo de la aplicación en android.
- **Visual Studio Code** `1.75.1`: Como editor de texto auxiliar para agilizar la codificación del sistema.
- **Postman** `v10.10.3` : Para el desarrollo de las llamadas en postman.

# Módulos

El sistema esta formado por 5 diferentes módulos:

- **Generación de una ruta**. Teniendo en cuenta la localización actual insertamos el lugar de destino.
- **Tiempo**, calcula el tiempo de la localización actual o de una seleccionada.
- **Galería**, calcula la posición y dirección de una imagen seleccionada desde la galeria.
- **Gasolineras**, búsqueda de las gasolineras por proximidad en función de la localización actual.
- **Trayecto**, calcula la ruta recorrida de forma física.

## **Generación de una ruta**


En la pestaña de ruta, en un primer momento comprueba si está habilitada geolocalización del teléfono y si tiene permisos para poder usar la localización, una vez confirmadas se calcula la localización actual, rellenando los datos de la parte superior.

Si en el buscador introducimos una dirección se realizará un cálculo proporcionando las posibles soluciones a la búsqueda introducida. Una vez seleccionada en el desplegable la dirección que más se aproxima se realizan los siguientes cálculos:

- El tiempo estimado que se tarda en llegar.
- Listado de todas las indicaciones necesarias para llegar al destino.
- Imagen de la ruta desde el inicio hasta el punto definido como destino.


| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221951874-f5003197-23a8-4707-973c-8bb28c0782cc.jpg" width="230" height="488"/></p> | <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221952509-8b6838ca-2923-4647-85a8-b0f0066cff12.jpg" width="230" height="488"/></p> |
| :--:                                                                                                                                                              | :--:                                                                                                                                                              |
| *Cálculo de la localización, se debe introducir el destino para poder comenzar*                                                                                                      | *Se calcula las indicaciones para llegar al destino y hora estimada de llegada.*                                                                                  |

| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221952516-dd165c33-94c0-4c62-a9cf-a8e330376f6b.jpg" width="230" height="488"/></p> | <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221952513-f85f6816-a6dd-4567-b69f-a807a040b48f.jpg" width="230" height="488"/></p> |
| :--:                                                                                                                                                              | :--:                                                                                                                                                              |
| *Se realiza la búsqueda del destino y se proporcionan diferentes soluciones.*                                                                                     | *Generación del mapa de la ruta desde el inicio hasta el punto definido.*                                                               |

## Tiempo

Cuando entramos en la pestaña del tiempo al igual que pasa en la pestaña de ruta se comprueba que tenemos la localización encendida. Entonces muestra el tiempo y el pronóstico del día de hoy de la localización actual, aunque se puede realizar búsquedas de un lugar concreto.


<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221953792-b9fb4174-e7bb-4cde-bac6-8466a2ddc20c.jpg" width="230" height="488"/></p> |
|:--:|
| *Módulo del tiempo* |

</div>

- En la parte superior se muestra la ciudad/localización.
- A continuación un buscador donde poder introducir diferentes ciudades.
- En el centro de la pantalla se muestra la temperatura en grados celcius.
- Al final de la pantalla un listado en formato horizontal con el pronóstico para las próximas horas, desglosado por horas, grados y velocidad del viento en kilómetros hora.

## Gasolineras

Al igual que ocurren en el resto de apartados se comprueba que se tenga la localización activada y que la aplicación tenga permisos sobre esta. En función de la localización actual se comprueban las gasolineras próximas.

Mediante el uso de la **fórmula** **del semiverseno** y las coordinadas actuales y las coordenadas de destino (las gasolineras) se calcula la distancia y se comprueba si la distancia es menor a la definida (por defecto se buscan las gasolineras menores a 10 Km), se representa con el siguiente fragmento de código:

```java
// Método main que lanza la aplicación
public static void main(String[] args) {

		// Listado de coordenadas (gasolineras)
		List<String> list = ...
		
		// Coordenadas iniciales
		double lat1 = 0.0000;
		double lon1 = -0.0000;
		
		double maxDistance = 10; // Máxima distancia en km

		for (String location : list) {
			
			String[] chain = location.split(",");
			
			double lat2 = Double.parseDouble(chain[0]);
			double lon2 = Double.parseDouble(chain[1]);
			double distance = haversine(lat1, lon1, lat2, lon2);
			if (distance <= maxDistance) {
				System.out.printf("%f,%f,\n", lat2, lon2);
			}
		}
	}

// Fórmula del semiverso
public static double haversine(double lat1, double lon1, double lat2, double lon2) {
		double dLat = Math.toRadians(lat2 - lat1);
		double dLon = Math.toRadians(lon2 - lon1);
		lat1 = Math.toRadians(lat1);
		lat2 = Math.toRadians(lat2);

		double a = Math.pow(Math.sin(dLat / 2), 2) + Math.pow(Math.sin(dLon / 2), 2) * Math.cos(lat1) * Math.cos(lat2);
		double c = 2 * Math.asin(Math.sqrt(a));
		return R * c;
	}
```

Se muestra la siguiente información:

- Precio de la gasolina 95 octanos.
- Precio de la gasolina 98 octanos.
- Dirección de la gasolinera.
- Horario.

- Precio del diésel normal.
- Precio del diésel premium.
- Nombre de la gasolinera.
- Localización actual.

Por defecto se muestran las gasolineras a menos de 10 Km con la posibilidad de aumentar el rango usando el slider. En la parte inferior se muestra un mapa con todas las gasolineras que se han encontrado.

<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221958508-216b6a62-b454-4661-8346-596c63805546.jpg" width="230" height="488"/></p> | <p align="center"><img src="https://user-images.githubusercontent.com/73068658/221958493-c3fa4e26-b75c-4266-8cc2-45b6989c8808.jpg" width="230" height="488"/></p> |
| :--:                                                                                                                                                              | :--:                                                                                                                                                              |
| <p><i>Localización actual y listado de gasolineras por proximidad. <br> Por defecto el rango de búsqueda es de 10.</i></p>                                        | *Mapa con todas las gasolineras.*                                                                                                                                 |

</div>


## Galeria

A diferencia del resto de secciones, en esta no se hace uso de forma directa de la geolocalización actual del sistema, la interfaz consta de:

* Imagen seleccionada.
* Texto donde se representa la localización.
* Botón para abrir la galería.
* Imagen de un mapa que muestra donde fue tomada la imagen.

Abriendo la galería y seleccionando una imagen se recogen los metadatos de ésta y se calcula la localización y un mapa del punto exacto donde ha sido tomada la fotografía.

<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://user-images.githubusercontent.com/73068658/223712782-e244167c-865b-4057-ab0a-c7b74adec19a.jpg" width="230" height="488"/></p> |
|:--:|
| *Módulo de galeria* |

</div>

## Trayectoria

La pestaña consiste en calcular la una trayectoria de forma física, al hacer click en el botón de `Iniciar Ruta` se comienza a calcular la localización cada 15 segundos, una vez pulsado `Detener Ruta` se genera un mapa con la trayectoria seguida.
Para poder realizar esto es necesario la creación de un hilo que de forma secundaria recoja la localización actual que se va guardando en una lista y para terminar se realiza una línea uniendo las localizaciones que se han ido calculando cada 15 segundos. El tiempo debe ser pequeño debido a que si se calcula cada mucho tiempo al realizar el trazado se superpondrá por encima de edificios.




