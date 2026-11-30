# Tarea · Parking público · Semáforos, synchronized y monitores
PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: [Escribe aquí tu nombre y apellidos]

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
| :--- | :--- | :--- | :---: |
| 1 | Nivel1SinControl | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | Nivel2Synchronized | TODO 2a-2c | ☑ |
| 3 | Nivel3Semaforos | TODO 3a-3g | ☑ |
| 4 | Nivel4Monitor | TODO 4a-4c | ☑ |

## Capturas

### Nivel 2 · `Nivel2Synchronized`
```text
===== CIERRE DEL NIVEL 2 =====
Coches que aparcaron: 3 · se fueron sin aparcar: 5
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra (6 €)
  OK     Al cerrar quedan 3 plazas libres
  PERO   5 coches se han ido sin aparcar: nadie espera su turno.
```
foto

### Nivel 3 · `Nivel3Semaforos`
```text
===== CIERRE DEL NIVEL 3 =====
Pagos: 7 · recaudado: 14 €
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra
  OK     Al cerrar, el semáforo tiene sus 3 permisos
  Han aparcado 7 de 8 coches (el impaciente puede irse sin aparcar).
```
foto

### Nivel 4 · `Nivel4Monitor`
```text
===== CIERRE DEL NIVEL 4 =====
  OK     Han aparcado los 8 coches (recaudado 16 €)
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     Al cerrar quedan 3 plazas libres
```
foto

## Respuestas a «Para pensar»

### Nivel 1
1. Quita Util.dormir(5); de entrar() y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?
   No falla siempre en todas las ejecuciones porque el planificador de hilos es no determinista y, al quitar ese retardo, la ventana de condición de carrera se hace más estrecha. Aun así, **no significa que el programa sea correcto**: sigue existiendo una condición de carrera (*check-then-act* en `libres`, actualizaciones no atómicas y lectura sin sincronización), por lo que en otras ejecuciones puede volver a fallar.

2. Si cambias libres-- por libres = libres - 1, ¿se arregla algo? ¿Por qué?
   No se arregla nada porque `libres = libres - 1` realiza exactamente las mismas operaciones no atómicas que `libres--` (leer `libres`, restar 1 y escribir el resultado), por lo que sigue habiendo condición de carrera entre hilos.

### Nivel 2
1. entrar() devuelve las plazas que quedan en vez de que el coche las lea después con getLibres(). ¿Qué podría pasar si las leyera después?
   Si el coche llamara a `getLibres()` fuera de `entrar()`, tras soltar el cerrojo otro hilo podría haber entrado o salido en ese intervalo y devolvería un número de plazas libres desactualizado que no refleja el estado en el momento en que ese coche entró.

2. Quita synchronized solo de salir(). ¿Qué comprobación puede fallar ahora?
   Puede fallar la comprobación de **que la caja cuadra** (y también la de plazas libres al cerrar), porque dos coches que salen a la vez pueden leer el mismo valor de `recaudado` antes de sumar su pago (`caja + euros`), perdiéndose dinero recaudado y desincronizando el estado de `libres` y `dentro`.

### Nivel 3
1. Cambia new Semaphore(PLAZAS, true) por new Semaphore(PLAZAS). ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?
   Con `fair = false` no se garantiza el orden FIFO de llegada: al liberarse un permiso, otro hilo puede adelantarse a los que llevaban esperando. Con muchos coches puede producirse *starvation* (inanición) en algún hilo que quede esperando indefinidamente.

2. Mueve plazas.release() fuera del finally, justo después de pagar. ¿En qué situación dejaría de funcionar?
   Si se produce una excepción o interrupción antes de llegar a `plazas.release()` (por ejemplo mientras el coche está aparcado o durante el pago en el cajero), el permiso de la plaza no se devolvería nunca y se perdería una plaza del parking de forma permanente.

3. ¿Qué pasaría si el cajero fuera new Semaphore(2)? ¿Y new Semaphore(0)?
    - Con `new Semaphore(2)`: podrían pagar hasta **2 coches a la vez** en el cajero (aunque `Caja` siga sincronizada y no se pierda dinero, se pierde la exclusión mutua de un único cajero).
    - Con `new Semaphore(0)`: no hay permisos iniciales, por lo que el primer coche que intente hacer `cajero.acquire()` se quedaría bloqueado indefinidamente esperando un `release()` que nadie ejecuta.

### Nivel 4
1. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?
    - El coche que espera plaza en `wait()` está en estado **`WAITING`** (`WAIT`).
    - El coche que está aparcado durmiendo con `Util.dormir(...)` está en estado **`TIMED_WAITING`** (`TWAIT`).
      No son el mismo porque `wait()` espera de forma indefinida hasta recibir una notificación (`notify()`/`notifyAll()`), mientras que `sleep(...)` espera un tiempo acotado conocido de antemano.

2. Cambia notifyAll() por notify(). Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?
   Aquí sigue funcionando porque todos los hilos que esperan lo hacen por la misma condición (`libres > 0`). Dejaría de funcionar (pudiendo causar *lost wakeups* o bloqueo) en monitores donde distintos hilos esperan **condiciones diferentes** sobre el mismo objeto (por ejemplo, productores esperando hueco y consumidores esperando elementos), ya que `notify()` despierta a un solo hilo arbitrario que podría no cumplir su condición.

3. Cambia el while por if y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.
   Puede fallar la comprobación de **que nunca hubo más coches que plazas** (`maxDentro <= PLAZAS`) y/o la de plazas libres al cerrar.
   **Secuencia concreta:** con 3 plazas (`PLAZAS = 3`), entran C1, C2 y C3 (`libres = 0`). Llegan C4 y C5, ven `libres == 0` y entran en `wait()`. Sale C1, pone `libres = 1` y llama a `notifyAll()`, despertando a C4 y C5. Con `if`, si ambos pasan la comprobación sin volver a verificar si sigue habiendo plaza libre tras recuperar el cerrojo (o ante un despertar espurio), ambos restan `libres` (`1 -> 0 -> -1`) y entran más coches de los permitidos.

## Uso de IA
Se ha utilizado asistencia de IA para revisar la sincronización de los niveles, verificar el cumplimiento de las comprobaciones y ordenar el readme con más profesionalidad.