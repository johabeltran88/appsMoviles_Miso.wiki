## Pruebas Unitarias

A continuación se observa la evidencia de la ejecución de las pruebas unitarias para todas las historias de usuario
![MicrosoftTeams-image (3)](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/9a270ee3-c7d1-4008-b7a5-901b143a04e5)

## Pruebas Aleatorias y de exploración sistemática

Para las pruebas aleatorias utilizamos la herramienta de Monkey que esta incluida en el SDK de Android, para este caso lo realizamos bajo un emulador de un dispositivo Android.

Para nuestro proyecto, lo primero que se hizo generar el APK, luego instalamos el emulador del dispositivo Android para instalar dicho APK, una vez instalada la aplicación mediante el comando: adb shell monkey -p com.example.test -v 100
Con este comando generamos 100 interacciones aleatorias del Monkey sobre la aplicación, el resultado de la prueba fue el siguiente:

<img width="960" alt="image" src="https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/8f881182-96ca-4678-b536-224c2a323a53">

Acá se puede ver como el Monkey corrió sin ningún problema y cuando se ejecutó no detecto ningún fallo. También se puede identificar los eventos que realizo sobre la aplicación y en la parte del emulador o dispositivo se evidencia como interactúa con el mismo.

Para las pruebas de exploración sistemática se hizo uso de GCP en una de sus herramientas como lo es Firebase, para esto lo primero que se hizo fue crear un proyecto que llamamos VinilApp el cual tiene la opción de Google Analytics activada, como se ve a continuación:

<img width="936" alt="image" src="https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/9db726eb-841c-471e-8c94-ba5ffe4ec530">

Luego en ese proyecto utilizamos el servicio de TesLab que provee Firebase, en este servicio se pueden realizar diferentes pruebas sistemáticas a juegos móviles, aplicaciones móviles de iOS y Android.  Para este caso específico realizamos una prueba Robo, que es una prueba de reconocimiento aleatorias, donde se exploran las vistas de la aplicación simulando una interacción con un usuario.

La prueba se realizó subido el APK que entregamos en el release-3.0, esta prueba fue satisfactoria, es decir no encontró fallos, ademas de darnos el grafo de exploración que obtuvo en el test. Sin embargo, la aplicación si nos recomendó realizar ciertos ajustes por parte de la accesibilidad, como se ve en la siguiente imagen:

![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/e348c0fd-875e-49d7-8bd0-8921517ec18e)

![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/21e5d60c-e4f6-4739-894e-df65f1348f0b)

![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/4eb4fcc8-cd04-44f4-b53c-5d2028fab093)


