---
unit_title: "Unidad 2. Programación multihilo."
unidad: 2
seccion: ejemplos
---

Ejemplos completos y probados que explican paso a paso la [teoría](Apuntes.md) y sirven de ayuda para resolver las 💻 hojas de ejercicios, disponibles en Classroom. En cada ejemplo se indica el apartado de teoría que amplía y la hoja con la que ayuda.

## Índice

- [Ejemplo 1: Tres formas de crear un hilo](#ejemplo-1-tres-formas-de-crear-un-hilo)
- [Ejemplo 2: `start()` frente a `run()`](#ejemplo-2-start-frente-a-run)
- [Ejemplo 3: Esperar a otros hilos con `join()`](#ejemplo-3-esperar-a-otros-hilos-con-join)
- [Ejemplo 4: Cancelar una descarga con `interrupt()`](#ejemplo-4-cancelar-una-descarga-con-interrupt)
- [Ejemplo 5: Condición de carrera: la última entrada](#ejemplo-5-condición-de-carrera-la-última-entrada)
- [Ejemplo 6: Condición de carrera con un contador y sus soluciones](#ejemplo-6-condición-de-carrera-con-un-contador-y-sus-soluciones)
- [Ejemplo 7: Semáforo: el parking](#ejemplo-7-semáforo-el-parking)
- [Ejemplo 8: Interbloqueo: el tenedor y el cuchillo](#ejemplo-8-interbloqueo-el-tenedor-y-el-cuchillo)
- [Ejemplo 9: Productor-consumidor: la panadería](#ejemplo-9-productor-consumidor-la-panadería)

---

## Ejemplo 1: Tres formas de crear un hilo

Teoría relacionada: [5. Creación de hilos en Java](Apuntes.md#5-creación-de-hilos-en-java)

💻 Te ayuda con: Hoja 2.1

```java
public class CrearHilos {

    static class Saludo implements Runnable {
        @Override
        public void run() {
            System.out.println("Hola desde " + Thread.currentThread().getName());
        }
    }

    static class SaludoThread extends Thread {
        @Override
        public void run() {
            System.out.println("Hola desde " + getName());
        }
    }

    public static void main(String[] args) {
        // 1. Con Runnable
        Thread h1 = new Thread(new Saludo(), "Hilo-Runnable");
        h1.start();

        // 2. Heredando de Thread
        SaludoThread h2 = new SaludoThread();
        h2.setName("Hilo-Thread");
        h2.start();

        // 3. Con una lambda
        Thread h3 = new Thread(
                () -> System.out.println("Hola desde " + Thread.currentThread().getName()),
                "Hilo-Lambda");
        h3.start();

        System.out.println("Hola desde " + Thread.currentThread().getName());
    }
}
```

Salida de una ejecución:

```text
Hola desde Hilo-Thread
Hola desde Hilo-Runnable
Hola desde main
Hola desde Hilo-Lambda
```

Hay **cuatro hilos**: el principal (`main`) y los tres creados. El orden de los mensajes **cambia de una ejecución a otra**, porque lo decide el planificador.

<br>

---

## Ejemplo 2: `start()` frente a `run()`

Teoría relacionada: [5. Creación de hilos en Java](Apuntes.md#5-creación-de-hilos-en-java)

💻 Te ayuda con: Hoja 2.1

```java
public class StartRun {
    public static void main(String[] args) {
        Runnable tarea = () ->
                System.out.println("Me ejecuta: " + Thread.currentThread().getName());

        Thread hilo = new Thread(tarea);

        hilo.run();     // llamada a un método normal
        hilo.start();   // creación de un hilo nuevo
    }
}
```

Salida:

```text
Me ejecuta: main
Me ejecuta: Thread-0
```

- `hilo.run()` **no crea ningún hilo**: ejecuta el código de `run()` como un método normal, dentro del hilo `main`.
- `hilo.start()` crea un hilo nuevo (`Thread-0`) y es ese hilo el que ejecuta `run()`.

> **Error típico:** llamar a `run()` en lugar de `start()`. El programa compila y funciona, pero todo se ejecuta en un solo hilo.

<br>

---

## Ejemplo 3: Esperar a otros hilos con `join()`

Teoría relacionada: [6.1. Esperar a otro hilo: `join()`](Apuntes.md#61-esperar-a-otro-hilo-join)

💻 Te ayuda con: Hoja 2.1

Dos hilos preparan la cena a la vez y el hilo principal espera a que terminen los dos antes de anunciar que está lista.

```java
public class PrepararCena {
    public static void main(String[] args) throws InterruptedException {

        Thread ensalada = new Thread(() -> {
            try {
                Thread.sleep(1000);          // tarda 1 segundo
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("Ensalada lista");
        });

        Thread carne = new Thread(() -> {
            try {
                Thread.sleep(2000);          // tarda 2 segundos
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("Carne lista");
        });

        ensalada.start();
        carne.start();

        System.out.println("¿Carne en marcha? " + carne.isAlive());

        ensalada.join();   // espera a que termine la ensalada
        carne.join();      // espera a que termine la carne

        System.out.println("¿Carne en marcha? " + carne.isAlive());
        System.out.println("¡A cenar!");
    }
}
```

Salida:

```text
¿Carne en marcha? true
Ensalada lista
Carne lista
¿Carne en marcha? false
¡A cenar!
```

Los dos platos se preparan **a la vez**: el programa tarda unos 2 segundos, no 3. Sin los `join()`, el mensaje "¡A cenar!" aparecería antes de que los platos estuvieran listos.

<br>

---

## Ejemplo 4: Cancelar una descarga con `interrupt()`

Teoría relacionada: [6.4. Interrumpir un hilo: `interrupt()`](Apuntes.md#64-interrumpir-un-hilo-interrupt)

💻 Te ayuda con: Hoja 2.1

```java
public class Descarga {
    public static void main(String[] args) throws InterruptedException {

        Thread descarga = new Thread(() -> {
            for (int i = 10; i <= 100; i += 10) {
                try {
                    Thread.sleep(500);       // simula la descarga de un trozo
                } catch (InterruptedException e) {
                    System.out.println("Descarga cancelada al " + (i - 10)
                            + "%. Borrando archivo parcial.");
                    return;                  // el hilo decide terminar
                }
                System.out.println("Descargado " + i + "%");
            }
            System.out.println("Descarga completada");
        });

        descarga.start();

        Thread.sleep(1800);                  // el usuario espera un poco...
        System.out.println("El usuario pulsa Cancelar");
        descarga.interrupt();                // ...y cancela

        descarga.join();
        System.out.println("Fin del programa");
    }
}
```

Salida:

```text
Descargado 10%
Descargado 20%
Descargado 30%
El usuario pulsa Cancelar
Descarga cancelada al 30%. Borrando archivo parcial.
Fin del programa
```

El hilo principal no "mata" la descarga: le **avisa** con `interrupt()`. El `sleep()` del hilo de descarga lanza `InterruptedException`, y es el propio hilo el que decide terminar de forma ordenada.

<br>

---

## Ejemplo 5: Condición de carrera: la última entrada

Teoría relacionada: [8.1. Condición de carrera](Apuntes.md#81-condición-de-carrera)

💻 Te ayuda con: Hoja 2.2

Queda una entrada y dos personas intentan comprarla a la vez. El `sleep()` simula el tiempo que tarda el pago.

```java
public class Entradas {
    static int entradasLibres = 1;

    static void comprar(String cliente) {
        if (entradasLibres > 0) {
            try {
                Thread.sleep(100);           // procesando el pago...
            } catch (InterruptedException e) {
                return;
            }
            entradasLibres--;
            System.out.println(cliente + " ha comprado una entrada. Quedan: " + entradasLibres);
        } else {
            System.out.println(cliente + ": entradas agotadas");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread ana  = new Thread(() -> comprar("Ana"));
        Thread luis = new Thread(() -> comprar("Luis"));
        ana.start();
        luis.start();
        ana.join();
        luis.join();
    }
}
```

Salida:

```text
Luis ha comprado una entrada. Quedan: -1
Ana ha comprado una entrada. Quedan: 0
```

Los dos hilos comprueban `entradasLibres > 0` **antes** de que ninguno la decremente, así que los dos compran. Se ha vendido una entrada que no existía.

**Solución:** convertir el método en sección crítica con `synchronized`:

```java
static synchronized void comprar(String cliente) {
    // mismo código
}
```

Salida:

```text
Ana ha comprado una entrada. Quedan: 0
Luis: entradas agotadas
```

Ahora solo un hilo puede estar dentro de `comprar()` a la vez: el segundo espera a que el primero termine y, cuando entra, ya no quedan entradas.

<br>

---

## Ejemplo 6: Condición de carrera con un contador y sus soluciones

Teoría relacionada: [9.2. Operación atómica](Apuntes.md#92-operación-atómica) y [10.4. Métodos sincronizados](Apuntes.md#104-métodos-sincronizados)

💻 Te ayuda con: Hoja 2.2

Un hilo suma 1 cien mil veces y otro resta 1 cien mil veces. El resultado debería ser 0.

### Versión 1: sin sincronizar

```java
public class Carrera {
    static int cuenta = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta++; });
        Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta--; });

        sumador.start();
        restador.start();
        sumador.join();
        restador.join();

        System.out.println("Resultado: " + cuenta + " (debería ser 0)");
    }
}
```

Salida de dos ejecuciones:

```text
Resultado: -29386 (debería ser 0)
Resultado: 1246 (debería ser 0)
```

Cada ejecución da un valor distinto: es la condición de carrera del apartado 8.1, repetida miles de veces.

### Versión 2: con `volatile` (no funciona)

```java
static volatile int cuenta = 0;
```

```text
Resultado: -10819 (debería ser 0)
```

`volatile` garantiza que los hilos **vean** el valor actualizado, pero `cuenta++` sigue siendo de tres pasos y no es atómico.

### Versión 3: con métodos sincronizados

```java
static int cuenta = 0;

static synchronized void sumar()  { cuenta++; }
static synchronized void restar() { cuenta--; }

// los hilos llaman a sumar() y restar() en lugar de cuenta++ y cuenta--
Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) sumar(); });
Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) restar(); });
```

```text
Resultado: 0 (debería ser 0)
```

### Versión 4: con `AtomicInteger`

```java
static AtomicInteger cuenta = new AtomicInteger(0);

Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta.incrementAndGet(); });
Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta.decrementAndGet(); });

System.out.println("Resultado: " + cuenta.get() + " (debería ser 0)");
```

```text
Resultado: 0 (debería ser 0)
```

| Versión | ¿Resultado correcto? | Motivo |
|---|---|---|
| Sin sincronizar | ❌ | `cuenta++` no es atómico. |
| `volatile` | ❌ | Solo garantiza visibilidad, no atomicidad. |
| `synchronized` | ✅ | Solo un hilo a la vez puede modificar `cuenta`. |
| `AtomicInteger` | ✅ | El incremento es atómico. |

<br>

---

## Ejemplo 7: Semáforo: el parking

Teoría relacionada: [10.1. Semáforos](Apuntes.md#101-semáforos)

💻 Te ayuda con: Hoja 2.4

Un parking tiene 3 plazas y llegan 5 coches. Cada coche está aparcado 1 segundo.

```java
import java.util.concurrent.Semaphore;

public class Parking {
    static Semaphore plazas = new Semaphore(3);

    static void aparcar(String coche) {
        try {
            System.out.println(coche + " llega al parking");
            plazas.acquire();                // wait: espera si no hay plazas
            System.out.println(coche + " ENTRA");
            Thread.sleep(1000);              // tiempo aparcado
            System.out.println(coche + " SALE");
            plazas.release();                // signal: libera la plaza
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            String coche = "Coche " + i;
            new Thread(() -> aparcar(coche)).start();
        }
    }
}
```

Salida de una ejecución:

```text
Coche 2 llega al parking
Coche 1 llega al parking
Coche 3 llega al parking
Coche 5 llega al parking
Coche 4 llega al parking
Coche 2 ENTRA
Coche 3 ENTRA
Coche 1 ENTRA
Coche 2 SALE
Coche 3 SALE
Coche 4 ENTRA
Coche 1 SALE
Coche 5 ENTRA
Coche 4 SALE
Coche 5 SALE
```

Llegan los 5 coches, pero solo entran 3. Los otros dos esperan en `acquire()` y no entran hasta que algún coche sale y hace `release()`. Nunca hay más de 3 coches dentro a la vez.

<br>

---

## Ejemplo 8: Interbloqueo: el tenedor y el cuchillo

Teoría relacionada: [8.4. Interbloqueo](Apuntes.md#84-interbloqueo)

💻 Te ayuda con: Hoja 2.5

```java
public class Interbloqueo {
    static final Object tenedor  = new Object();
    static final Object cuchillo = new Object();

    public static void main(String[] args) {

        Thread ana = new Thread(() -> {
            synchronized (tenedor) {
                System.out.println("Ana coge el tenedor");
                try { Thread.sleep(100); } catch (InterruptedException e) { return; }
                System.out.println("Ana espera el cuchillo...");
                synchronized (cuchillo) {
                    System.out.println("Ana come");
                }
            }
        });

        Thread luis = new Thread(() -> {
            synchronized (cuchillo) {
                System.out.println("Luis coge el cuchillo");
                try { Thread.sleep(100); } catch (InterruptedException e) { return; }
                System.out.println("Luis espera el tenedor...");
                synchronized (tenedor) {
                    System.out.println("Luis come");
                }
            }
        });

        ana.start();
        luis.start();
    }
}
```

Salida:

```text
Ana coge el tenedor
Luis coge el cuchillo
Ana espera el cuchillo...
Luis espera el tenedor...
```

El programa **se queda colgado para siempre**, sin ningún mensaje de error. Hay que detenerlo a mano (en Eclipse, con el botón rojo *Terminate*).

- Ana tiene el tenedor y espera el cuchillo.
- Luis tiene el cuchillo y espera el tenedor.
- Ninguno suelta lo que tiene hasta comer, así que ninguno come.

**Solución:** que todos los hilos cojan los recursos **en el mismo orden**. Si Luis también cogiera primero el tenedor y después el cuchillo, el que no consiguiera el tenedor esperaría sin tener nada, y el otro podría comer.

<br>

---

## Ejemplo 9: Productor-consumidor: la panadería

Teoría relacionada: [10.6. Condiciones: `wait()` y `notify()`](Apuntes.md#106-condiciones-wait-y-notify)

💻 Te ayuda con: Hoja 2.3

Un panadero (productor) pone panes en un mostrador con capacidad para 3. Dos clientes (consumidores) compran.

- Si el mostrador está **lleno**, el panadero espera.
- Si el mostrador está **vacío**, los clientes esperan.

```java
public class Panaderia {

    static class Mostrador {
        private int panes = 0;
        private final int capacidad = 3;

        public synchronized void poner(int n) throws InterruptedException {
            while (panes == capacidad) {     // mostrador lleno
                wait();                      // el panadero espera
            }
            panes++;
            System.out.println("Panadero pone el pan " + n + ". En el mostrador: " + panes);
            notifyAll();                     // avisa a los clientes
        }

        public synchronized void comprar(String cliente) throws InterruptedException {
            while (panes == 0) {             // mostrador vacío
                System.out.println(cliente + " espera: no hay pan");
                wait();                      // el cliente espera
            }
            panes--;
            System.out.println(cliente + " compra un pan. Quedan: " + panes);
            notifyAll();                     // avisa al panadero
        }
    }

    public static void main(String[] args) {
        Mostrador mostrador = new Mostrador();

        Thread panadero = new Thread(() -> {
            try {
                for (int i = 1; i <= 6; i++) {
                    Thread.sleep(500);       // tarda en hacer cada pan
                    mostrador.poner(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Runnable cliente = () -> {
            try {
                for (int i = 0; i < 3; i++) {
                    mostrador.comprar(Thread.currentThread().getName());
                    Thread.sleep(300);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        panadero.start();
        new Thread(cliente, "Ana").start();
        new Thread(cliente, "Luis").start();
    }
}
```

Inicio de una ejecución:

```text
Ana espera: no hay pan
Luis espera: no hay pan
Panadero pone el pan 1. En el mostrador: 1
Ana compra un pan. Quedan: 0
Luis espera: no hay pan
Ana espera: no hay pan
Panadero pone el pan 2. En el mostrador: 1
Luis compra un pan. Quedan: 0
...
```

Fíjate en que **Luis espera dos veces seguidas**: cuando el panadero pone el pan 1, se despiertan Ana y Luis, pero Ana se lo lleva primero. Luis vuelve a comprobar la condición del `while`, ve que no hay pan y vuelve a esperar. Si se hubiera usado `if` en lugar de `while`, Luis habría intentado comprar un pan que ya no existía.
