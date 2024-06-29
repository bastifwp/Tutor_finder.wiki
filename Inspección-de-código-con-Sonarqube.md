# Comentario al margen

Se subió el repositorio de github a la plataforma soundcloud.io, al realizar pruebas notamos que no se puede obtener el resúmen del estado anterior, por lo cual no pudimos recuperar el resúmen de issues de la iteración 0,  sin embargo obtuvimos el gráfico de issues entre la iteración 0 y 1:

![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/99b0f47c-c371-4191-9991-e33a511c4790)

La issue que se solucionó para pasar a la iteración 1 fue la siguiente (estaba repetida):

![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/572ee370-21dd-42f0-9abd-85be99d896d4)

El problema consistía que la constraseña para la base de datos estaba especificada en un comentario del script frontend.py.
Como solución ante la issue anterior se eliminó el comentario.

# Iteración 1
La inspección de código indicó lo siguiente:
![Proyecto_apprende_V1](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/964ceb05-8ee3-44d0-8885-8db169fced22)

## Selección de Issues

### Issue 1
Analizando, se determinaron que las issues prioritarias de acuerdo con los requesitos del cliente son las siguientes:
![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/cba170c4-c866-4783-9113-b79bf8e99099)

Se selecciona lo anterior debido a que el cliente solicita que la plataforma sea segura y sólo accecible por el equipo de apprende, en caso de que accedan al código y obtengan la key de la API google se podría obtener información de las busquedas que realiza el equipo, pudiendo incluso contactar al tallerista aunque no pertenezcan al equipo.

Como solución para lo anterior se propone un archivo txt (el cual no se subirá al repositorio) que tenga las claves de las apis.

