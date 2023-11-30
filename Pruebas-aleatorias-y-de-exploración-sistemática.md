Para las pruebas aleatorias utilizamos la herramienta de Monkey que esta incluida en el SDK de Android, para este caso lo realizamos bajo un emulador de un dispositivo Android.

Para nuestro proyecto, lo primero que se hizo generar el APK, luego instalamos el emulador del dispositivo Android para instalar dicho APK, una vez instalada la aplicación mediante el comando: adb shell monkey -p com.example.test -v 100
Con este comando generamos 100 interacciones aleatorias del Monkey sobre la aplicación, el resultado de la prueba fue el siguiente:

<img width="960" alt="image" src="https://github.com/johabeltran88/appsMoviles_Miso/assets/31005950/8f881182-96ca-4678-b536-224c2a323a53">

Acá se puede ver como el Monkey corrió sin ningún problema y cuando se ejecutó no detecto ningún fallo. También se puede identificar los eventos que realizo sobre la aplicación y en la parte del emulador o dispositivo se evidencia como interactúa con el mismo.
