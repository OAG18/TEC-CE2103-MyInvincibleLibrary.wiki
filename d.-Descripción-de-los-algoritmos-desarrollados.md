## loadImage(String ruta)
***
Este algoritmo lo que hace es tomar una imagen de la ruta especificada y partirla en tres partes del mismo tamaño (en pixeles) 

***
##  saveImages()
***
El algoritmo se usa para guardar las partes de la imagen donde corresponda, segun el RAID5. Esto quiere decir que la paridad se debe guardar de manera distribuida por todos los discos. En este caso se usa un contador de la paridad para ver donde se tiene que guardar, si el contador es 4, la paridad se guarda en el disco 4 y las partes de la imagen se reparten entre los otros tres discos, si el contador es 3, la paridad se guarda en el disco 3 y las partes de la imagen se distribuyen entre los otros discos. Así se guardan sucesivamente hasta llegar al disco 1 para luego reiniciar el contador en 4.

***
## bytesToimage(int id, int name, int piece)
***
Básicamente este algoritmo sirve para pasar un arreglo de bytes a una imagen.Para este algoritmo se recibe un id que funciona para saber que acción debe de realizar, el nombre de la imagen y la pieza que se está manejando (1, 2 ó 3)

***
