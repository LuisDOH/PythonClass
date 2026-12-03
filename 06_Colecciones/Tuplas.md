# Tuplas (`tuple`) en Python

En la programación, así como existen listas donde puedes agregar, borrar y cambiar datos libremente, también necesitamos estructuras para guardar **datos fijos y protegidos** que no deberían alterarse por accidente durante la ejecución del programa.

Para esto existen las **Tuplas (`tuple`)**.

## 1. ¿Qué es una Tupla y Cómo Funciona Lógicamente?

Piensa en una tupla como una **caja fuerte transparente o un documento plastificado**: puedes ver y leer toda la información que contiene en su interior, pero **no puedes borrar, agregar ni modificar** lo que ya está escrito ahí dentro.

### Analogía de la Vida Real

> 🪪 **"Tu fecha de nacimiento o tu CURP"**
> Una vez que naciste en una fecha determinada (por ejemplo: `15, "Marzo", 2005`), esos datos forman un paquete fijo que **nunca va a cambiar** a lo largo de tu vida. Si los guardaras en una lista, alguien podría cambiar el año por error; en una tupla quedan protegidos para siempre.

## 2. Estructura y Sintaxis en Python

Las tuplas se definen encerrando sus elementos entre **paréntesis `()`** y separándolos por **comas `,`**.

### Formas de crear una tupla

```python
# 1. Tupla con varios elementos (la forma más común)
coordenadas = (19.4326, -99.1332)
dias_semana = ("Lunes", "Martes", "Miércoles", "Jueves", "Viernes", "Sábado", "Domingo")

# 2. Tupla con distintos tipos de datos (heterogénea)
empleado = ("Laura Gómez", 1045, "Ingeniera de Software", True)

# 3. Tupla sin paréntesis (empaquetado de tupla)
colores_rgb = 255, 128, 0

# 4. ⚠️ Caso especial: Tupla de UN SOLO elemento (requiere coma al final)
tupla_unitaria = ("Único",)  # Sin la coma, Python lo toma como un texto normal (str)
```

## 3. Características Principales de las Tuplas

Para comprender cuándo y por qué usar una tupla en lugar de una lista, debes recordar estas **5 características fundamentales**:

1. **Son Inmutables (No modificables):** Esta es su característica estrella. Una vez creada la tupla, **no puedes cambiar sus valores, ni agregar nuevos, ni eliminarlos**. Si lo intentas, Python marcará un error (`TypeError`).
2. **Son Ordenadas:** Al igual que las listas, los elementos mantienen un orden fijo y cada uno tiene una posición exacta (**índice** que empieza en `0`).
3. **Permiten Duplicados:** Pueden almacenar valores repetidos sin problema, por ejemplo: `(10, 20, 10, 30)`.
4. **Son Heterogéneas:** Pueden mezclar números, cadenas de texto, booleanos e incluso listas u otras tuplas en su interior.
5. **Son Más Rápidas y Ligeras:** Al no necesitar espacio extra para crecer o modificarse, ocupan menos memoria en la computadora y Python las procesa más rápido que a las listas.

## 4. Acceso, Desempaquetado y Recorrido

Aunque no se pueden modificar, sí podemos consultar su información de varias maneras muy prácticas:

### A. Acceso por Índices y Rebanado (*Slicing*)

Funciona exactamente igual que en las listas, usando corchetes `[]` y empezando desde el índice `0`:

```python
estaciones = ("Primavera", "Verano", "Otoño", "Invierno")

print(estaciones[0])    # Imprime: Primavera
print(estaciones[-1])   # Imprime: Invierno (el último elemento)
print(estaciones[1:3])  # Imprime: ('Verano', 'Otoño')
```

### B. Desempaquetado de Tuplas (*Unpacking*)

Es una de las funciones más elegantes de Python. Permite extraer todos los valores de una tupla y asignarlos a variables individuales en una sola línea:

```python
# Supongamos que tenemos las dimensiones de una pantalla (ancho, alto)
resolucion = (1920, 1080)

# Desempaquetamos la tupla en dos variables distintas
ancho, alto = resolucion

print(f"El ancho de pantalla es: {ancho}px")  # 1920px
print(f"El alto de pantalla es: {alto}px")    # 1080px
```

> 💡 **Importante:** Debes colocar exactamente la misma cantidad de variables a la izquierda que la cantidad de elementos que tiene la tupla.

### C. Recorrer una Tupla con un Ciclo `for`

Puedes leer todos los elementos de una tupla uno por uno utilizando un bucle `for`:

```python
monedas_aceptadas = (1, 2, 5, 10, 20)

print("La máquina expendedora acepta monedas de:")
for moneda in monedas_aceptadas:
    print(f"- ${moneda} pesos")
```

## 5. Métodos y Funciones Disponibles para Tuplas

Debido a que las tuplas son inmutables, **no existen** métodos como `.append()`, `.remove()`, `.pop()` ni `.sort()`. Únicamente cuentan con **2 métodos propios** (de solo lectura):

| Método / Función | Descripción | Ejemplo | Resultado |
| :--- | :--- | :--- | :--- |
| **`.count(x)`** | Cuenta cuántas veces aparece el valor `x` dentro de la tupla. | `datos.count(5)` | Devuelve un entero |
| **`.index(x)`** | Devuelve la posición (índice) de la primera aparición de `x`. | `datos.index("Ana")` | Devuelve el índice |
| **`len(tupla)`** | Función nativa que indica cuántos elementos tiene la tupla. | `len(coordenadas)` | `2` |
| **`in`** | Operador para comprobar si un elemento existe en la tupla. | `10 in monedas` | `True` o `False` |

```python
calificaciones_fijas = (9, 10, 8, 10, 7, 10)

print("Cantidad de dieces:", calificaciones_fijas.count(10))  # Imprime: 3
print("Posición del 8:", calificaciones_fijas.index(8))       # Imprime: 2
print("Total de materias:", len(calificaciones_fijas))        # Imprime: 6
```

## 6. ¿Dónde y Cuándo se Usan las Tuplas? (Aplicaciones Reales)

En el desarrollo de software real, utilizamos tuplas siempre que queremos garantizar la **integridad de los datos**:

1. **Coordenadas Geográficas y Gráficas:**
   Ubicaciones GPS `(latitud, longitud)` o puntos en un plano `(x, y)` en videojuegos.
   ```python
   ubicacion_cdmx = (19.432608, -99.133209)
   ```
2. **Colores en Diseño y Videojuegos (RGB):**
   Un color puro como el rojo o el blanco siempre se compone de una terna fija de 3 valores: `(Rojo, Verde, Azul)`.
   ```python
   COLOR_BLANCO = (255, 255, 255)
   COLOR_NEGRO = (0, 0, 0)
   ```
3. **Catálogos Fijos y Configuraciones del Sistema:**
   Los meses del año, los días de la semana, los roles de usuario en un sistema (`("Admin", "Editor", "Invitado")`) o las tallas de ropa disponibles (`("CH", "M", "G", "XG")`).
4. **Registros de Bases de Datos:**
   Cuando consultas información histórica de una base de datos (como los datos de una factura ya emitida), los sistemas suelen entregarlos en tuplas para evitar que el código los altere accidentalmente.

## 7. Comparativa Rápida: Listas vs. Tuplas

| Característica | Lista (`list`) | Tupla (`tuple`) |
| :--- | :--- | :--- |
| **Símbolo** | Corchetes `[]` | Paréntesis `()` |
| **¿Se puede modificar?** | **Sí** (Mutable) | **No** (Inmutable) |
| **Uso de memoria** | Mayor | Menor (Más eficiente) |
| **Velocidad** | Estándar | Más rápida |
| **¿Cuándo usarla?** | Cuando los datos van a cambiar (carrito de compras, lista de tareas, alumnos inscritos). | Cuando los datos son constantes y no deben cambiar (coordenadas, días de la semana, configuraciones). |

## 8. Errores Comunes de Principiantes

1. **Intentar modificar un elemento directamente (`TypeError`):**
   * ❌ **Incorrecto:**
     ```python
     punto = (10, 20)
     punto[0] = 50  # Error: 'tuple' object does not support item assignment
     ```
   * ✅ **Solución:** Si realmente necesitas cambiar un dato, debes crear una tupla nueva o convertirla temporalmente a lista con `list(punto)`.

2. **Olvidar la coma en tuplas de un solo elemento:**
   * ❌ **Incorrecto:** `dato = (5)` $\rightarrow$ Python cree que es un número entero (`int`).
   * ✅ **Correcto:** `dato = (5,)` $\rightarrow$ Ahora sí es una tupla (`tuple`) de un elemento.
