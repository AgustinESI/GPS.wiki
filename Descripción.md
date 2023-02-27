# Descripción del sistema

El sistema esta formado por 4 diferentes módulos:

- Generación de una ruta. Teniendo en cuenta la localización actual insertamos el lugar de destino.
- Tiempo, calcula el tiempo de la localización actual o de una seleccionada.
- Galería, calcula la posición y dirección de una imagen seleccionada desde la galeria.
- Gasolineras, búsqueda de las gasolineras por proximidad en función de la localización actual.

## Ruta

---

En la pestaña de ruta, en un primer momento comprueba si está habilitada geolocalización del teléfono y si tiene permisos para poder usar la localización, una vez confirmadas se calcula la localización actual, rellenando los datos de la parte superior.

Si en el buscador introducimos una dirección se realizará un cálculo proporcionando las posibles soluciones a la búsqueda introducida. Una vez seleccionada en el desplegable la dirección que más se aproxima se realizan los siguientes cálculos:

- El tiempo estimado que se tarda en llegar.
- Listado de todas las indicaciones necesarias para llegar al destino.
- Imagen de la ruta desde el inicio hasta el punto definido como destino.

![1](https://user-images.githubusercontent.com/73068658/221570275-d58118ac-21c7-4f41-944b-f982f2101f6b.jpg)

Cálculo de la localización actual, se introduce el destino.
![2](https://user-images.githubusercontent.com/73068658/221570361-7fc83611-341a-4499-bdcb-4493deceadc4.jpg)
![4](https://user-images.githubusercontent.com/73068658/221570380-aa1de82b-bc46-457b-ada8-e703b0d8963c.jpg)
![3](https://user-images.githubusercontent.com/73068658/221570399-d600757e-da5e-4f56-bf1e-2cc31fd18c61.jpg)


Se calcula las indicaciones para llegar al destino y hora estimada de llegada.

![2.jpg](Descripcio%CC%81n%20del%20sistema%20345bdba2513a4761a87522226bdf6fbc/2.jpg)

Se realiza la busqueda del destino y se proporcionan diferentes soluciones.

![3.jpg](Descripcio%CC%81n%20del%20sistema%20345bdba2513a4761a87522226bdf6fbc/3.jpg)

Fin de las indicaciones y generación del mapa de la ruta desde el inicio hasta el punto definido.

## Tiempo

---

Cuando entramos en la pestaña del tiempo al igual que pasa en la pestaña de ruta se comprueba que tenemos la localización encendida. Entonces muestra el tiempo y el pronóstico del día de hoy de la localización actual, aunque se puede realizar búsquedas de un lugar concreto.

![7.jpg](Descripcio%CC%81n%20del%20sistema%20345bdba2513a4761a87522226bdf6fbc/7.jpg)

- En la parte superior se muestra la ciudad/localización.
- A continuación un búscador donde poder introducir diferentes ciudades.
- En el centro de la pantalla se muestra la temperatura en grados celcius.
- Al final de la pantalla un listado en formato horizontal con el pronostico para las proximas horas, desglosado por horas, grados y velocidad del viento en kilometros hora.

## Gasolineras

---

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

![6.jpg](Descripcio%CC%81n%20del%20sistema%20345bdba2513a4761a87522226bdf6fbc/6.jpg)

Localización actual y listado de gasolineras por proximidad. Por defecto el rango de búsqueda es de 10

![5.jpg](Descripcio%CC%81n%20del%20sistema%20345bdba2513a4761a87522226bdf6fbc/5.jpg)

Mapa con todas las gasolineras.