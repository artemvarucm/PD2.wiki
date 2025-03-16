**El proceso de extracción de los datos**

Se itera fila a fila, quedándonos con despegues de aviones, los cuáles se filtran siguiendo un criterio. Consiste en:
1. Escoger la hora cuándo el avión se ha parado (surface_velocity = 0, sacado siguiendo [esto](https://mode-s.org/1090mhz/content/ads-b/4-surface-position.html)). Si el avión NO ESTÁ en un radio de 50 metros de algún punto de espera (holding points, puntos rojos en la imagen inferior), SE DESCARTA.

2. Escoger la hora cuándo deja de tocar tierra (on_ground = 0, sacado siguiendo [esto](https://mode-s.org/1090mhz/content/ads-b/1-basics.html#tb:transponder_capability)). Si el avión NO ESTÁ en alguna pista de despegue (runways, líneas negras en la imagen inferior), SE DESCARTA.

<img width="300" alt="Grafica puntos de espera" src="https://github.com/user-attachments/assets/2abd6b16-edbd-4778-b71b-d7b6fefa862e" />