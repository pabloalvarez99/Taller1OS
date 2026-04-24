# GUION COMPLETO - Taller N°1 Sistemas Operativos
## 3 Videos para YouTube (max 20 min cada uno)

---

# VIDEO 1: MultiBoot con FDISK y LILO (~15 min)
**Archivo presentacion:** `video1_multiboot.html`

---

## [INTRO - 1 min] (Slide 1)
> "Hola, soy [tu nombre], y en este video voy a presentar la Parte 1 del Taller de Sistemas Operativos. El objetivo es instalar tres sistemas operativos: Linux Slackware, Windows XP y Ubuntu Desktop, en un ambiente MultiBoot usando VirtualBox."

## [OBJETIVOS - 1 min] (Slide 2)
> "Los tres sistemas operativos que vamos a instalar son Slackware, Windows XP y Ubuntu Desktop. Las herramientas clave que usamos son FDISK para particionar el disco, y LILO como gestor de arranque. Todo esto dentro de una máquina virtual VirtualBox."

## [2.1 ESTRUCTURA DE PARTICIONES - 3 min] (Slides 3-5)

### Slide 3 - Diagrama de particiones:
> "Primero veamos cómo quedó la estructura de particiones. Tenemos un disco de 40 GB dividido en 4 particiones primarias:
> - sda1 de 10 GB en NTFS para Windows XP
> - sda2 de 10 GB en ext4 para Slackware
> - sda3 de 15 GB en ext4 para Ubuntu
> - sda4 de 2 GB como swap, compartida entre ambos Linux
>
> Recordemos que con MBR podemos tener máximo 4 particiones primarias."

### Slide 4 - Comando FDISK:
> "Ahora veamos cómo se crearon estas particiones usando el comando fdisk. Ejecutamos `fdisk /dev/sda` y con la opción `n` creamos cada partición. Para la primera, elegimos tipo primaria, número 1, y le damos +10G de tamaño. Luego con `t` cambiamos el tipo a 7 que es NTFS para Windows.
>
> Repetimos el proceso para las demás particiones. Para la última, cambiamos el tipo a 82 que es Linux Swap. Finalmente con `w` escribimos los cambios al disco."

### Slide 5 - Verificación:
> "Con `fdisk -l` verificamos que todo quedó correcto. Aquí vemos las 4 particiones con sus tamaños y tipos correspondientes."

## [2.2 GESTOR DE BOOTEO LILO - 4 min] (Slides 6-8)

### Slide 6 - Orden de instalación:
> "El orden de instalación es muy importante. Windows XP se instala primero porque sobreescribe el MBR. Después instalamos Slackware, configurando LILO en el MBR. Por último Ubuntu, pero sin instalar GRUB en el MBR, solo en su propia partición. De esta forma, LILO queda como gestor principal."

### Slide 7 - Configuración lilo.conf:
> "Este es el archivo `/etc/lilo.conf` de Slackware. Veamos las partes clave:
> - `boot = /dev/sda` indica que LILO se instala en el MBR del disco
> - `prompt` hace que muestre el menú
> - `timeout = 100` son 10 segundos de espera
>
> Luego tenemos tres entradas: una para Slackware con `image` apuntando al kernel, otra para Windows XP usando `other` que le pasa el control al bootloader de Windows en sda1, y otra para Ubuntu con su kernel."

### Slide 8 - Aplicar LILO:
> "Cada vez que modificamos lilo.conf, debemos ejecutar el comando `lilo` para aplicar los cambios al MBR. Con `lilo -q` verificamos que las tres entradas están registradas. El asterisco marca el sistema por defecto."

## [2.3-2.4 DEMOSTRACIÓN MULTIBOOT - 3 min] (Slides 9-10)

### Slide 9 - Menú de arranque:
> "Al iniciar la máquina virtual, LILO muestra este menú con las tres opciones: Slackware, WindowsXP y Ubuntu. Con las flechas seleccionamos y con Enter arrancamos.
>
> Para Linux, LILO carga el kernel directamente. Para Windows, LILO transfiere el control al bootloader de Windows en la partición sda1."

**(AQUÍ CAMBIAR A LA MV Y MOSTRAR EL BOOT REAL)**
> "Ahora voy a mostrar el funcionamiento real en la máquina virtual..."
> [Mostrar el menú LILO arrancando cada SO]

### Slide 10 - LILO vs GRUB (opcional):
> "Una nota rápida: usamos LILO porque es el gestor nativo de Slackware y el enunciado lo requiere. A diferencia de GRUB, LILO necesita re-ejecutarse cada vez que cambia la configuración."

## [CIERRE - 1 min] (Slide 11)
> "En resumen: particionamos con FDISK, instalamos los tres sistemas en orden correcto, y configuramos LILO como gestor de arranque MultiBoot. Gracias por ver esta parte."

---
---

# VIDEO 2: System Call en el Kernel de Linux (~15 min)
**Archivo presentacion:** `video2_syscall.html`

---

## [INTRO - 1 min] (Slide 1)
> "Hola, en este video voy a presentar la Parte 2 del taller. El objetivo es crear una llamada al sistema personalizada llamada 'Mi_llamada_al_Sistema' en el kernel de Linux Ubuntu."

## [TEORÍA - 2 min] (Slide 2)
> "Primero, ¿qué es una System Call? Es la interfaz entre los programas de usuario y el kernel. Cuando un programa necesita algo del kernel, como abrir un archivo o crear un proceso, usa una system call. Ejemplos conocidos son open, read, write, fork.
>
> Nuestra system call se llama 'Mi_llamada_al_Sistema' y cuando se invoque, va a imprimir 'Esta es mi primera System Call' en el log del kernel."

## [2.1 ARCHIVOS A MODIFICAR - 2 min] (Slide 3)
> "Para agregar nuestra syscall necesitamos modificar 4 archivos dentro del código fuente del kernel:
> 1. La tabla de syscalls donde registramos el número
> 2. El header syscalls.h donde declaramos el prototipo
> 3. Nuestro archivo nuevo mi_syscall.c con el código
> 4. El Makefile del kernel para que compile nuestro archivo"

## [2.2 CREACIÓN DE LA SYSTEM CALL - 5 min] (Slides 4-7)

### Slide 4 - Tabla de syscalls:
> "Primer paso: en el archivo syscall_64.tbl agregamos una nueva línea al final. Le asignamos el número 336, que es el siguiente disponible. El nombre es Mi_llamada_al_Sistema y la función es sys_Mi_llamada_al_Sistema."

### Slide 5 - Header:
> "Segundo paso: en syscalls.h declaramos el prototipo de nuestra función. Usamos `asmlinkage long` que es la convención para syscalls. Nuestra función no recibe parámetros, por eso es void."

### Slide 6 - Código:
> "Tercer paso: creamos el archivo mi_syscall.c. Incluimos kernel.h y syscalls.h. Usamos la macro SYSCALL_DEFINE0, donde el 0 indica cero argumentos. Dentro, usamos printk con KERN_INFO para imprimir nuestro mensaje en el log del kernel. Retornamos 0 indicando éxito."

**(AQUÍ CAMBIAR A LA MV Y MOSTRAR LOS ARCHIVOS REALES)**
> "Voy a mostrar estos archivos en la máquina virtual..."

### Slide 7 - Makefile:
> "Cuarto paso: en el Makefile del kernel, agregamos mi_syscall.o a la lista obj-y. El sistema de build compilará automáticamente nuestro .c a .o"

## [2.3 COMPILACIÓN DEL KERNEL - 3 min] (Slide 8)
> "Ahora viene la compilación. Primero copiamos la configuración actual del kernel con `cp /boot/config-$(uname -r) .config`. Luego `make oldconfig` para actualizar. 
>
> El paso pesado es `make -j$(nproc)` que compila usando todos los cores. Esto puede tomar bastante tiempo. Después instalamos módulos con `make modules_install`, el kernel con `make install`, actualizamos GRUB y reiniciamos."

**(AQUÍ MOSTRAR LA COMPILACIÓN SI TIENES SCREENSHOTS)**

## [2.4 PRUEBA Y VERIFICACIÓN - 3 min] (Slides 9-10)

### Slide 9 - Programa de prueba:
> "Para probar nuestra syscall, escribimos un programa en C. Definimos el número 336, y usamos la función syscall() para invocarla. Si retorna 0, fue exitosa."

### Slide 10 - Ejecución:
> "Compilamos con gcc, ejecutamos, y vemos que dice 'System call ejecutada exitosamente'. Para verificar que realmente se ejecutó en el kernel, usamos `dmesg | tail` y ahí aparece nuestro mensaje: 'Esta es mi primera System Call'."

**(CAMBIAR A MV Y MOSTRAR LA EJECUCIÓN REAL)**

## [CIERRE - 1 min] (Slide 11)
> "En resumen: registramos nuestra syscall en la tabla, declaramos el prototipo, escribimos el código, lo agregamos al Makefile, compilamos el kernel, y verificamos con dmesg. Nuestra system call funciona correctamente."

---
---

# VIDEO 3: Fork vs Pthreads (~15 min)
**Archivo presentacion:** `video3_fork_threads.html`

---

## [INTRO - 1 min] (Slide 1)
> "Hola, en este video voy a presentar la Parte 3 del taller. El objetivo es medir el tiempo medio de creación de 500 procesos con fork versus 500 hilos con pthreads."

## [TEORÍA - 2 min] (Slides 2-3)

### Slide 2 - Fork vs Pthreads:
> "fork() crea un proceso hijo, que es una copia completa del espacio de direcciones del padre. pthread_create() crea un hilo, que comparte el espacio de memoria con el padre."

### Slide 3 - Tabla comparativa:
> "Veamos las diferencias clave:
> - Fork copia el espacio de memoria (con Copy-on-Write), pthread lo comparte
> - Fork crea un nuevo PID, pthread usa el mismo PID pero diferente TID
> - El costo de creación de fork es alto porque duplica tablas, pthread solo crea un stack
> - Fork ofrece aislamiento total, pthread comparte todo"

## [4.1 CÓDIGO FORK - 3 min] (Slide 4)
> "Veamos el código para crear 500 procesos con fork. Usamos clock_gettime con CLOCK_MONOTONIC para medir el tiempo con precisión. En el loop, fork() crea un hijo. Si pid es 0 estamos en el hijo y hacemos exit inmediato. Si pid es mayor que 0, estamos en el padre y hacemos wait para esperar al hijo antes de crear el siguiente. Al final calculamos el tiempo total y el promedio."

**(CAMBIAR A MV Y MOSTRAR EL CÓDIGO REAL)**

## [4.2 CÓDIGO PTHREADS - 3 min] (Slide 5)
> "Para pthreads, la estructura es similar. Definimos una función vacía que será la función del hilo. En el loop, pthread_create crea el hilo pasándole esa función. Luego pthread_join espera a que termine. Mismo cálculo de tiempo al final."

> "Noten que compilamos con la flag -lpthread para enlazar la librería de pthreads."

**(MOSTRAR CÓDIGO REAL EN LA MV)**

## [EJECUCIÓN - 2 min] (Slide 6)
> "Compilamos ambos programas y los ejecutamos. Fork tardó aproximadamente 0.89 segundos en total, con un tiempo medio de 1.785 milisegundos por proceso. Pthreads tardó solo 0.034 segundos, con un tiempo medio de 0.069 milisegundos por hilo."

**(EJECUTAR EN LA MV Y MOSTRAR RESULTADOS REALES)**

## [GRÁFICO - 1 min] (Slide 7)
> "En el gráfico se ve claramente la diferencia. La barra de fork es enorme comparada con pthreads. pthread_create es aproximadamente 25 veces más rápido que fork."

## [4.3 PREGUNTAS - 3 min] (Slides 8-9)

### Slide 8 - Pregunta 1:
> "¿Quién obtuvo el menor tiempo medio? pthread_create, por mucho. ¿Por qué? Porque fork necesita crear un proceso completo: duplicar la tabla de páginas con Copy-on-Write, crear un nuevo PCB, nueva tabla de archivos, asignar nuevo PID. En cambio, pthread solo necesita crear un nuevo stack porque comparte todo lo demás con el padre: memoria, archivos abiertos, señales."

### Slide 9 - Pregunta 2:
> "¿Cuántos procesos hijos se generaron? Exactamente 500. Nuestro loop ejecuta fork 500 veces de forma secuencial, y cada fork crea exactamente un hijo. El padre espera con wait a que termine antes de crear el siguiente. Entonces son 500 hijos, o 501 procesos en total contando al padre.
>
> Importante: si no usáramos wait y los hijos también hicieran fork, tendríamos una fork bomb con crecimiento exponencial."

## [4.4 CONCLUSIONES - 2 min] (Slide 10)
> "Para concluir:
> 1. Pthreads es significativamente más rápido para crear instancias de ejecución, unas 25 veces más rápido, porque comparten memoria y recursos.
> 2. Sin embargo, fork ofrece mayor aislamiento. Si un proceso hijo se cae, no afecta al padre. Esto es ideal para servidores que necesitan robustez.
> 3. Pthreads al compartir memoria necesita mecanismos de sincronización como mutex y semáforos para evitar condiciones de carrera.
> 4. La elección depende del caso de uso: fork para aislamiento y seguridad, pthreads para rendimiento y comunicación rápida."

## [CIERRE - 30 seg] (Slide 11)
> "En resumen: medimos fork vs pthreads, pthreads gana en velocidad, fork gana en aislamiento. 500 forks secuenciales crean exactamente 500 procesos hijos. Gracias por ver."

---

## NOTAS GENERALES PARA GRABAR

1. **Muestra tu rostro brevemente** al inicio de cada video
2. **Usa las slides HTML** para la parte teórica (abrir en navegador, navegar con flechas)
3. **Cambia a la MV** para la parte práctica (mostrar implementación real, no slides)
4. **Máximo 20 minutos** por video
5. Los slides se navegan con **flechas izquierda/derecha** o **barra espaciadora**
6. Sube los 3 videos como **lista de reproducción** en YouTube
