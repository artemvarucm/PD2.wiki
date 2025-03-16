### Descripción de las variables

Los datos que usamos son mensajes ADS-B de un radar localizado en el Aeropuerto Madrid-Barajas que decodificamos utilizando principalmente esta [guía](https://mode-s.org/1090mhz/index.html).

#### Datos crudos
El dataframe de datos crudos tiene dos columnas:
1. `ts_kafka`: representa el timestamp de cuándo se capturó el dato concreto.
2. `message`: representa el mensaje que se recibió. Está codificado en **base64**.