**GRUPO 15 "LOS PIBES MATE" ;)**
**INTEGRANTES : LUCA MACCIONI, AGUSTIN MELO , ANGELO ZOPPETTI , VALENTINO LUCA RIMADA.**


INFORME :
1- **¿Qué política de planificación utiliza `xv6-riscv` para elegir el próximo proceso a ejecutarse?**
 
    La politica de planificacion utilizada por xv6-riscv es Round Robin (RR) con sus desplanificaciones manejadas por las interrupciones de hardware, siendo estas los ticks del reloj los cuales representan el quantum que esta definido en un intervalo de  1/10 segundos (`int interval = 1000000; // cycles; about 1/10th second in qemu.`). RR tiene una politica de tipo FIFO (first in first out) interactivo, es decir, utiliza el quantum para que luego de determinado tiempo desplanifique el proceso en estado running, cambiando su estado a runnable, y mandandolo al final de la Proc table para luego seguir ejecutando en orden de esta tabla.

2- **¿Cúales son los estados en los que un proceso puede permanecer en xv6-riscv y qué los hace cambiar de estado?**
 
    Los estados posibles de un procesos en xv6 son : (`enum procstate { UNUSED, USED, SLEEPING, RUNNABLE, RUNNING, ZOMBIE };`). Hay que tener en cuenta que EL USED y UNUSED no son posibles estados de un proceso sino que mas bien se utilizan para el manejo de la Proc. Table. 
    Un proceso puede cambiar de estado con las funciones de proc.c, por ejemplo, en la funcion scheduler el proceso pasa de RUNNABLE a RUNNING, en yield se hace lo contrario, pasa de RUNNING a RUNNABLE; otro ejemplo es el de la funcion sleep que cambia el estado actual del proceso a SLEEPING, y asi mas. 


3-**¿Qué es un *quantum*? ¿Dónde se define en el código? ¿Cuánto dura un *quantum* en `xv6-riscv`?**
 
    El quantum es una interrupcion programada para que un proceso se desplanifique, es decir, un periodo de tiempo en el cual un proceso puede ejecutarse antes de ser desplanificado (pasar de RUNNING A RUNNABLE O SLEEPING) por el sistema operativo, y cediendo la CPU al siguiente proceso a ejecutar. 
    En el codigo de xv6 lo podemos encontrar definido en el archivo start.c en la funcion `void timerinit()` en la cual el intervalo del quantum dura 1000000 lo que equivale a un decimo de segundo (10 ms) en QEMU. Hay que tener en cuenta la variable global "tick" que cumple un rol crucial en el quantum ya que cada incremento equivale a un ciclo de clock, y cada ciclo de clock es una interrupcion de hardware. 

4-**¿En qué parte del código ocurre el cambio de contexto en `xv6-riscv`? ¿En qué funciones un proceso deja de ser ejecutado? ¿En qué funciones se elige el nuevo proceso a ejecutar?**

    El context switch ocurre en las funciones scheduler y sched del archivo proc.c , funciones que representan parte de la planificacion del Sistema Operativo.
    Un proceso deja de ser ejecutado, es decir , pasa de RUNNING a otro estado, en las funciones : yield (RUNNING -> RUNNABLE), sleep (RUNNING -> SLEEPING). Un proceso empieza a ser ejecutado por el planificador en la funcion scheduler en la cual ocurre un cambio de contexto empezando a ejecutarse el proceso, y luego de la interrupcion del quantum el proceso cede el control del CPU mediante la llamada de la funcion yield volviendo a la funcion scheduler con un cambio de estado.
    En la funcion scheduler se elige el nuevo proceso a ejecutar, que es el primero que esta RUNNABLE en la lista de la Proc. Table. 

5-**¿El cambio de contexto consume tiempo de un *quantum*?**
 
    El cambio de contexto entre prosesos si consume tiempo del quantum, pero esta optimizado para que sea una porcion muy chica dentro del quantum, generalmente el cambio de contexto conlleva tareas como guardar y cargar registros, guardar y restaurar estados que consumen tiempo del Quantum.
    Si el quantum es demasiado pequeño, gran parte del tiempo disponible para un proceso podria gastarse solo en el cambio de contexto lo que provocaria una sobrecarga significativa en el cpu. Esta situación puede decantar en lo que se conoce como _"thrashing"_ en el contexto de la planificación de CPU, donde el sistema operativo pasa más tiempo gestionando el cambio de contexto que haciendo trabajo útil. 
    >(Wolf, Gunnar; Ruiz, Esteban; Bergero, Federico; Meza, Erwin. (2015). «Memoria Virtual». Fundamentos de sistemas operativos. México. p. 208.)




EXPERIMENTO 1 : 
    1-**Describa los parámetros de los programas cpubench e iobench para este experimento (o sea, los define al principio y el valor de N. Tener en cuenta que podrían cambiar en experimentos futuros, pero que si lo hacen los resultados ya no serán comparables).**
 
    Los parametros que utilizan ambas funciones son los de : pid (identificador del proceso), cantidad de operaciones realizadas(metrica), tiempo de reloj en el que inicia el proceso, cantidad de tiempo (ciclos del reloj) de ejecucion. Nosotros con fines de comparacion, agregamos un parametro mas que cuenta la cantidad de interrupciones que tiene cada proceso, ya que de esta forma se puede ver como el quantum afecta de distintas formas a un proceso cpu-bound y a otro IO-bound. 
    $ iobench 2 &; cpubench 2&; cpubench 2 &
$ 10	[cpubench]	metric_name_cpu	536832	14302	328
9	[cpubench]	metric_name_cpu	536832	14302	350
10	[cpubench]	metric_name_cpu	536832	14633	357

pid : 10, cantinterrupts : 724

9	[cpubench]	metric_name_cpu	536832	14655	368

pid : 9, cantinterrupts : 745

7	[iobench]	metric_name_io	1024	14302	1246
7	[iobench]	metric_name_io	1024	15549	1307

pid : 7, cantinterrupts : 7244

ahi se puede observar lo previamente mencionado.

2-**¿Los procesos se ejecutan en paralelo? ¿En promedio, qué proceso o procesos se ejecutan primero? Hacer una observación cualitativa**

Si, ya que se largan a correr practicamente al mismo tiempo.
     $ iobench 2 &; cpubench 2&; cpubench 2 &
    
    [cpubench]	metric_name_cpu	536832	14302	350
    [iobench]	metric_name_io	1024	14302	1246
    En promedio, con el quantum utilizado, se ejecutan primero los cpubench ya que tienen menor cantidad de interrupciones en comparacion al IObench.
    pid : 7, cantinterrupts : 7244 (interrupciones iobench)
    pid : 10, cantinterrupts : 724 (interrupciones cpubench)


3- **¿Cambia el rendimiento de los procesos iobound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?**
Si, cuando se ejecutan procesos de tipo cpu-bound, el rendimiento de los iobound baja ya que deben esperar a que los cpu-bound terminen y suelten la cpu, por lo tanto tardan mas. Experimentos : 
iobench 2 &; cpubench 2 &; cpubench 2 &
iobench 2 &; iobench 2 &; iobench 2 &


4-**¿Cambia el rendimiento de los procesos cpubound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?** 
No, el rendimieiento de los cpu-bound no cambia ya que una vez empiezan a ser ejecutados terminan de ser ejecutados siendo solamente interrumpidos por el quantum a diferencia de los io-bound, de esta manera, apropiandose de la cpu basicamente. Esperimentos : 
-cpubench 2 &; iobench 2 &; iobench 2 &; iobench 2 &; iobench 2 &; iobench 2 &
-cpubench 2 &; iobench 2 &; iobench 2 &
-cpubench 2 &; cpubench 2 &; cpubench 2 &


5-**¿Es adecuado comparar la cantidad de operaciones de cpu con la cantidad de operaciones iobound?**

Es adecuado usarlas para comparar lo costosas en tiempo que son las operaciones io-bound y lo eficiente que son las cpu-bound pero mas alla de eso no son comparables. 



**EXPERIMENTO 2**
1- **¿Fue necesario modificar las métricas para que los resultados fueran comparables? ¿Por qué?**



2-**¿Qué cambios se observan con respecto al experimento anterior? ¿Qué comportamientos se mantienen iguales?**

3- **¿Con un quantum más pequeño, se ven beneficiados los procesos iobound o los procesos cpubound?**
Al achicar el quantum los procesos io-bound se ven beneficiados mientras que los cpu-bound se ven perjudicados, esto se debe a que el  sistema se hace mas interactivo y los procesos cpu-bound no pueden acaparar la cpu ya que se ven desplanificados continuamente dejando a los procesos io-boudn que tienen menos tiempo de cpu ejecutarse mas rapido sin tener que esperarlos. 




















































 
