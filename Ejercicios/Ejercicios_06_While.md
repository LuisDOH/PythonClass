# Ejercicios Prácticos de Python: El Ciclo `while` en la Vida Real

## 🎯 Instrucciones Generales

1. Analiza cada escenario e identifica **cuál es la condición que mantiene activo al ciclo**.
2. Asegúrate de **inicializar** tus variables antes del `while` y **actualizarlas** dentro del bloque para evitar ciclos infinitos.
3. Prueba cada programa con varios casos distintos (datos válidos, datos erróneos, límites, etc.).

## 📝 Lista de Ejercicios

### 1. Validación de Edad para Registro (Filtro de entrada)

* **Escenario:** Un formulario de registro en línea solicita la edad del usuario. Para evitar errores de captura, el sistema no debe dejar avanzar si la persona ingresa una edad negativa, cero o mayor a 120 años.
* **Tarea:** Pide al usuario su edad. Utiliza un ciclo `while` para seguir pidiendo el dato *mientras* la edad ingresada sea menor o igual a `0` o mayor a `120`. Cuando ingrese un valor válido, muestra un mensaje de confirmación.
* **Ejemplo de ejecución:**
  ```text
  Ingresa tu edad: -5
  Error: Edad no válida. Intenta de nuevo.
  Ingresa tu edad: 150
  Error: Edad no válida. Intenta de nuevo.
  Ingresa tu edad: 22
  Edad registrada correctamente: 22 años.
  ```

### 2. Alcancía Digital para Meta de Ahorro (Acumulador)

* **Escenario:** Un estudiante quiere juntar dinero para comprarse unos audífonos nuevos que cuestan **$1,500**. Cada día guarda una cantidad distinta de dinero en su alcancía.
* **Tarea:** Define una meta de `1500` y un acumulador `ahorrado = 0`. Utiliza un ciclo `while` que pida continuamente cuánto dinero desea depositar hoy y lo sume al total, *mientras* el dinero ahorrado sea menor a la meta. Al llegar o superar la meta, felicítalo e indica cuánto dinero juntó en total.
* **Ejemplo de ejecución:**
  ```text
  ¿Cuánto vas a ahorrar hoy?: 500
  Llevas ahorrado: $500.0 de $1500
  ¿Cuánto vas a ahorrar hoy?: 700
  Llevas ahorrado: $1200.0 de $1500
  ¿Cuánto vas a ahorrar hoy?: 400
  ¡Felicidades! Alcanzaste tu meta. Total ahorrado: $1600.0
  ```

### 3. Bloqueo de Cajero Automático por PIN Incorrecto (Intentos limitados)

* **Escenario:** Por seguridad, un cajero automático solo permite **3 intentos** para ingresar el NIP correcto (`"4321"`). Si el usuario falla las 3 veces, la tarjeta se bloquea.
* **Tarea:** Utiliza un ciclo `while` que controle tanto los intentos realizados como si ya acertó la clave. Si ingresa el NIP correcto antes de agotar sus 3 oportunidades, muestra *"Bienvenido a tu cuenta"* y detén el ciclo. Si agota los 3 intentos, muestra *"Tarjeta bloqueada por seguridad"*.
* **Ejemplo de ejecución:**
  ```text
  Ingresa tu NIP (Intento 1 de 3): 1111
  NIP incorrecto.
  Ingresa tu NIP (Intento 2 de 3): 2222
  NIP incorrecto.
  Ingresa tu NIP (Intento 3 de 3): 3333
  NIP incorrecto.
  Tarjeta bloqueada por seguridad. Acude a sucursal.
  ```

### 4. Caja Registradora de Tienda (Centinela / Valor de parada)

* **Escenario:** Un cajero de una tienda de abarrotes escanea los precios de los productos de un cliente uno por uno. Como cada cliente lleva una cantidad diferente de artículos, el cajero escribe `0` para indicar que ya terminó de escanear y desea cobrar.
* **Tarea:** Pide el precio de un producto. Mientras el precio sea diferente de `0`, súmalo al total de la cuenta y vuelve a pedir el siguiente precio. Al escribir `0`, muestra el monto total a pagar y cuántos productos se cobraron.
* **Ejemplo de ejecución:**
  ```text
  Precio del producto (0 para terminar): 45.50
  Precio del producto (0 para terminar): 120
  Precio del producto (0 para terminar): 34.50
  Precio del producto (0 para terminar): 0
  Total de artículos: 3
  Total a pagar: $200.0
  ```

### 5. Control de Capacidad en un Elevador (Límite de peso)

* **Escenario:** Un elevador tiene una capacidad máxima de seguridad de **400 kg**. Las personas van subiendo de una en una y el sensor registra su peso.
* **Tarea:** Usa un ciclo `while` para pedir el peso de cada persona que sube al elevador. Mientras el peso acumulado no supere los 400 kg, permite el acceso y muestra cuánto peso disponible queda. Si al subir una persona se rebasa el límite de 400 kg, muestra una alerta de *"Exceso de peso, la última persona debe bajar"* y detén el ciclo.
* **Ejemplo de ejecución:**
  ```text
  Peso de la persona que sube (kg): 85
  Peso actual en elevador: 85.0 kg (Disponible: 315.0 kg)
  Peso de la persona que sube (kg): 250
  Peso actual en elevador: 335.0 kg (Disponible: 65.0 kg)
  Peso de la persona que sube (kg): 90
  ¡Alerta! Exceso de peso (425.0 kg). La última persona debe bajar.
  ```

### 6. Menú Interactivo de Taquería (Ciclo controlado por opción)

* **Escenario:** Una pantalla de autoatención en una taquería permite al cliente agregar órdenes a su pedido hasta que elija la opción de finalizar y pagar.
* **Tarea:** Muestra un menú en pantalla con las siguientes opciones:
  1. Taco de asada ($30)
  2. Taco al pastor ($25)
  3. Refresco ($20)
  4. Finalizar pedido
  Utiliza un ciclo `while` que repita el menú hasta que el usuario elija la opción `4`. Ve sumando el costo de cada producto elegido y al final imprime el total de su cuenta.
* **Ejemplo de ejecución:**
  ```text
  --- MENÚ TAQUERÍA ---
  1. Taco de asada ($30) | 2. Taco al pastor ($25) | 3. Refresco ($20) | 4. Pagar
  Elige una opción: 1
  Agregado: Taco de asada. Subtotal: $30
  Elige una opción: 3
  Agregado: Refresco. Subtotal: $50
  Elige una opción: 4
  Pedido finalizado. Tu total a pagar es: $50
  ```

### 7. Descarga de Archivo con Barra de Progreso (Incremento constante)

* **Escenario:** Un gestor de descargas muestra el avance porcentual de un archivo pesado desde `0%` hasta llegar al `100%`.
* **Tarea:** Pide al usuario de cuánto en cuánto avanza la velocidad de descarga por segundo (por ejemplo: `15` para avanzar 15% cada paso). Usa un ciclo `while` que parta de `progreso = 0` y vaya sumando ese porcentaje en cada vuelta *mientras* el progreso sea menor a `100` (asegúrate de que al final no imprima más de 100%).
* **Ejemplo de ejecución:**
  ```text
  Ingresa el porcentaje de avance por segundo: 35
  Descargando... 35% completado
  Descargando... 70% completado
  Descargando... 100% completado
  ¡Descarga finalizada con éxito!
  ```

### 8. Control de Inventario en Tienda de Tenis (Agotamiento de stock)

* **Escenario:** Una tienda tiene una edición limitada de **15 pares de tenis** en bodega. Los clientes van llegando y compran entre 1 y 3 pares por persona hasta que se agota la mercancía.
* **Tarea:** Inicia con `stock = 15`. Mientras el stock sea mayor a `0`, pregunta al cliente cuántos pares desea comprar. Si hay suficientes pares disponibles, réstalos del inventario y muestra cuántos quedan. Si pide más de los que quedan en bodega, avísale cuántos quedan disponibles sin restarlos.
* **Ejemplo de ejecución:**
  ```text
  Pares disponibles: 15. ¿Cuántos deseas comprar?: 6
  Compra exitosa. Quedan 9 pares disponibles.
  Pares disponibles: 9. ¿Cuántos deseas comprar?: 10
  Lo sentimos, solo nos quedan 9 pares disponibles.
  Pares disponibles: 9. ¿Cuántos deseas comprar?: 9
  Compra exitosa. Quedan 0 pares disponibles.
  ¡Inventario agotado! Gracias por su preferencia.
  ```

### 9. Juego de Adivinar el Número Secreto (Pistas de mayor o menor)

* **Escenario:** En una feria hay un juego digital donde el participante debe adivinar un número secreto entre el 1 y el 50. El sistema le ayuda diciéndole si el número que busca es más alto o más bajo.
* **Tarea:** Define un número secreto en una variable (por ejemplo: `secreto = 34`). Pide al jugador que ingrese un número. Mientras no adivine el número, indícale si *"El número secreto es MAYOR"* o *"El número secreto es MENOR"* y vuelve a pedir otro intento. Cuenta cuántos intentos le tomó ganar.
* **Ejemplo de ejecución:**
  ```text
  Adivina el número (1 al 50): 25
  Pista: El número secreto es MAYOR.
  Adivina el número (1 al 50): 40
  Pista: El número secreto es MENOR.
  Adivina el número (1 al 50): 34
  ¡Correcto! Adivinaste el número en 3 intentos.
  ```

### 10. Cálculo de Promedio de Calificaciones sin Límite Fijo

* **Escenario:** Un profesor desea calcular el promedio de las calificaciones de sus alumnos, pero cada grupo tiene una cantidad distinta de estudiantes, así que prefiere ingresar notas hasta escribir `-1` para terminar.
* **Tarea:** Utiliza un ciclo `while` para pedir calificaciones (del 0 al 10) continuamente hasta que el profesor escriba `-1`. Valida que no se incluya el `-1` en la suma ni en el conteo de alumnos. Al finalizar, muestra cuántos alumnos fueron evaluados y el promedio general del grupo.
* **Ejemplo de ejecución:**
  ```text
  Ingresa calificación (-1 para terminar): 8.5
  Ingresa calificación (-1 para terminar): 9.0
  Ingresa calificación (-1 para terminar): 7.5
  Ingresa calificación (-1 para terminar): -1
  Total de alumnos evaluados: 3
  Promedio general del grupo: 8.33
  ```
