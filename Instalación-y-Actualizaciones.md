> **Fork no oficial:** esta página viene de la wiki oficial de EmuELEC y describe sus imágenes. Las imágenes de este fork tienen otros nombres y están en [releases](https://github.com/josemarprete/EmuELEC-amlogic-no/releases). Sigue la guía [How to install](How-to-Install) (en inglés). No uses la actualización integrada: descarga las versiones oficiales.

EmuELEC **solamente** funciona en dispositivos Amlogic S905, S912, S905x2, S905x3, S922x, A311D y GameForce y Odroid Go Advance.

Tambien pueden ver un video en españols aqui: https://www.youtube.com/watch?v=EcrtBBQoq-Q

# Cómo instalar

1. Baja la imagen que corresponde a tu dispositivo, si no existe una imagen exacta para tu dispositivo utiliza la versión genérica
* EmuELEC-Amlogic.aarch64-x.x.x-generic.img.gz es para dispositivos S905/S912 (**Aviso:** S912 dejo de tener soporte a partir de EmuELEC 4.0) 
* EmuELEC-Amlogic-ng.aarch64-x.x.x-generic.img.gz es para dispositivos S905x2,S905x3 S922x/A311D (nota el `ng` en el nombre)  
* EmuELEC-OdroidGoAdvance.aarch64-x.x.x-odroidgo2.img.gz es para dispositivos Odroid Go Advance / Odroid Go Super
* EmuELEC-GameForce.aarch64-x.x.x-chi.img para la GameForce Chi

2. Utiliza la tarjeta SD más rápida que puedas obtener, ¡ya que esto hace mucha diferencia! No todas las tarjetas son iguales e impactara bastante cuanto tiempo tarda en arrancar EmuELEC o incluso con algunos ROMs grandes (como los isos) cuando haya operaciones de lectura/escritura. Después utiliza Win32DiskImager (o algún programa similar, como Etcher, pero ten en cuenta Etcher ha tenido varios problemas para flashear imágenes) para grabar la imagen a la tarjeta SD. 

3. Una vez que la imagen haya sido grabada, si estas usando la versión genérica asegúrate de utilizar el DTB correcto para tu dispositivo,  puedes encontrarlos en el directorio llamado  "device_trees" en la raíz de la tarjeta que acabas de grabar.

**¡NO UTILICES NINGUN OTRO DTB DE CUALQUIER OTRO DISTRO!**

Ejemplo de algunos DTBs :
| Amlogic | DTB |
| --- | --- |
| S905 | p200/p201 |
| S905X | p212 |
| S905D | p230/p231 |
| S905W | p281 |
| S912 | q200/q201 |
| S905X3 | sm1 |
| S905X2 | g12a |
| S922/A311D | g12b |

Otros datos que complementa el dtb son:
| Complemento | DTB |
| --- | --- |
| RAM (G=Gigabyte) | 1G/2G/3G/4G |
| Ethernet Gigabit | 1Gbit |
| Ethernet 100 | -No pone nada- |


Es decir, que si tienes por ejemplo un tvbox con **S905x3 con 4gb de ram y gigabit** el dtb seria **sm1_s905x3_4g_1gbit**. Pero si fuera un **s905 con 1gb de ram y ethernet de 100** podría ser el **gxbb_p200_1G o gxbb_p201_1G**.

**Nota:** Usando Android puedes darte una idea de qué DTB necesitas, usando el Terminal Emulator escribe esto `cat /proc/device-tree/amlogic-dt-id` no te dirá el DTB exacto pero será muy similar con ello podrás deducir con facilidad cuál es el que necesitas.   

También puedes intentar buscar tu dispositivo en esta lista: https://pastebin.com/MzcGntYB

Ahora que ya sabes cuál es tu DTB cópialo a la raíz de tu tarjeta SD y renómbralo a `dtb.img` sobrescribiendo el que ya existe (en caso de que exista). 

4. **OPCIONAL**  Desde EmuELEC 4.2 se permite decidir el tipo de formato que tenga la partición EEROMS (Partición donde se aloja las roms), para mas información: https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Seleccion-de-sistemas-de-ficheros-para-EEROMS

5. Introduce tu tarjeta SD al dispositivo, si es la primera vez que ejecutas EmuELEC es necesario que presiones el botón de “reset” antes de encender tu dispositivo, (algunas veces llamado recovery) que en muchos casos se encuentra por la parte de abajo. Utiliza un palillo, presiona el botón y conecta el dispositivo a la fuente de alimentación. 
6. Esperamos un poco a que se expandan las particiones, el dispositivo se reiniciará y si todo salió bien, verás el video de introducción seguido por una pantalla que te dejará configurar tu control (mando/gamepad). 

**NOTA:** Dependiendo de la velocidad de tu tarjeta y algunos otros factores, en algunas ocasiones la expansión de las particiones puede ser muy lenta. Por lo que se recomienda que la SD como mínimo clase 10.

## Fallos Comunes
1. Mi tvbox al intentar iniciar EmuELEC se queda con una pantalla negro, aunque he puesto el DTB que debía ser.

Cuando el tvbox se queda con la pantalla en negro, suele pasar por que hemos metido el DTB que no era o que lo hemos renombrado incorrectamente.

2. ¿DTB incorrecto?

Puede ser que hayas metido el DTB incorrecto, porque el vendedor te ha vendido el TvBOX con la RAM falseada o con un procesador diferente al indicado en el anuncio de compra. A continuación, os dejaremos dos tutoriales para comprobar ambas cosas.

**Comprobación procesador:** https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Comprobaci%C3%B3n-Procesador

**Comprobación RAM:** https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Comprobar-Ram-Tvbox

3. ¿DTB mal renombrado?

Aunque no lo parezca, es uno de los errores mas comunes al instalar EmuELEC. Suele pasar, porque tenemos en Windows la opción de `ocultar extensiones conocidas` activada. Provocando que sin querer, renombremos el fichero DTB a `dtb.img.img`, provocando que EmuELEC no encuentre el fichero y no pueda iniciar. Por lo que tendremos que desactivar en Windows la opción de "ocultar extensiones conocidas" y volver a renombrar el fichero correctamente a `dtb.img`. La opción en Windows 10, la podemos encontrar en `Panel de Control`->`Opciones del explorador de archivos`->`Ver` y buscamos `Ocultar las extensiones de archivo para tipos de archivos conocidos`, la deseleccionamos y presionamos a `Aplicar`, para que los cambios surjan efecto.

# Como Actualizar Manualmente
**Aviso:** Desde EmuELEC 3.x no se puede actualizar a EmuELEC 4.x directamente. Por lo que tendrás que realizar una instalación limpia.
1. Comprueba si hay una versión mas reciente de EmuELEC en su pagina: https://github.com/EmuELEC/EmuELEC/releases
2. Descarga el fichero `.tar` de la versión mas reciente, que sea compatible con tu dispositivo (Sin descomprimirlo) y la transfiéres a tu dispositivo mediante Samba (`//EmuELEC/Update`) o SFTP (`/storage/.update`). Si usas Linux, puedes copiar la actualización directamente en el directorio `.update` de la SD.
3. Luego de que hayas pasado la actualización. Te vas al dispositivo con EmuELEC y en el menú principal pulsas `Start`, provocando que se abra el Menú principal de EmulationStation.
4. Muévete a `EmuELEC Setting` -> `Zona De Peligro` -> `Restablecer Configuraciones De EmuELEC`. Te saldrá una advertencia, indicándote el proceso que va a realizar y pulsamos a "Si"
5. El dispositivo se reiniciara y tendrás que esperar a que se termine de actualizar.

**Recuerda:**
* EmuELEC-Amlogic.aarch64-x.x.x.tar para Amlogic S905 y variantes.
* EmuELEC-Amlogic-ng.aarch64-x.x.x.tar para Amlogic S905x2,S922x/A311D y variantes
* EmuELEC-OdroidGoAdvance.aarch64-x.x.x.tar para Odroid Go Advance

# Pandora's Key 7 

Si tienes un Pandora's Key 7 (Amlogic S912) puedes leer este tutorial:
http://www.emuline.org/topic/1436-tuto-modding-of-s912-based-pandora%C2%B4s-key-7-treasure-3d-and-clones/
