---
name: estrella-studio
description: "Guía en español para usar Estrella Studio con proyectos .estrella. Úsala para animar capas, crear claves, dibujar, vincular música, adaptar una escena a Shorts 9:16 y exportar MP4 horizontal o vertical."
---

# Estrella Studio

Identifica si el usuario dispone del editor, de un proyecto editable o solo del video. Esta skill guía el trabajo en el editor. Si solo hay un MP4, explica que las capas originales no se recuperan desde el video. Si no puedes controlar el editor, entrega los pasos y distingue las acciones pendientes de las realizadas.

## Preparar la escena

1. En Mac, usa Archivo → Abrir ejemplo Brisa, Abrir… para un .estrella o Nuevo para un lienzo vacío.
2. Usa Archivo → Guardar como… antes de modificar el original. Conserva una copia por encuadre.
3. En Inspector → Lienzo selecciona 16:9 para 1920 × 1080 o 9:16 para 1080 × 1920. La edición de referencia trabaja a 30 fps. Al pasar a vertical revisa los bordes y la trayectoria completa. El encuadre cambia sin seguir automáticamente al sujeto.
4. Identifica la capa en Capas. Usa el ojo para comprobar qué contiene. Con la flecha arrastra la capa seleccionada. Con el lápiz crea trazos en capas nuevas. Ajusta color y grosor antes de dibujar.

## Ejercicio con Brisa

Selecciona Globo. Al inicio, pulsa K si aún no hay una clave. K elimina la clave si ya existe. Avanza hasta los dos segundos (60 fotogramas desde el inicio) y desplaza el globo hacia arriba y a la derecha. Ajusta Giro y Escala en el Inspector. La edición crea una clave automáticamente. Reproduce con Espacio y vuelve al segundo uno para comprobar la interpolación. Para terminar el gesto, avanza hasta el segundo cuatro y usa Restablecer pose. Esto restablece la transformación añadida en ese instante y conserva el movimiento base.

Para sincronizar una acción con un golpe musical, multiplica el tiempo en segundos por 30 y redondea al fotograma más cercano. Coloca una clave de preparación antes del golpe y otra de reposo después. Si el movimiento se ve brusco, separa las claves y reduce el desplazamiento.

## Guardar y comprobar

- Usa Vincular audio y escucha la entrada. Guarda el archivo de audio junto al proyecto. Al volver a abrirlo, vincula de nuevo el audio externo. Brisa utiliza su propia pista incluida.
- Guarda con ⌘S. Si cometiste un error, usa ⌘Z y para rehacer ⌘⇧Z.
- Pulsa Exportar MP4 y usa un nombre distinto por formato. Abre el resultado y revisa inicio, punto medio, final y sincronía. Si hay ffprobe, comprueba las pistas con `ffprobe -v error -show_entries stream=codec_name,width,height,avg_frame_rate,duration "video.mp4"`.
- Informa del archivo obtenido, dimensiones, duración y audio solo si lo verificaste. No prometas exportación 4K, 60 fps ni compatibilidad con otras ediciones sin comprobarlas.
