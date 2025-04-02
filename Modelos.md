Modelos para predecir el tiempo de espera de un avión en un punto de espera determinado (e información adicional como el tipo de avión)

**1.** Tomamos al secuencia de los últimos tiempos de espera desde ese punto. (entrenaríamos diferentes modelos para cada punto de espera)

**2.** Avión + número orden en la cola, 

avión anterior (tipo, tiempo que ha pasado de su despegue), 

cola aviones -> [tipos, orden llegada]

**3.** Tener varias columnas para:
- Representar los últimos aviónes despegados de cada tipo (último_pesado, último_ligero)
- Columnas para representar los siguientes puntos de espera, teniendo en cuenta si están ocupados o libres

Ejemplo de entrada:
hora_parado, ultimo_despegue_ligero, ultimo_desp_pesado, punto_A_ocupado, punto_B_ocupado
10:12, 10:00, 09:59, 1, 0

**4.**
Ejemplo de entrada
hora_primer_parado, hora_ultimo_parado, tiempo_parado(resta), icao, punto_espera, hora_despegue, tiempo_hasta_despegue_desde_1er_parado, tiempo_hasta_despegue_desde_ultimo_parado, punto_cercano_1_ocupado (usar binaria o double para el tiempo), punto_cercano_2_ocupado, punto_cercano_3_ocupado


