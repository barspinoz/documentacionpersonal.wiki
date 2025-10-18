En GNU+Linux y otros sistemas operativos se pueden convertir vídeos en archivos `.gif`. He aquí como.

### Lista de herramientas

+ Grabador de vídeo (el de tu preferencia)
+ mplayer
+ ImageMagick

### Procedimiento

Recomiendo trabajar sobre una carpeta específica para el archivo `.gif`.

1. Primero grabamos el vídeo y ejecutaremos el siguiente comando:

`mplayer -ao null <nombre del video> -vo jpeg:outdir=output`

Este comando convertirá el vídeo en un montón de imágenes. Entre más dure el vídeo, más se va a tardar en terminar el comando.

2. Después ejecutar el siguiente comando:

`convert output/* output.gif`

Este comando convertirá todas las imágenes del paso anterior en el archivo `.gif`.

Y listo. Tenemos un archivo `.gif` creado a partir de un vídeo.

### REFERENCIAS

https://unix.stackexchange.com/questions/35282/convert-ogv-video-to-gif-animation