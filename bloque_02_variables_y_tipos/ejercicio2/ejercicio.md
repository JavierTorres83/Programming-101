# Ejercicio 2: Conversor de tiempo y distancia

## Objetivo
Practicar `//` y `%` para descomponer una cantidad en partes, y conversiones de unidades.

## Consigna
Armar un programa que trabaje con los datos de un viaje.

a. Pedir la distancia en kilómetros (`float`) y la duración en segundos (`int`).
b. Mostrar la duración como horas, minutos y segundos restantes (pista: división entera y `%`).
c. Calcular la velocidad promedio en km/h.
d. Convertir la distancia a metros y a millas (1 milla = 1,609 km).
e. Calcular cuánto tardaría en el mismo viaje a una velocidad que el usuario ingresa, y mostrarlo en horas con decimales.

## Pistas
- 1 hora son 3600 segundos y 1 minuto son 60.
- Primero sacar las horas con `//`, después trabajar con el resto (`%`) para los minutos.
- La velocidad es distancia dividida tiempo, con el tiempo en horas.

## Criterio de "listo"
- [ ] Probar con 7384 segundos: debe dar 2 h, 3 min y 4 s.
- [ ] Todas las conversiones tienen texto que explica qué son y en qué unidad.
- [ ] Puede explicar para qué se usa `%` en el punto b.
