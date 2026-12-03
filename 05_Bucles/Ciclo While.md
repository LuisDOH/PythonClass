# El Ciclo `while` (Mientras)

En programación, muchas veces necesitamos que la computadora repita una acción, pero **no sabemos exactamente cuántas veces** tendrá que hacerlo de antemano. Todo depende de que ocurra algún evento o de que se cumpla una condición.

Para resolver este tipo de situaciones utilizamos el **ciclo `while`** (que en español significa *"mientras"*).

---

## 1. ¿Qué es el Ciclo `while` y Cómo Funciona Lógicamente?

Piensa en el ciclo `while` como un **guardia de seguridad en una puerta**: antes de dejarte pasar a dar una vuelta por un circuito, siempre te hace una pregunta.

* Si respondes **"SÍ" (`True`)**, te deja entrar y ejecutar las instrucciones. Al terminar, regresas a la puerta y te vuelve a hacer la misma pregunta.
* Si respondes **"NO" (`False`)**, te cierra el paso y el ciclo termina por completo.

### Analogía de la Vida Real
> 🪣 **"MIENTRAS la cubeta no esté llena de agua, sigue abriendo la llave."**

No sabes si tomará 10 segundos o 35 segundos llenarla; simplemente revisas la condición (*"¿Sigue vacía?"*) una y otra vez hasta que deje de cumplirse.

### Flujo de Ejecución Paso a Paso

```text
          [ Inicio del ciclo ]
                   |
                   v
      +--> ¿Se cumple la condición? --[ Falso (False) ]--+
      |            |                                      |
      |     [ Verdadero (True) ]                          |
      |            |                                      |
      |            v                                      |
      |   Ejecutar bloque de código                       |
      |   (y actualizar variables)                        |
      |            |                                      |
      +------------+                                      v
                                                 [ Fin del ciclo ]
```

---

## 2. Estructura y Sintaxis en Python

La estructura del `while` es muy limpia y se compone de tres partes esenciales:

1. **Inicialización:** Crear la variable que servirá para evaluar la condición antes de entrar al ciclo.
2. **Condición:** La expresión lógica que Python evalúa en cada vuelta.
3. **Actualización:** Modificar la variable dentro del ciclo para que, en algún momento, la condición se vuelva falsa y el programa pueda terminar.

```python
# 1. Inicialización
energia = 3

# 2. Condición (mientras la energía sea mayor a 0)
while energia > 0:
    print(f"Corriendo... Energía restante: {energia}")
    
    # 3. Actualización (fundamental para no quedar atrapados para siempre)
    energia = energia - 1

print("Te has quedado sin energía. Fin del juego.")
```

---

## 3. Características Principales del Ciclo `while`

Para dominar esta herramienta, debes recordar estas 4 características clave:

1. **Iteraciones Indefinidas:** Está diseñado para escenarios donde el número de repeticiones es desconocido (depende del usuario, de un cálculo o de un sensor).
2. **Evaluación Previa (Pre-test):** La condición se revisa **antes** de ejecutar el bloque por primera vez. Si desde el inicio la condición es `False`, el código interno **no se ejecutará ni una sola vez**.
3. **Control Manual del Estado:** A diferencia del ciclo `for` (que avanza automáticamente por una lista o rango), en el `while` **tú eres el responsable** de actualizar las variables que controlan cuándo se detiene.
4. **Flexibilidad Total:** Puede detenerse por múltiples condiciones combinadas usando operadores lógicos (`and`, `or`, `not`).

---

## 4. ¿Dónde y Cuándo se Usa el Ciclo `while`? (Aplicaciones Reales)

En el desarrollo de software real, el ciclo `while` es indispensable en los siguientes escenarios:

### A. Validación de Datos de Entrada (Evitar errores del usuario)
Cuando necesitas asegurarte de que el usuario escriba un dato correcto antes de dejarlo avanzar en el programa (por ejemplo, que no ingrese edades negativas o calificaciones fuera de rango).

```python
edad = int(input("Ingresa tu edad (debe ser mayor a 0): "))

# Mientras el usuario escriba un dato inválido, seguimos pidiéndolo
while edad <= 0 or edad > 120:
    print("⚠️ Error: Edad no válida. Intenta de nuevo.")
    edad = int(input("Ingresa tu edad (debe ser mayor a 0): "))

print(f"Edad registrada correctamente: {edad} años.")
```

### B. Menús Interactivos de Aplicaciones
En cajeros automáticos, sistemas de punto de venta o aplicaciones de consola donde el usuario puede realizar varias operaciones hasta que elija explícitamente la opción *"Salir"*.

```python
opcion = ""

while opcion != "3":
    print("\n--- CAJERO AUTOMÁTICO ---")
    print("1. Consultar saldo")
    print("2. Realizar depósito")
    print("3. Salir")
    
    opcion = input("Elige una opción: ")
    
    if opcion == "1":
        print("Tu saldo actual es de $1,500.")
    elif opcion == "2":
        print("Depósito realizado con éxito.")
    elif opcion == "3":
        print("Gracias por usar nuestro servicio. ¡Hasta pronto!")
    else:
        print("Opción incorrecta, elige 1, 2 o 3.")
```

### C. Acumuladores con Meta Variable (Metas o Límites)
Cuando sumas cantidades que ingresan poco a poco hasta alcanzar o superar un límite establecido (como llenar un carrito de compras con presupuesto limitado o juntar dinero para una meta).

```python
meta = 500
ahorrado = 0

while ahorrado < meta:
    deposito = float(input("¿Cuánto dinero vas a guardar hoy?: $"))
    ahorrado = ahorrado + deposito
    print(f"Llevas ahorrado: ${ahorrado} de ${meta}")

print("🎉 ¡Felicidades! Has alcanzado tu meta de ahorro.")
```

### D. Videojuegos y Simulaciones (Game Loop)
Todos los videojuegos funcionan gracias a un gran ciclo `while` llamado *Game Loop*: **"MIENTRAS el jugador siga vivo y no haya cerrado el juego, actualiza los gráficos, lee los controles y mueve a los enemigos"**.

```python
vidas = 3

while vidas > 0:
    print(f"\nTienes {vidas} vidas. ¡Enfrentando al enemigo!")
    resultado = input("¿Ganaste la batalla? (si/no): ")
    
    if resultado == "no":
        vidas = vidas - 1
        print("Perdiste una vida.")

print("💀 GAME OVER.")
```

---

## 5. Instrucciones Especiales dentro de `while`

### `break` (Salida de Emergencia)
Permite romper y salir del ciclo inmediatamente cuando ocurre algo inesperado, sin esperar a que termine la vuelta ni a que se evalúe la condición principal.

```python
intentos = 0

while intentos < 3:
    clave = input("Ingresa tu PIN: ")
    if clave == "1234":
        print("✅ Acceso concedido.")
        break  # Sale del ciclo inmediatamente al acertar
    else:
        intentos = intentos + 1
        print(f"PIN incorrecto. Intentos restantes: {3 - intentos}")
```

### `while True` (Ciclo Infinito Controlado)
Es un patrón muy popular en Python donde se crea un ciclo intencionalmente infinito (`while True:`) y se coloca la condición de salida en medio del código usando un `if` acompañado de `break`.

```python
while True:
    palabra = input("Escribe algo (o escribe 'salir' para terminar): ")
    if palabra == "salir":
        break
    print(f"Escribiste: {palabra}")
```

---

## 6. Errores Comunes y Cómo Evitarlos

| Error | ¿Por qué ocurre? | Solución |
| :--- | :--- | :--- |
| **Bucle Infinito** | La condición nunca cambia a `False` porque olvidaste actualizar la variable dentro del bloque. | Asegúrate siempre de modificar la variable de control (sumar, restar o pedir nuevo `input()`). |
| **El ciclo nunca arranca** | La variable inicial ya hace que la condición sea `False` desde antes de empezar. | Revisa el valor inicial de tu variable antes de la línea del `while`. |
| **Error de Indentación** | Dejas la línea que actualiza la variable fuera de la sangría del `while`. | Verifica que todo lo que deba repetirse tenga exactamente 4 espacios hacia la derecha. |
