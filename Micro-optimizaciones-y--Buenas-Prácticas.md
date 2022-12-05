Micro-optimizaciones y Buenas Prácticas

Las microoptimizaciones realizadas en este sprint corresponden a la eliminación de invocaciones de librerías no utilizadas, eliminación de asignaciones innecesarios. Se observan cambios en 19 archivos del proyecto:

![image](https://user-images.githubusercontent.com/99517148/205568325-c138c0bf-819f-4921-9ad1-5f338987a3b6.png)


Un ejemplo de estas optimizaciones es el archivo AlbumItemFragment.kt en el cual se evidencia la eliminación de asignaciones innecesarias en las líneas 50, 88 y eliminación de librería Log sin utilizar en la línea 5.

![image](https://user-images.githubusercontent.com/99517148/205568366-6fefd3c4-0bf4-4107-bf4f-3840704efda6.png)

También se evidencia el uso de buenas prácticas para mejoras el desempeño tales como el uso de callbacks, corrutinas, además de evitar asignaciones innecesarias, manejo de ANRS; esto lo podemos ver las clases TrackRepository, AlbumRepository, AlbumViewModel, entre otros.

![image](https://user-images.githubusercontent.com/99517148/205568401-6c5e4508-478c-40b9-b48c-60c199c78888.png)

![image](https://user-images.githubusercontent.com/99517148/205568422-eec54016-b6e4-4432-a27d-917fb5ed02ab.png)

![image](https://user-images.githubusercontent.com/99517148/205568449-9eb76eaf-8b52-4372-8138-221c1c90a84d.png)

Por último se realizaron prácticas de accesibilidad para la creación de álbumes y canciones

![image](https://user-images.githubusercontent.com/99517148/205588457-b6877883-2412-43f8-bf34-d98a374326e0.png)



