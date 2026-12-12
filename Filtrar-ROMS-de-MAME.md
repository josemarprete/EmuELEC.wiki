Esta es una traducción, de la pequeña guía que compartió el usuario **M1L05**, en el discord de EmuELEC. Puede tener errores de traducción, por lo que se recomienda la guia original, que la puedes encontrar [AQUI](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Filter-MAME-roms)

## Como filtrar las ROMS de MAME y eliminar las que no funcionan.

En el pasado se han utilizado diferentes herramientas para esto, pero actualmente también se puede hacer a través de la exportación de la base de datos de Arcade: http://adb.arcadeitalia.net/lista_mame.php

Nos vamos allí y hacemos una búsqueda aplicando los diferentes filtros (`Additional filters`). Así conseguiremos filtrar todos los juegos que no funcionan y también otras categorías, como pueden ser sus mecánicas o el dispositivo. Dejando solamente los juegos que funcionan de forma correcta.

Después de obtener la lista, la exportamos a `Dettagliato(cvs)` y la importamos a Excel (aunque las hojas de Google también suelen funcionar, para importalo). Usamos Excel para recortar todavía más la lista de ROMS y excluir las que categorías que no necesitamos. (Por ejemplo: consolas, juegos de cartas, mahjong, entre otros...).

Después de terminar, nuestra lista se quedó en más o menos en 4000 juegos, por lo cual es una gran reducción comparado con los 12000 que venían originalmente.

La primera columna del encabezado se listarán los nombres (“name”) de las ROMS, que serán copiados del set completo de juegos. Para ello, utilizaremos la siguiente herramienta: https://retropie.org.uk/forum/topic/17255/arcade-manager-install-overlays-and-manage-roms-in-a-user-friendly-fast-and-cross-platform-gui

Pero para su funcionamiento, tendremos que exportar antes la primera columna del Excel a un archivo csv y lo ejecutaremos en la herramienta. Ya con esto finalmente, solo tendremos los juegos funcionales, sin clones, ni cosas innecesarias.