# GUION - Taller N°1 Sistemas Operativos
## 3 Videos YouTube (max 20 min c/u)

---

# VIDEO 1: MultiBoot FDISK + LILO (~15 min)
**Archivo:** `video1_multiboot.html`

---

## [INTRO - 30 seg]
> "Buenas, voy a mostrar la parte 1 del taller que era instalar tres sistemas operativos en multiarranque usando VirtualBox. Los sistemas que instalé son Slackware, Windows XP y Ubuntu."

**[Pausa, tomar aire, no sonar apurado]**

## [OBJETIVO - 1 min] (Slide 2)
> "Básicamente lo que pide el taller es tener los tres sistemas operativos funcionando en una misma máquina virtual y que puedan arrancar desde un mismo menú. Para eso usé FDISK para particionar el disco y LILO como gestor de arranque, que es el que viene con Slackware."

## [ESTRUCTURA PARTICIONES - 3 min] (Slides 3-4)

### Diagrama de disco:
> "Primero lo que hice fue pensar cómo iba a dividir el disco. Le puse 40 GB a la máquina virtual y lo dividí en 4 particiones primarias, que es el máximo que permite MBR.
>
> La primera partición de 10 giga la dejé en NTFS para Windows XP, la segunda también 10 giga en ext4 para Slackware, la tercera más grande de 15 giga para Ubuntu, y al final el swap que lo comparten los dos Linux."

**[Señalar el diagrama de barras de colores]**

### FDISK en VirtualBox:
> "Acá se ve el terminal dentro de la VM. Para crear las particiones ejecuté `fdisk /dev/sda`. Con la opción `n` creas una partición nueva, le dices que sea primaria, le das el número y el tamaño.
>
> Para la de Windows tuve que cambiar el tipo a 7 que es NTFS, porque por defecto fdisk las crea como Linux. Para el swap el tipo es 82. Y al final con `w` escribes los cambios al disco, que si no lo haces se pierden."

### Verificacion:
> "Con `fdisk -l` verifico que quedó todo bien. Ahí se ven las cuatro particiones con los tamaños correctos. Fíjense que dice 'VBOX HARDDISK' confirmando que estamos en la máquina virtual."

## [ORDEN INSTALACION - 2 min] (Slide 7)
> "El orden de instalación importa mucho. Windows tiene que ir primero sí o sí porque su instalador sobreescribe el MBR. Si instalas Windows después, borra el LILO.
>
> Después instalé Slackware y en el proceso de instalación le dije que pusiera LILO en /dev/sda que es el MBR completo, no en la partición.
>
> Y último Ubuntu, pero acá hay que tener cuidado: cuando te pregunta dónde instalar el GRUB, hay que poner la partición /dev/sda3 y no el disco completo /dev/sda, porque si lo pones en el disco te aplasta el LILO."

## [CONFIGURACION LILO - 3 min] (Slides 10-11)
> "Una vez con Slackware instalado, edité el archivo `/etc/lilo.conf`. Este archivo es el que le dice a LILO qué sistemas operativos tiene que mostrar en el menú.
>
> Le puse `boot = /dev/sda` para que LILO vaya al MBR. El timeout en 100 son 10 segundos que espera antes de arrancar el que está por defecto.
>
> Para Slackware y Ubuntu uso `image` apuntando al kernel. Para Windows XP uso `other` apuntando a la partición sda1, y LILO le pasa el control al bootloader de Windows que está ahí.
>
> Cada vez que modifico el lilo.conf tengo que ejecutar el comando `lilo` para que escriba los cambios al MBR, si no no sirven de nada los cambios."

> "Acá se ve que después de ejecutar `lilo` me dice 'Added Slackware *', 'Added WindowsXP', 'Added Ubuntu'. El asterisco en Slackware significa que ese es el que arranca por defecto si no aprieto nada."

## [DEMO MULTIBOOT - 3 min] (Slides 12-15)
> "Al reiniciar la máquina virtual se ve el menú de LILO con las tres opciones. Con las flechas selecciono y con Enter arranco."

**[Slide 13 - Windows XP]**
> "Seleccionando WindowsXP arranca el splash screen de Windows XP. LILO le pasó el control al bootloader de Windows en la partición sda1."

**[Slide 14 - Ubuntu]**
> "Seleccionando Ubuntu arranca Ubuntu. LILO cargó directamente el kernel desde sda3."

**[Slide 15 - Slackware]**
> "Y Slackware que es el que queda por defecto. Se ve la terminal de login característica de Slackware."

## [CIERRE - 30 seg]
> "Y eso es todo para la parte 1. Quedan los tres sistemas operativos funcionando en multiarranque con LILO como gestor principal."

---
---

# VIDEO 2: System Call en el Kernel (~15 min)
**Archivo:** `video2_syscall.html`

---

## [INTRO - 30 seg]
> "Buenas, acá la parte 2 del taller. Lo que hice fue agregar una system call nueva al kernel de Linux en Ubuntu. La llamada se llama Mi_llamada_al_Sistema y lo que hace es imprimir un mensaje en el log del kernel."

## [TEORIA - 2 min] (Slide 2)
> "Por si acaso, una system call es básicamente la forma que tiene un programa de usuario de pedirle cosas al kernel. Cuando haces un `open()` o un `read()` en C, internamente están llamando al kernel a través de syscalls. Nosotros vamos a agregar una propia.
>
> El flujo es: el programa llama a `syscall(336)`, eso genera una interrupción, el kernel la recibe, ejecuta nuestra función `Mi_llamada_al_Sistema`, que llama a `printk()`, que es básicamente el printf del kernel."

## [ARCHIVOS - 1 min] (Slide 3)
> "Para agregar una syscall hay que tocar 4 archivos del código fuente del kernel. La tabla de syscalls para registrar el número, el header para declarar el prototipo, el .c con el código, y el Makefile para que lo compile."

## [ENTORNO VM - 1 min] (Slide 4)
> "Acá en la máquina virtual con Ubuntu instalé las herramientas de compilación y descargué el código fuente del kernel con `apt install linux-source`. Después de descomprimir queda la carpeta con todos los archivos del kernel."

## [PASO 1 - syscall_64.tbl - 2 min] (Slide 5)
> "El primer archivo que edité es la tabla de syscalls. Está en `arch/x86/entry/syscalls/syscall_64.tbl`. Al final de la tabla agregué la línea con el número 336, el nombre y la función. El 336 porque era el siguiente disponible después del último que había."

## [PASO 2 - syscalls.h - 1 min] (Slide 6)
> "Después en `include/linux/syscalls.h` declaré el prototipo de la función. La palabra `asmlinkage` es necesaria para syscalls porque indica que los parámetros van por la pila. Como la nuestra no recibe parámetros va void."

## [PASO 3 - Codigo - 2 min] (Slide 7)
> "Después creé el archivo `kernel/mi_syscall.c`. La macro `SYSCALL_DEFINE0` es la forma correcta de definir syscalls en el kernel, el 0 es porque recibe cero argumentos.
>
> Adentro solo hay un `printk` con `KERN_INFO` que es el nivel informativo, y el mensaje. `printk` es el `printf` del kernel, no se puede usar `printf` normal dentro del kernel."

## [PASO 4 - Makefile - 1 min] (Slide 8)
> "Y en el Makefile del kernel agregué `mi_syscall.o` a la lista `obj-y`. Hay que poner .o no .c, el build system se encarga de compilar el .c a .o solo."

## [COMPILACION - 2 min] (Slide 9)
> "La compilación del kernel toma bastante tiempo, en mi máquina tardó como hora y media. Con `make -j$(nproc)` usa todos los núcleos para ir más rápido.
>
> En la salida se puede ver `CC kernel/mi_syscall.o` que confirma que nuestro archivo se está compilando. Después `make install` y `update-grub` y a reiniciar."

## [PRUEBA Y DMESG - 2 min] (Slides 10-11)
> "Para probar escribí un programa en C que usa la función `syscall()` con el número 336 que es el nuestro. Al ejecutarlo imprime que fue exitosa.
>
> Y con `dmesg | tail` verifico en los logs del kernel que aparece el mensaje 'Esta es mi primera System Call'. Eso confirma que la syscall se ejecutó dentro del kernel."

## [CIERRE - 30 seg]
> "Y eso es la parte 2. La syscall está funcionando, el programa la puede invocar y dmesg confirma que se ejecutó."

---
---

# VIDEO 3: Fork vs Pthreads (~15 min)
**Archivo:** `video3_fork_threads.html`

---

## [INTRO - 30 seg]
> "Buenas, acá la parte 3. Lo que hice fue comparar el tiempo de creación de procesos con fork contra hilos con pthreads. Se crearon 500 de cada uno y medí los tiempos."

## [TEORIA - 2 min] (Slides 2-3)
> "La diferencia fundamental es que fork crea un proceso completamente nuevo con su propio espacio de memoria, mientras que pthread crea un hilo que comparte la memoria con el proceso padre.
>
> Eso tiene implicancias en el tiempo de creación, que es lo que vamos a ver. En la tabla se ve también que fork tiene mayor aislamiento pero mayor costo, y pthread al revés."

## [ENTORNO - 1 min] (Slide 4)
> "Todo lo hice en Ubuntu Desktop dentro de VirtualBox. Verifico que tengo gcc instalado y creo la carpeta del taller."

## [CODIGO FORK - 2 min] (Slide 5)
> "Para medir el tiempo de fork, uso `clock_gettime` con `CLOCK_MONOTONIC` que es el reloj más preciso para esto, no se ve afectado por cambios de zona horaria ni cosas así.
>
> En el loop, cuando fork retorna 0 estamos en el proceso hijo, así que llamamos exit inmediatamente. Cuando retorna un PID positivo somos el padre, esperamos al hijo con wait. Al final divido el tiempo total en 500 para sacar el promedio."

## [CODIGO PTHREAD - 2 min] (Slide 6)
> "Para pthreads es parecida la estructura. Defino una función vacía que es lo que va a ejecutar el hilo, porque pthread_create necesita un puntero a función. La función retorna null inmediatamente.
>
> En el loop creo el hilo y espero con pthread_join. Ojo que al compilar hay que poner `-lpthread` para enlazar la librería."

## [EJECUCION - 2 min] (Slide 7)
> "Acá en la VM ejecuto los dos programas. Fork tardó 0.89 segundos en total, con un promedio de 1.78 milisegundos por proceso. Pthreads tardó 0.034 segundos total, 0.069 milisegundos por hilo.
>
> La diferencia es bastante notoria."

## [RESULTADOS - 1 min] (Slides 8-9)
> "En la tabla queda claro. Pthread es aproximadamente 25 veces más rápido que fork. En el gráfico se ve visualmente la diferencia."

## [PREGUNTAS - 3 min] (Slides 10-12)
### Pregunta 1:
> "La pregunta es quién obtuvo menor tiempo y por qué. Ganó pthread por mucho.
>
> El motivo es que fork tiene que hacer mucho más trabajo: crear un PCB nuevo, duplicar la tabla de páginas con copy-on-write, asignar un nuevo PID, copiar la tabla de archivos abiertos, copiar las señales... es bastante overhead.
>
> Pthread solo necesita crear un stack nuevo porque todo lo demás, la memoria, los archivos abiertos, las señales, lo comparte con el proceso padre. Entonces es mucho más liviano."

### Pregunta 2:
> "La segunda pregunta era cuántos procesos hijos se generaron. La respuesta es 500.
>
> Porque el loop es secuencial: crea un hijo, espera que termine, crea el siguiente, espera que termine, y así. Entonces en cualquier momento solo existe el padre y un hijo. Al final pasaron 500 hijos en total.
>
> Si no hubiéramos puesto el wait y los hijos también llamaran fork, ahí tendríamos un problema porque crecería exponencialmente, lo que se llama fork bomb."

## [CONCLUSIONES - 1 min] (Slide 13)
> "Para concluir: pthread es claramente más rápido para crear instancias porque comparte recursos. Pero fork es mejor cuando necesitas aislamiento, si un proceso hijo falla no afecta al padre. La elección depende del caso de uso."

## [CIERRE - 20 seg]
> "Y eso es la parte 3 del taller."

---

## TIPS PARA SONAR NATURAL

1. **Equivocate un poco** - está bien decir "ehmm" o "perdón, acá" mientras apuntas
2. **No leas el guion** - léelo antes, después solo pon las ideas clave en post-its
3. **Habla a tu propio ritmo** - no apurado
4. **Señala la pantalla** - mueve el mouse sobre lo que estás explicando
5. **Usa tus propias palabras** - si dices algo diferente al guion pero correcto, mejor
6. **Graba de una pasada** - los cortes y re-grabaciones se notan más que los errores naturales

## ESTRUCTURA DE CADA VIDEO

```
[30s] Muestra tu cara brevemente
[PPT] Explica la parte teórica con los slides HTML
[VM]  Cambia a la máquina virtual y muestra en vivo
[30s] Cierre rápido
```
