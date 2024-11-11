**GRUPO 15 "LOS PIBES MATE" ;**
**INTEGRANTES : LUCA MACCIONI, AGUSTIN MELO , ANGELO ZOPPETTI , VALENTINO LUCA RIMADA.**

# Indice

- [Parte 1](#parte-1)
- [Parte 2](#parte-2)
    - [Experimento 1 (RR)](#experimento-1)
    - [Experimento 2 (RR)](#experimento-2)
- [Parte 3 y 4 (MLFQ)](#parte-3-y-4-mlfq)
    - [Experimento 1 (MLFQ)](#experimento-1-mlfq)
    - [Experimento 2 (MLFQ)](#experimento-2-mlfq)
- [ANALISIS DE LOS CASOS](#analisis-de-los-casos)
- [CONCLUSION FINAL](#conclusion-final)



**Todo el analisis de datos está en el siguiente archivo**

https://docs.google.com/spreadsheets/d/1Ea6xfj-X8IrZh6hS7bK1Xu6BdWNZ-l70JiQJv8t8Utc/edit?gid=1189729534#gid=1189729534

# Parte 1

1- **¿Qué política de planificación utiliza `xv6-riscv` para elegir el próximo proceso a ejecutarse?**
 
La politica de planificacion utilizada por xv6-riscv es Round Robin (RR) con sus desplanificaciones manejadas por las interrupciones de hardware, siendo estas los ticks del reloj los cuales representan el quantum que esta definido en un intervalo de  1/10 segundos 
 
(`int interval = 1000000; // cycles; about 1/10th second in qemu.`).
 
Round robin (RR) tiene una politica de tipo FIFO (first in first out) interactivo, es decir, utiliza el quantum para que luego de determinado tiempo desplanifique el proceso en estado running, cambiando su estado a runnable, y mandandolo al final de la Proc table para luego seguir ejecutando en orden de esta tabla.

2- **¿Cúales son los estados en los que un proceso puede permanecer en `xv6-riscv` y qué los hace cambiar de estado?**
 
Los estados posibles de un procesos en xv6 son : 

(`enum procstate { UNUSED, USED, SLEEPING, RUNNABLE, RUNNING, ZOMBIE };`). 
 
Hay que tener en cuenta que  `USED` y `UNUSED` no son posibles estados de un proceso sino que mas bien se utilizan para el manejo de la Proc. Table. 

Las funciones que alteran el estado de los procesos son:

`yield()` (RUNNING -> RUNNABLE) 

`sleep()` (RUNNING -> SLEEPING)

`scheduler()` (RUNNABLE -> RUNNING)

`wakeup()` (SLEEPING -> RUNNABLE)

`exit()` (RUNNING -> ZOMBIE)

`sleep()` (RUNNING -> SLEEPING)

(entre otras)

3-**¿Qué es un *quantum*? ¿Dónde se define en el código? ¿Cuánto dura un *quantum* en `xv6-riscv`?**
 
El quantum es una interrupcion programada para que un proceso se desplanifique, es decir, un periodo de tiempo en el cual un proceso puede ejecutarse antes de ser desplanificado (pasar de RUNNING A RUNNABLE O SLEEPING) por el sistema operativo, y cediendo la CPU al siguiente proceso a ejecutar. 

En el codigo de xv6 lo podemos encontrar definido en el archivo start.c en la funcion `void timerinit()` en la cual el intervalo del quantum dura 1000000 lo que equivale a un decimo de segundo (100 ms) en QEMU. Hay que tener en cuenta la variable global "tick" que cumple un rol crucial en el quantum ya que cada incremento equivale a un ciclo de clock, y cada ciclo de clock es una interrupcion de hardware. 

4-**¿En qué parte del código ocurre el cambio de contexto en `xv6-riscv`? ¿En qué funciones un proceso deja de ser ejecutado? ¿En qué funciones se elige el nuevo proceso a ejecutar?**

El context switch ocurre en las funciones `scheduler`, `sched` del archivo `proc.` (funciones que representan parte de la planificacion del Sistema Operativo.) y en la funcion `swtch` definida en el archivo `swtch.S` la cual esta escrita en assembler.
Un proceso deja de ser ejecutado, es decir , pasa de RUNNING a otro estado, en las funciones :

`yield` (RUNNING -> RUNNABLE) 

`sleep` (RUNNING -> SLEEPING)

Un proceso empieza a ser ejecutado por el planificador en la funcion scheduler en la cual ocurre un cambio de contexto empezando a ejecutarse el proceso, y luego de la interrupcion del quantum el proceso cede el control del CPU mediante la llamada de la funcion yield volviendo a la funcion scheduler con un cambio de estado.
En la funcion scheduler se elige el nuevo proceso a ejecutar, que es el proximo que esta RUNNABLE en la lista de la Proc. Table. 

5-**¿El cambio de contexto consume tiempo de un *quantum*?**
 
El cambio de contexto entre prosesos si consume tiempo del quantum, pero esta optimizado para que sea una porcion muy chica dentro del quantum, generalmente el cambio de contexto conlleva tareas como guardar y cargar registros, guardar y restaurar estados que consumen tiempo del Quantum.
Si el quantum es demasiado pequeño, gran parte del tiempo disponible para un proceso podria gastarse solo en el cambio de contexto lo que provocaria una sobrecarga significativa en el cpu. Esta situación puede decantar en lo que se conoce como _"thrashing"_ en el contexto de la planificación de CPU, donde el sistema operativo pasa más tiempo gestionando el cambio de contexto que haciendo trabajo útil. 
>(Wolf, Gunnar; Ruiz, Esteban; Bergero, Federico; Meza, Erwin. (2015). «Memoria Virtual». Fundamentos de sistemas operativos. México. p. 208.)


# Parte 2

### EXPERIMENTO 1

1-**Describa los parámetros de los programas cpubench e iobench para este experimento (o sea, los define al principio y el valor de N. Tener en cuenta que podrían cambiar en experimentos futuros, pero que si lo hacen los resultados ya no serán comparables).**
 
Los parametros que utilizan ambas funciones son los de :

1- pid (identificador del proceso)

2- cantidad de operaciones realizadas *1000 / elapsed ticks (metrica)

3- tiempo de reloj en el que inicia el proceso 

4- cantidad de tiempo (ciclos del reloj) de ejecucion

(En este orden aparecen en el codigo de abajo)

Nosotros con fines de comparacion, agregamos un parametro mas que cuenta la cantidad de interrupciones que tiene cada proceso, y la cantidad de veces que un proceso es "enviado a dormir", ya que de esta forma se puede ver como el quantum afecta de distintas formas a un proceso cpu-bound y a otro IO-bound. 

      $ iobench 2 &; cpubench 2&; cpubench 2 &
      (pid)                            (metrica)  (inicio) (elapsed)
      $ 10  [cpubench]	metric_name_cpu	3067611		14302	328
      $ 9	[cpubench]	metric_name_cpu	2949626		14302	350
      $ 10  [cpubench]	metric_name_cpu	3121116		14633	357
      $ 9	[cpubench]	metric_name_cpu	3355200		14655	368
      $ 7	[iobench]	metric_name_io	  2111	    14302	1246
      $ 7	[iobench]	metric_name_io	  5044	    15549	1307
      $ pid : 10, cantinterrupts :  724   sleeping: 0

      $ pid : 9, cantinterrupts : 745    sleeping: 4
	
      $ pid : 7, cantinterrupts : 7244  sleeping: 312 

Ahi se puede observar lo previamente mencionado.

2-**¿Los procesos se ejecutan en paralelo? ¿En promedio, qué proceso o procesos se ejecutan primero? Hacer una observación cualitativa**

Si, ya que sin importar la cantidad de experimentos, todos, se largan a correr practicamente al mismo tiempo.

    $ iobench 2 &; cpubench 2 &
    
    $ [cpubench] metric_name_cpu	536832	-->14302	350
   
    $ [iobench]	metric_name_io	1024	-->14302	1246

    $ pid : 7, cantinterrupts : 7244 (interrupciones iobench) <----

    $ pid : 10, cantinterrupts : 724 (interrupciones cpubench) <----

En promedio, con el quantum utilizado, se ejecutan primero los cpubench ya que tienen menor cantidad de interrupciones en comparacion al IObench. En el planificador RR esto genera que los procesos de tipo CPU-bench acaparen el cpu muchisimo mas tiempo (pues solo se interrumpen cuando se quedan sin quantum) a comparacion de los IO-bench (que se interrumpen constantemente ) 


3- **¿Cambia el rendimiento de los procesos iobound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?**

Si, cuando se ejecutan procesos de tipo cpu-bound, el rendimiento de los iobound baja ya que deben esperar a que los cpu-bound terminen y suelten la cpu, por lo tanto tardan mas. Esto lo podemos ver en la metrica que mide las operaciones por cilo de los siguientes experimentos : Aca se observa que el rendimiento al ejecutarse paralelamente con un procesos cpu-bench decrementan las operaciones por ciclo. Ver que el promedio de 3 iobench corriendo en paralelo hace en promedio 1 operacion mas por ciclo, ratificando lo previamente dicho que los cpu bench empeoran el rendimiento. 


|![3 iobench](imagenes/3iobench.png)|**Foto 1**|
___
|![1 iobench 3 cpubench](imagenes/1io3cpu.png)|**Foto 2**|


4-**¿Cambia el rendimiento de los procesos cpubound con respecto a la cantidad y tipo de procesos que se estén ejecutando en paralelo? ¿Por qué?** 

Si, el rendimieiento de los cpu-bound cambia, al igual que los procesos IO-bound el rendimiento de los CPU-bound se ven afectados cuando el proceso el cual toma el control de la CPU es uno de tipo CPU-bound, pues es quien se queda con el control hasta que el quamtum lo libera. Esto se observa en el siguiente experimento: Aca observamos tambien como un cpu-bound al ejecutarse con otros cpu-bound afectan a su rendimiento ya que sus operaciones por ciclo disminuyen. En promedio 3 cpubench juntos hace 1100000/1000 operaciones menos por ciclo que un cpu-bench corriendo en paralelo a 3 io-bench.


|![3 cpubench](imagenes/3coubench.png)| **Foto 3**|
___
|![1 cpubench y 3 iobench](imagenes/iobench3cpubench1.png)| **Foto 4**|




5-**¿Es adecuado comparar la cantidad de operaciones de cpu con la cantidad de operaciones iobound?**

Es adecuado usarlas para comparar lo costosas en tiempo que son las operaciones io-bound y lo eficiente que son las cpu-bound pero mas alla de eso no son comparables. 

**CONCLUSION**

Esta primer etapa de analisis nos ayudo a entender como funcionanban los procesos io-bench y cpu-bench de mejor manera... Dandonos cuenta de que:
1-Los procesos cpu-bench, suelen ejecutarse en menor tiempo, pero a medida que se corren más de ellos en paralelo el rendimiento empieza a empeorar, pues, toman por completo control del cpu hasta que el quantum termina.
2-En contraposicion, los procesos de tipo io-bench, se ejecutan más lento, pero, se pueden sumar la cantidad que se quiera en paralelo y el rendimiento sera el mismo, pues toman el control del cpu durante un periodo corto del tiempo, sin interferir entre ellos.

### EXPERIMENTO 2 (RR)

1- **¿Fue necesario modificar las métricas para que los resultados fueran comparables? ¿Por qué?**

No, ya que las metricas escogidas por nosotros son coherentes a los casos esperado cuando se cambia el quantum, es decir, la cantidad de interrupciones aumenta en ambos casos y las idas a dormir en el caso del iobench que es cuando son relevantes, aumentan o disminuyen. Cabe mencionar, que la metrica de operaciones por tick funciona debido a que se ajusta multiplicando por 1000 las operaciones; ya que en el caso de los io bound, al achicar el quantum los ticks aumentaban en una inmensa cantidad y teniendo en cuenta las pocas operaciones que hace en el cpu en relacion a la cantidad de ticks, ese numero era tan chica que xv6 al  no tener float lo convertia en 0; es por eso que ajustandolo multiplicando las operaciones por 1000 funciona la metrica. Esto se puede observar en las sisguientes imagenes viendo como disminuyen las opps por ticks : 


|![iobenchdistintosquantums](imagenes/iobench3quantums.png) | **Foto5**|
___
|![cpubenchdistintosquantums](imagenes/cpubenc10quantums.png)|**Foto 6**|






2-**¿Qué cambios se observan con respecto al experimento anterior? ¿Qué comportamientos se mantienen iguales?**

Se puede destacar que un quantum mayor significa mejor desempeño para los procesos CPU-bound, y un quantum más chico mejora el desempeño de los procesos IO-bound (siempre y cuando el quantum no sea demasiado chico), un quantum demasiado pequeño no ayuda a ningun tipo de proceso, perjudica a ambos porque obliga al SO a realizar demasiados cambios de contexto sin que los procesos puedan disponer del tiempo suficiente para ejecutarse. Habiendose dicho esto, el quantum inicial termina siendo el mejor en terminos de promover rendimiento, ya que permite realizar muchas mas operaciones por tick a ambos procesos. Podemos ver incluso que al reducir un quantum 10 veces menor, las operaciones por tick tienden a ser 10 veces menores (Observar este fenomeno en **Foto 5 y 6**). 
A pesar de eso, se mantiene el comportamiento en relacion al rendimiento cuando se ejecutan con otros procesos en paralelo, como habiamos mencionado en el Experimento 1. Por ejemplo, observar en las siguientes imagenes como con el Q=10000 y Q = 1000, los procesos pierden rendimiento al correrese en paralelo con uno de tipo CPU-bound por lo previamente mencionado.  

![1cpu3ioQmily10mil](imagenes/1cpu3ioQmily10mil.png)|**Foto 7**|
___

![1io3cpuQ1000y10000](imagenes/1io3cpuQ10y1000.png)|**Foto 8**| 


3- **¿Con un quantum más pequeño, se ven beneficiados los procesos iobound o los procesos cpubound?**

Al achicar el quantum los procesos io-bound teoricamente se verian beneficiados mientras que los cpu-bound se ven perjudicados, esto se debe a que el  sistema se hace mas interactivo y los procesos cpu-bound no pueden acaparar la cpu ya que se ven desplanificados continuamente dejando a los procesos io-bound que tienen menos tiempo de cpu ejecutarse mas rapido sin tener que esperarlos. Pero en este caso, ambos se ven perjudicados en relacion a operaciones por ticks ya que aumenta significativamente la cantidad de ticks, y  a medida que el quantum se hace mas pequeño, los cambios de contexto empiezan a ocupar gran parte de ese quantum perjudicando el rendimiento de ambos procesos aumentando asi los ticks. Observar este fenomeno en las **Fotos 5 y 6**. 

**CONCLUSION**

Los io-bench mejoran el rendimiento en el sentido que no pierden tiempo de ejecucion al reducir el quanto, mientras que, los cpu-bench pierden rendimiento al reducir el quanto debido a que las interrupciones aumentan.


# Parte 3 y 4 (MLFQ)

### EXPERIMENTO 1 (MLFQ)

Llegamos a la parte de implementacion de MLFQ, un planificador el cual penaliza a los procesos de CPU-bench, disminuyendo su prioridad a medida que son ejecutados, pues en este planificador, a medida que los procesos terminan con su quantum, son desplazados a colas de prioridad mas bajas. Por otro lado, los procesos de tipo IO-bench se ven plenamente beneficiados, pues, nunca disminuye su prioridad (nunca terminan su quantum debido a todas las interrupciones que tienen). 
Esto lo podemos notar en nuestro planificador en las siguientes imagenes:


![IOCPUMLFQ](imagenes/ExpiocpuMLFQ.png)|**Foto 9**|
___


Los procesos de tipo IO-bench ahora tardan la misma cantidad de elapsed ticks que los de tipo cpubench, cosa que antes no era para nada asi... Mejorando el rendimiento coinciderablemente de los procesos IO-bench. Los procesos de tipo cpu-bench ahora, son menos elegidos por el planificador en comparacion a los iobench.

|![3cpuMLFQ](imagenes/3cpuMLFQ.png)|**Foto 10**|
___


|![3ioMLFQ](imagenes/3ioMLFQ.png)|**Foto 11**|

A su vez tambien podemos notar lo siguente sobre el MLFQ:

![RRvsMLFQ](imagenes/RR%20vs%20MLFQ.png)|**Foto 12**|

En este caso al ejecutar varios procesos juntos de tipo cpubench e iobench, podemos notar que los de iobench terminan perdiendo toda la prioridad (debido a que el N es muy grande), llegando a un momento de la ejecucion en la cual el planificador deja de elegir a los procesos iobench, debido a el cumplimiento de la regla 2 (en la cual se elige a un proceso sobre otro con la misma prioridad, comparando la cantidad de veces que fue elegido). Como los iobound son elegidos muchas mas veces, sus elapsed ticks (Ultima columna de la imagen 12) de las ultimas ejecuciones son enormes (destruyendo todo el promedio) y asi decrementando las operaciones por tick. Observar Experimento iobench 10 &; 3 cpubench 10 & (Foto 12) : 

|![ExpMLFQ](imagenes/ExpMLFQ.png)|**Foto 13**|
___


**Analisis procesos IO-bench**

Como podemos ver en las siguientes imagenes los procesos de tipo iobench se mantienen con la misma cantidad de OPS promedio por tick practicamente sin imporatar cuantos procesos del mismo tipo se esten corriendo en paralelo (**foto 14**). Pero, por otro lado, a medida que los procesos de tipo cpubench se empiezan a meter entremedio el rendimiento decae completamente (**foto 15**). 

Esta respuesta es similar a lo que pasa con el planificador RR, pues no notamos diferencias entre planificadores a la hora de correr los experimentos.

|![3 iobench](imagenes/3iobenchMLFQ.png)|
**Foto 14**|
___

|![1 iobench 3 cpubench](imagenes/1iobench3cpubenchMLFQ.png)|
**Foto 15**|

**Analisis procesos CPU-bench** 

Al igual que en el otro planificador (RR), los procesos cpubench son los que empiezan a estorbar el rendimiento del resto. A medida que mas agregamos, mas tardan en ejecutarse los demas, esto lo podemos ver en las siguientes imagenes:

|![3 cpubench](imagenes/3cpubenchMLFQ.png)|**Foto 16**|

___
|![1 cpubench 3 iobench](imagenes/1cpubench3iobench.png)|**Foto 17**|
___

### EXPERIMENTO 2 (MLFQ)

Al reducir el Quantum a 10.000 y a 1000 podemos observar que sucede lo mismo que con la politica RR, los procesos IO-bound empiezan a ganar terreno y los CPU-bound decaen.
Finalmente, podemos concluir, que el "mejor" quantum para correr los experimentos siempre es el de 100.000, estuvimos durante horas corriendo los experimentos con quantum de 1000, los elapsed ticks de dichos experimentos son muchisimo mas grandes... Esto lo podemos ver en **foto 5 y 6**. En estos casos los cambios de contexto se llevan gran parte del uso del CPU, aumentando notablemente el tiempo de ejecucion de los procesos, tendiendo las OPS*1000/E_TICKS a practicamente 0 en los IO-bound y a un numero proporcionalmente muy chico en los CPU-bound.

![IOQuantumsreducidos](imagenes/iobenchMLFQQtms.png)

|**Foto 18**|
___
![CPUQuantumsreducidos](imagenes//cpuMLFQQtsm.png)

|**Foto 19**|
___

**Starvation**

Starvation es una situación en sistemas operativos donde un proceso nunca obtiene los recursos necesarios para avanzar, quedando bloqueado indefinidamente. Esto ocurre cuando otros procesos, con mayor prioridad o con acceso frecuente al cpu acaparan los recursos necesarios. 

En este laboratorio se puede producir starvation si hay muchos procesos IO ya que cuando se bloquea un proceso que no uso todo el quantum sube de prioridad, es decir, que un proceso devuelve el control al kernel antes de que termine el quantum. Por lo tanto va a mantener una prioridad alta todo el tiempo, por lo que los procesos de prioridad más baja nunca van a poder correr.

# ANALISIS DE LOS CASOS:

1 IOBENCH: Se observa un mejor escenario para los procesos io-bound ejecutados de manera solitaria cuando el quantum es de 100000 teniendo resultados ligeramente mejores que con el quantum reducido a 10000 y 1000, tanto en la politica RR como en MLFQ. 

![ioRRvsMLFQ](imagenes/ioRRvsMLFQ.png)|(**Foto 20**)|
___

3 IOBENCH: Este tipo de procesos sin importar cuantos se esten corriendo en paralelo tienen el mismo tiempo de ejecucion (elapsed tick) y las mismas OPS*1000/elapsed ticks, en ambos planificadores. Esto se debe a su naturaleza "solidaria", es decir, comparten equitativamente el uso del CPU.

1 CPUBENCH: Se observa un mejor escenario para los procesos io-bound cuando el quantum es de 100000 teniendo resultados ligeramente mejores que con el quantum reducido a 10000 y 1000, tanto en la politica RR como en MLFQ.

![cpuRRvsMLFQ](imagenes/cpuRRvsMLFQ.png)|(**Foto 21**)|
___

3 CPUBENCH: El desempeño de cada uno de los 3 procesos se mantiene en valores cercanos. Al igual que en el caso 3 se puede observar que implementar un menor quantum implica un peor desempeño para los procesos cpu-bound, llegando a puntos en los que tardan horas en ejecutarse. De igual manera, como ya explicamos anteriormente, a medida que aumentamos la cantidad de procesos CPU-bench el rendimiento empeora debido a su naturaleza "egoista" (acaparan todo el cpu durante mucho tiempo)

1 IOBENCH & 3 CPUBENCH: Al ejecutar un proceso io-bound en paralelo con 3 procesos cpu-bound, los procesos cpu-bound tienen un desempeño ligeramente menor a cuando se ejecutan en paralelo, sin embargo, el desempeño del proceso io-bound disminuye considerablemente a cuando se ejecuta solo, esto es porque los procesos CPU-bound perjudican a los IO-bound ya que tiene que esperar por el procesador que es ocupado por los procesos CPU-bound. A medida que se reduce el quantum podemos ver como el proceso iobound gana rendimiento por sobre los cpubound (en terminos de elapsed ticks); pero ambos procesos en ambos planificadores pierden operaciones por ciclos al reducir el quantum.(Ver **Foto 15 y Foto 2**)

1 CPUBENCH & 3 IOBENCH: Al ejecutar en paralelo un proceso CPU-bound y 3 IO-bound, se puede notar que los procesos bajan su desempeño esto es mas evidente en la politica RR. A medida que se reduce el quantum puede verse como los procesos IO-bound superan en rendimiento (en terminos de elapsed ticks) al proceso CPU-bound. (Ver **Foto 17 y Foto 4**)


# CONCLUSION FINAL

**Metodología de trabajo:**

La forma que tuvimos de realizar todo el laboratorio fue en reuniones grupales todos los integrantes del grupo. Primero para entender el funcionamiento del planificador de `xv6-riscv`, y luego para debatir y discutir en base a los experimentos, las preguntas del enunciado. 
Realizamos todas las mediciones en la misma computadora y cargamos todos los datos en tablas de "Google Sheets", para asi comparar cada uno de los experimentos. Algo positivo del trabajo es que aprendimos a debatir distintas opiniones, formar conclusiones, y sobretodo analisis del codigo de `xv6-riscv`