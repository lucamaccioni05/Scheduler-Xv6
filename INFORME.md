**GRUPO 15 "LOS PIBES MATE" ;)**
**INTEGRANTES : LUCA MACCIONI, AGUSTIN MELO , ANGELO ZOPPETTI , VALENTINO LUCA RIMADA.**

**Todo el analisis de datos estan en estas tablas**
https://docs.google.com/spreadsheets/d/1Ea6xfj-X8IrZh6hS7bK1Xu6BdWNZ-l70JiQJv8t8Utc/edit?gid=1189729534#gid=1189729534

# Parte 1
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



# Parte 2
**EXPERIMENTO 1 :** 
1-**Describa los parámetros de los programas cpubench e iobench para este experimento (o sea, los define al principio y el valor de N. Tener en cuenta que podrían cambiar en experimentos futuros, pero que si lo hacen los resultados ya no serán comparables).**
 
Los parametros que utilizan ambas funciones son los de : pid (identificador del proceso), cantidad de operaciones realizadas(metrica), tiempo de reloj en el que inicia el proceso, cantidad de tiempo (ciclos del reloj) de ejecucion. Nosotros con fines de comparacion, agregamos un parametro mas que cuenta la cantidad de interrupciones que tiene cada proceso, y la cantidad de veces que un proceso es "enviado a dormir", ya que de esta forma se puede ver como el quantum afecta de distintas formas a un proceso cpu-bound y a otro IO-bound. 
    $ iobench 2 &; cpubench 2&; cpubench 2 &
10      [cpubench]	metric_name_cpu	536832	14302	328
9	[cpubench]	metric_name_cpu	536832	14302	350
10	[cpubench]	metric_name_cpu	536832	14633	357
9	[cpubench]	metric_name_cpu	536832	14655	368
7	[iobench]	metric_name_io	1024	14302	1246
7	[iobench]	metric_name_io	1024	15549	1307
pid : 10, cantinterrupts : 724   sleeping: 0

pid : 9, cantinterrupts : 745    sleeping: 4
	
pid : 7, cantinterrupts : 7244  sleeping: 312

ahi se puede observar lo previamente mencionado.

2-**¿Los procesos se ejecutan en paralelo? ¿En promedio, qué proceso o procesos se ejecutan primero? Hacer una observación cualitativa**

Si, ya que sin importar la cantidad de experimentos, todos, se largan a correr practicamente al mismo tiempo.
     $ iobench 2 &; cpubench 2 &
    
   [cpubench]	metric_name_cpu	536832	-->14302	350
   [iobench]	metric_name_io	1024	-->14302	1246
   En promedio, con el quantum utilizado, se ejecutan primero los cpubench ya que tienen menor cantidad de interrupciones en comparacion al IObench.
   pid : 7, cantinterrupts : 7244 (interrupciones iobench)
   pid : 10, cantinterrupts : 724 (interrupciones cpubench)


3- **¿Cambia el rendimiento de los procesos iobound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?**
Si, cuando se ejecutan procesos de tipo cpu-bound, el rendimiento de los iobound baja ya que deben esperar a que los cpu-bound terminen y suelten la cpu, por lo tanto tardan mas. 


4-**¿Cambia el rendimiento de los procesos cpubound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?** 
Si, el rendimieiento de los cpu-bound cambia, al igual que los procesos IO-bound el rendimiento de los CPU-bound se ven afectados cuando el proceso el cual toma el control de la CPU es uno de tipo CPU-bound, pues es quien se queda con el control hasta que el quamtum lo libera. 


5-**¿Es adecuado comparar la cantidad de operaciones de cpu con la cantidad de operaciones iobound?**

Es adecuado usarlas para comparar lo costosas en tiempo que son las operaciones io-bound y lo eficiente que son las cpu-bound pero mas alla de eso no son comparables. 

**CONCLUSION**
Esta primer etapa de analisis nos ayudo a entender como funcionanban los procesos io-bench y cpu-bench de mejor manera... Dandonos cuenta de que:
1-Los procesos cpu-bench, suelen ejecutarse en menor tiempo, pero a medida que se corren más de ellos en paralelo el rendimiento empieza a empeorar, pues, toman por completo control del cpu hasta que el quantum termina.
2-En contraposicion, los procesos de tipo io-bench, se ejecutan más lento, pero, se pueden sumar la cantidad que se quiera en paralelo y el rendimiento sera el mismo, pues toman el control del cpu durante un periodo corto del tiempo, sin interferir entre ellos.

**EXPERIMENTO 2**
1- **¿Fue necesario modificar las métricas para que los resultados fueran comparables? ¿Por qué?**
No, ya que las metricas escogidas por nosotros son coherentes a los casos esperado cuando se cambia el quantum, es decir, la cantidad de interrupciones aumenta en ambos casos y las idas a dormir en el caso del iobench que es cuando son relevantes, aumentan o disminuyen 


2-**¿Qué cambios se observan con respecto al experimento anterior? ¿Qué comportamientos se mantienen iguales?**
Se puede destacar que un quantum mayor significa mejor desempeño para los procesos CPU-bound, y un quantum más chico mejora el desempeño de los procesos IO-bound (siempre y cuando el quantum no sea demasiado chico), un quantum demasiado pequeño no ayuda a ningun tipo de proceso, perjudica a ambos porque obliga al SO a realizar demasiados cambios de contexto sin que los procesos puedan disponer del tiempo suficiente para ejecutarse.

3- **¿Con un quantum más pequeño, se ven beneficiados los procesos iobound o los procesos cpubound?**
Al achicar el quantum los procesos io-bound se ven beneficiados mientras que los cpu-bound se ven perjudicados, esto se debe a que el  sistema se hace mas interactivo y los procesos cpu-bound no pueden acaparar la cpu ya que se ven desplanificados continuamente dejando a los procesos io-bound que tienen menos tiempo de cpu ejecutarse mas rapido sin tener que esperarlos. Los io-bound se ven beneficiados en relacion a los cpu-bound ya que los cpu-bound pierden rendimiento, y los io-bound no pierden tiempo de ejecucion a pesar del aumento de las interrupciones lo que se puede tomar tambien como aumento de rendimiento. 

**CONCLUSION**
Los io-bench mejoran el rendimiento en el sentido que no pierden tiempo de ejecucion al reducir el quanto, mientras que, los cpu-bench pierden rendimiento al reducir el quanto debido a que las interrupciones aumentan.

# Parte 3 y 4
**SECCION MLFQ**

**EXPERIMENTO 1** : 
En casi todos los experimentos puede notarse una mejora de rendimiento en la politica MLFQ en comparacion a RR, y al igual que en RR cuando un proceso CPU-bound se ejecuta en paralelo con otros procesos el rendimiento empeora.
Ya que los procesos IO-bound no consumen todo el quantum, suelen mantener una prioridad alta, esto los beneficia en MLFQ. No así en RR que no toma en cuenta la prioridad de los procesos.
**EXPERIMENTO 2** : 
Al reducir el Quantum a 10.000 y a 1000 podemos observar que sucede lo mismo que con la politica RR, los procesos IO-bound empiezan a ganar terreno y los CPU-bound decaen.

**ANALISIS DE LOS CASOS**:
>1 IOBENCH: Se observa un mejor escenario para los procesos io-bound ejecutados de manera solitaria cuando el quantum es de 100000 teniendo resultados ligeramente mejores que con el quantum reducido a 10000 y 1000, tanto en la politica RR como en MLFQ.

>3 IOBENCH: Se observa un mejor escenario para los procesos io-bound cuando el quantum es de 100000 teniendo resultados ligeramente mejores que con el quantum reducido a 10000 y 1000, tanto en la politica RR como en MLFQ.

>1 CPUBENCH: Se observa un mejor escenario para los procesos io-bound cuando el quantum es de 100000 teniendo resultados ligeramente mejores que con el quantum reducido a 10000 y 1000, tanto en la politica RR como en MLFQ.

>3 CPUBENCH: El desempeño de cada uno de los 3 procesos se mantiene en valores cercanos. Al igual que en el caso 3 se puede observar que implementar un menor quantum implica un peor desempeño para los procesos cpu-bound

>1 IOBENCH & 3 CPUBENCH: Al ejecutar un proceso io-bound en paralelo con 3 procesos cpu-bound, los procesos cpu-bound tienen un desempeño ligeramente menor a cuando se ejecutan en paralelo, sin embargo, el desempeño del proceso io-bound disminuye considerablemente a cuando se ejecuta solo, esto es porque los procesos CPU-bound perjudican a los IO-bound ya que tiene que esperar por el procesador que es ocupado por los procesos CPU-bound. A medida que se reduce el quantum podemos ver como el proceso iobound gana rendimiento por sobre los cpubound

>1 CPUBENCH & 3 IOBENCH: Al ejecutar en paralelo un proceso CPU-bound y 3 IO-bound, se puede notar que los procesos bajan su desempeño esto es mas evidente en la politica RR. A medida que se reduce el quantum puede verse como los procesos IO-bound superan en rendimiento al proceso CPU-bound


**CONCLUSION FINAL**

#Metodología de trabajo:

La forma que tuvimos de realizar todo el laboratorio fue en reuniones grupales todos los integrantes del grupo. Primero para entender el funcionamiento del planificador de `xv6-riscv`, y luego para debatir y discutir en base a los experimentos, las preguntas del enunciado. 
Realizamos todas las mediciones en la misma computadora y cargamos todos los datos en tablas de "Google Sheets", para asi comparar cada uno de los experimentos. Algo positivo del trabajo es que aprendimos a debatir distintas opiniones, formar conclusiones, y sobretodo analisis del codigo de `xv6-riscv`







