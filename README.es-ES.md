

Análisis
--------

Nota: Se ha añadido una versión parcheada del original que funciona sin conexión a bandarchor.zip. Para descifrar los archivos encriptados con ella, utilice la versión parcheada de unlock.exe (que utiliza una clave nula).

El ejecutable original se descifra y descomprime a sí mismo. Puede detectar un entorno en caja de arena (por ejemplo, VMWare) y se termina a sí mismo. Descifra su carga útil (un ejecutable empaquetado con UPX 3.08) utilizando código VB5, lo que tarda entre 10 y 20 segundos. A continuación, se termina y crea otro proceso. Este ejecutable está escrito en Delphi.

Las funciones de interés se encuentran aproximadamente desde 0x495000 hasta 0x49E000.

Primero se copia a sí mismo en la carpeta de inicio de Windows. Luego genera una cadena aleatoria de 10 dígitos, el id, y construye una cadena de consulta a partir de este, el nombre del equipo, un número codificado y el sufijo del archivo que comprende el id y la dirección de correo electrónico del autor del malware. Por ejemplo:

> number=31&id=4361716884&pc=FOOBAR&tail=.id-4361716884_europay@india.com

Las direcciones de correo electrónico encontradas en otras variantes incluyen fud@lycos.com y fudx@lycos.com.

Esta cadena de consulta se envía a viber-club.ru/script.php y viber-club.ru/wp-admin/script.php. El sitio web está caído y el servidor devuelve un 403 (Prohibido). Continúa intentando contactar con el servidor, aparentemente esperando recibir una clave de cifrado de 32 bytes (posiblemente AES-256) antes de poder continuar. No realizará ninguna modificación en el ordenador hasta que reciba una respuesta 200 (Aceptar).

Incluso después de suplantar la respuesta o omitir la verificación, el malware permanece inactivo y finaliza en una llamada a WaitMessage. Si su ventana oculta se hace visible, vemos la imagen del rescate y campos que se parecen a los de la herramienta unlock.exe, y el programa entra en un bucle de mensajes sin respuesta.

Hay una verificación adicional del contenido de un búfer poblado desde el cuerpo de la respuesta HTTP. Si está vacío, permanece latente. Si se omite la verificación, se activa el cryptolocker.

A continuación, busca en los directorios de usuario (es decir, no Windows, Archivos de programa, etc.) archivos con estas extensiones:

.113, .1cd, .3gp, .73b, .a3d, .abf, .abk, .accdb, .arj, .as4, .asm, .asvx, .ate, .avi, .bac, .bak, .bck, .bkf, .cdr, .cer, .cpt, .csv, .db3, .dbf, .doc, .docx, .dwg, .erf, .fbf, .fbk, .fbw, .fbx, .fdb, .gbk, .gho, .gzip, .iv2i, .jpeg, .jpg, .key, .keystore, .ldf, .m2v, .m3d, .max, .mdb, .mkv, .mov, .mpeg, .nbd, .nrw, .nx1, .odb, .odc, .odp, .ods, .odt, .old, .orf, .p12, .pdf, .pef, .ppsx, .ppt, .pptm, .pptx, .pst, .ptx, .pwm, .pz3, .qic, .r3d, .rar, .raw, .rtf, .rwl, .rx2, .sbs, .sldasm, .sldprt, .sn1, .sna, .spf, .sr2, .srf, .srw, .tbl, .tib, .tis, .txt, .wab, .wps, .x3f, .xls, .xlsb, .xlsk, .xlsm, .xlsx, .zip

Cifra hasta 30.000 bytes del encabezado de cada archivo y almacena el número de bytes cifrados en los primeros 4 bytes (agregando los bytes sobrescritos al final del archivo).

Con el búfer de claves vacío, la clave efectiva es de 32 bytes ceros.

Rellenar el búfer de claves en unlock.exe con el mismo valor descifra correctamente los archivos cifrados de esta manera.

Cuando todos los archivos están bloqueados, el fondo de pantalla se establece en la imagen del rescate (fud.bmp). El malware luego se elimina a sí mismo.



Recuperación de claves
------------

La clave no se persiste en el disco. Si el cifrado se interrumpe, se generará un nuevo id en la siguiente ejecución y continuará con una nueva clave obtenida del servidor (ignorando los archivos ya cifrados con la extensión .com).

No parece borrarse de la memoria, por lo que la recuperación de la clave puede ser posible en una máquina que aún no se haya apagado desde la infección.


Recuperación de archivos
-------------

[BandarChor](https://www.f-secure.com/weblog/archives/00002795.html) parece cifrar solo los primeros 30.000 bytes de los archivos, por lo que es posible recuperar algunos datos sin la clave. Ver: https://github.com/tamamshud/BandarChorFileRestorer


Programa de desbloqueo
--------------

unlock.exe es la herramienta de descifrado para el malware cryptolocker BandarChor. Se envía a las víctimas después del pago del rescate junto con una clave/contraseña.

Aunque no se observó ningún comportamiento malicioso, se debe considerar inseguro ejecutarlo fuera de un entorno en caja de arena sin conexión (por ejemplo, Sandboxie). Además, no hay validación de claves y los archivos bloqueados se sobrescriben.

Si paga el rescate y ejecuta esta herramienta, asegúrese de ejecutarla en un entorno de pruebas (sandbox) para garantizar que los originales no se sobrescriban, ya que ingresar incorrectamente la clave cifraría doblemente los archivos y haría que la recuperación sea muy difícil.


En el campo ID, ingrese la extensión completa: por ejemplo, ".id-1029384756_fudx@lycos.com". El campo de contraseña/clave permite cualquier número de caracteres, pero solo los primeros 32 parecen utilizarse. Establezca el directorio en la raíz de la unidad (por ejemplo, C:\) para descifrar todos los archivos.
