Los diferentes tipos de preprocesado para los modelos a entrenar, que posiblemente usemos:

**(1) Meteorológicos**
- usando datos meteo
- sin usar datos meteo

**(2) Despegues, aterrizajes, cola**
Predecir el tiempo de espera de un avión
- usando aviones despegados (30 minutos)
- usando aviones en espera
- usando aviones aterrizando
- usando aviones en el aire

**(3) Outliers**
- eliminando outliers
- dejando outliers

**(4) Normalización**
- normalizando la variable respuesta (tiempo de espera)
- sin normalizarla

**(5) Categóricas**
- usando variables categóricas, siendo el radio de pertenencia un hiperparámetro en el pipeline (numero de pista, punto de despegue)
- usando coordenadas (lat, lon de parada y despegue)

**(6) Equilibrio por horas**
- equilibrando el numero de despegues por horas
- dejarlo como está