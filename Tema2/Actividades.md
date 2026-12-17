---
unit_title: "Unidad 2. Programación multihilo."
unidad: 2
seccion: actividades
---

📝 Actividades para trabajar en clase la teoría de la unidad. Se hacen después de explicar cada apartado: cada bloque indica el apartado de la [teoría](Apuntes.md) con el que se relaciona.

## Índice

- [Actividad 1. Proceso o hilo](#actividad-1-proceso-o-hilo)
- [Actividad 2. Hilos en tu día a día](#actividad-2-hilos-en-tu-día-a-día)
- [Actividad 3. Una aplicación que se congela](#actividad-3-una-aplicación-que-se-congela)
- [Actividad 4. ¿Compartido o propio?](#actividad-4-compartido-o-propio)
- [Actividad 5. Los estados en un supermercado](#actividad-5-los-estados-en-un-supermercado)
- [Actividad 6. Varias ejecuciones](#actividad-6-varias-ejecuciones)
- [Actividad 7. `start()` o `run()`](#actividad-7-start-o-run)
- [Actividad 8. Equivalencias](#actividad-8-equivalencias)
- [Actividad 9. Identifica el problema](#actividad-9-identifica-el-problema)
- [Actividad 10. Reproduce la tabla](#actividad-10-reproduce-la-tabla)
- [Actividad 11. Condiciones de Bernstein](#actividad-11-condiciones-de-bernstein)
- [Actividad 12. Encuentra la sección crítica](#actividad-12-encuentra-la-sección-crítica)
- [Actividad 13. Semáforos en la vida real](#actividad-13-semáforos-en-la-vida-real)
- [Actividad 14. Sigue el semáforo](#actividad-14-sigue-el-semáforo)
- [Actividad 15. Arregla la reserva](#actividad-15-arregla-la-reserva)
- [Actividad 16. Diseña una aplicación multihilo](#actividad-16-diseña-una-aplicación-multihilo)

---

## 1. CONCEPTO DE HILO

Teoría relacionada: [1. Concepto de hilo](Apuntes.md#1-concepto-de-hilo)

#### Actividad 1. Proceso o hilo

Indica en cada caso si se trata de **dos procesos** o de **dos hilos** de un mismo proceso, y justifica tu respuesta:
- Tienes abiertos a la vez Spotify y Visual Studio Code.
- WhatsApp Desktop recibe un mensaje mientras estás escribiendo otro.
- Un videojuego calcula las físicas mientras dibuja la pantalla.
- El programa Java del ejercicio 5 de la Hoja 1.2 lanza `Aleatorio`.

#### Actividad 2. Hilos en tu día a día

Elige una aplicación que uses habitualmente (navegador, juego, app de mensajería, editor de vídeo…) y describe **tres tareas** que creas que realiza en hilos distintos. Explica qué pasaría si todas se hicieran en un solo hilo.

---

## 2. MULTITAREA CON HILOS

Teoría relacionada: [2. Multitarea con hilos](Apuntes.md#2-multitarea-con-hilos)

#### Actividad 3. Una aplicación que se congela

Seguro que alguna vez una aplicación se ha quedado "congelada" (*No responde*) mientras hacía algo. Describe un caso que te haya pasado y explica, usando el concepto de hilo, por qué crees que ocurrió y cómo se podría haber evitado.

---

## 3. RECURSOS COMPARTIDOS POR HILOS

Teoría relacionada: [3. Recursos compartidos por hilos](Apuntes.md#3-recursos-compartidos-por-hilos)

#### Actividad 4. ¿Compartido o propio?

En el siguiente código, dos hilos ejecutan el método `contar()` sobre el mismo objeto. Indica qué variables son **compartidas** por los dos hilos y cuáles son **propias** de cada uno:
```java
class Contador {
    static int total = 0;
    int visitas = 0;

    void contar() {
        int parcial = 0;
        for (int i = 0; i < 10; i++) {
            parcial++;
        }
        visitas += parcial;
        total += parcial;
    }
}
```

---

## 4. ESTADOS DE UN HILO

Teoría relacionada: [4. Estados de un hilo](Apuntes.md#4-estados-de-un-hilo)

#### Actividad 5. Los estados en un supermercado

Una cajera de supermercado se comporta como un hilo. Indica qué estado corresponde a cada situación:
- Ha fichado, pero todavía no ha abierto su caja.
- Está pasando los productos de un cliente por el lector.
- Está esperando a que un cliente encuentre la tarjeta en el bolso.
- Su caja está abierta y lista, pero el encargado le ha pedido que espere porque otra cajera está usando la impresora de tickets compartida.
- Ha terminado su turno y se ha ido a casa.

---

## 5. CREACIÓN DE HILOS EN JAVA

Teoría relacionada: [5. Creación de hilos en Java](Apuntes.md#5-creación-de-hilos-en-java)

#### Actividad 6. Varias ejecuciones

Copia el ejemplo del apartado 5.1, ejecútalo **cinco veces** y anota en qué orden aparecen los mensajes. ¿Sale siempre igual? Explica por qué.

#### Actividad 7. `start()` o `run()`

Ejecuta el siguiente código y explica la diferencia entre las dos líneas de salida:
```java
Runnable tarea = () -> System.out.println("Me ejecuta: " + Thread.currentThread().getName());
Thread hilo = new Thread(tarea);
hilo.run();
hilo.start();
```

---

## 6. GESTIÓN DE HILOS

Teoría relacionada: [6. Gestión de hilos](Apuntes.md#6-gestión-de-hilos)

#### Actividad 8. Equivalencias

Relaciona cada situación con el método de `Thread` que utilizarías:
- Un programa de copias de seguridad debe esperar a que terminen los tres hilos que copian carpetas antes de mostrar "Copia completada".
- Un juego quiere que un enemigo se mueva una casilla cada segundo.
- El usuario pulsa "Cancelar" en una descarga que se está haciendo en otro hilo.
- Antes de mostrar los resultados, el programa quiere comprobar si el hilo de cálculo sigue trabajando.

---

## 8. PROBLEMAS DE LA CONCURRENCIA

Teoría relacionada: [8. Problemas de la concurrencia](Apuntes.md#8-problemas-de-la-concurrencia)

#### Actividad 9. Identifica el problema

Indica qué problema de concurrencia describe cada situación:
- Dos cajeros automáticos retiran 100 € a la vez de una cuenta con 150 €, y los dos lo permiten.
- En una rotonda colapsada, cada coche espera a que se mueva el de delante, que a su vez espera al siguiente, hasta cerrar el círculo.
- En una impresora compartida, los trabajos cortos siempre pasan delante y un documento largo nunca llega a imprimirse.
- Dos robots de un almacén se encuentran de frente y los dos giran a la vez hacia el mismo lado una y otra vez.
- Un hilo marca `terminado = true`, pero otro hilo sigue viendo `false` y no se entera.

#### Actividad 10. Reproduce la tabla

Partiendo de `cuenta = 10`, construye una tabla como la del apartado 8.1 en la que el resultado final sea **11** en lugar de 9.

---

## 9. SINCRONIZACIÓN

Teoría relacionada: [9. Sincronización](Apuntes.md#9-sincronización)

#### Actividad 11. Condiciones de Bernstein

Indica qué parejas de instrucciones pueden ejecutarse en paralelo según las condiciones de Bernstein. Para las que no, indica qué condición incumplen:
```java
S1: precio = base * 1.21;
S2: descuento = base * 0.10;
S3: base = 50;
S4: total = precio - descuento;
```
Parejas: S1-S2, S1-S3, S1-S4, S2-S4.

#### Actividad 12. Encuentra la sección crítica

Una aplicación de reservas de un restaurante permite que varios usuarios reserven mesa a la vez. Cada petición se atiende en un hilo que ejecuta este método. Señala qué líneas forman la sección crítica y explica qué podría pasar si dos hilos las ejecutan a la vez:
```java
void reservar(String cliente) {
    System.out.println("Atendiendo a " + cliente);
    if (mesasLibres > 0) {
        mesasLibres--;
        System.out.println("Mesa reservada para " + cliente);
    } else {
        System.out.println("No quedan mesas");
    }
    enviarEmailConfirmacion(cliente);
}
```

---

## 10. MECANISMOS DE SINCRONIZACIÓN

Teoría relacionada: [10. Mecanismos de sincronización](Apuntes.md#10-mecanismos-de-sincronización)

#### Actividad 13. Semáforos en la vida real

Indica con qué valor inicializarías un semáforo para controlar cada situación, y si sería un mutex:
- Una sala de estudio de la biblioteca con 20 puestos.
- El único baño de un tren.
- Un centro de lavado con 4 boxes.
- Una impresora compartida por toda la clase.

#### Actividad 14. Sigue el semáforo

Un semáforo controla las 2 pistas de una pista de pádel y empieza con valor 2. Llegan cuatro parejas (A, B, C y D) en ese orden y luego la pareja A termina. Completa una tabla con el valor del semáforo y quién está jugando y quién esperando después de cada acción.

#### Actividad 15. Arregla la reserva

Modifica el método `reservar()` de la Actividad 12 para que sea seguro cuando lo usan varios hilos a la vez. Hazlo de dos formas: con un **método sincronizado** y con un **bloque sincronizado**. ¿Cuál es mejor en este caso? ¿Por qué?

---

## 11. PROGRAMACIÓN MULTIHILO

Teoría relacionada: [11. Programación multihilo](Apuntes.md#11-programación-multihilo)

#### Actividad 16. Diseña una aplicación multihilo

Una aplicación de **videollamadas** debe capturar la cámara, capturar el micrófono, enviar los datos por la red, recibir los datos del otro usuario y mostrarlos en pantalla, y permitir escribir en el chat. Aplica las tres fases de diseño:
- Enumera las tareas (descomposición funcional).
- Decide qué hilos crearías y qué datos compartirían (partición).
- Indica qué datos compartidos necesitarían sincronización y por qué.
