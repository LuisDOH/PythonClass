# Ejercicios Prácticos de Python: Listas y Ciclos `for`

## 🎯 Instrucciones Generales

1. Lee atentamente el escenario de cada problema.
2. Identifica si necesitas **recorrer una lista predefinida** o **llenar una lista vacía (`[]`)** utilizando `.append()`.
3. Utiliza variables acumuladoras o contadoras cuando necesites calcular totales, promedios o conteos.
4. Ejecuta y prueba tu código con distintos valores para verificar su funcionamiento.

---

## 📝 Lista de Ejercicios

### 1. Ticket de Supermercado (Suma de productos)
* **Escenario:** Una caja registradora tiene almacenados los precios de los artículos que un cliente lleva en su carrito.
* **Tarea:** Crea una lista llamada `precios = [45.50, 120.00, 18.75, 89.90, 210.00]`. Utiliza un ciclo `for` para recorrer la lista, imprimir cada precio con formato de moneda y calcular el total a pagar al final.
* **Ejemplo de salida:**
  ```text
  Artículo: $45.5
  Artículo: $120.0
  Artículo: $18.75
  Artículo: $89.9
  Artículo: $210.0
  ----------------------
  Total a pagar: $484.15
  ```

---

### 2. Registro de Invitados a un Evento (Llenado dinámico)
* **Escenario:** Un organizador de eventos necesita capturar en una lista los nombres de las 5 personas VIP que confirmaron asistencia.
* **Tarea:** Crea una lista vacía llamada `invitados = []`. Utiliza un ciclo `for` con `range(5)` para pedir el nombre de cada invitado por teclado y agregarlo a la lista usando `.append()`. Al finalizar, muestra la lista completa y el total de registrados.
* **Ejemplo de salida:**
  ```text
  Ingresa el nombre del invitado 1: Sofía
  Ingresa el nombre del invitado 2: Mateo
  ...
  Lista final de invitados VIP: ['Sofía', 'Mateo', 'Valeria', 'Diego', 'Camila']
  Total de asistentes confirmados: 5
  ```

---

### 3. Control de Calificaciones y Aprobados
* **Escenario:** Un profesor tiene las calificaciones finales de un grupo de 8 estudiantes y necesita saber cuántos aprobaron (calificación mayor o igual a 6.0) y cuál fue el promedio general del grupo.
* **Tarea:** Dada la lista `calificaciones = [8.5, 5.0, 9.2, 6.0, 4.5, 7.8, 10.0, 5.9]`, recórrela con un ciclo `for` para contar cuántos alumnos aprobaron y acumular la suma de todas las notas para calcular el promedio.
* **Ejemplo de salida:**
  ```text
  Cantidad de alumnos aprobados: 5
  Promedio general del grupo: 7.11
  ```

---

### 4. Aplicador de Descuentos en Tienda de Ropa
* **Escenario:** Por cambio de temporada, una tienda aplicará un **20% de descuento** a todos sus productos.
* **Tarea:** Crea una lista `precios_originales = [250, 400, 850, 120, 600]` y una lista vacía `precios_rebajados = []`. Usa un ciclo `for` para calcular el nuevo precio de cada prenda (multiplicando por `0.80`) y guárdalo en la nueva lista. Imprime ambas listas al final para comparar.
* **Ejemplo de salida:**
  ```text
  Precios anteriores: [250, 400, 850, 120, 600]
  Precios con 20% de descuento: [200.0, 320.0, 680.0, 96.0, 480.0]
  ```

---

### 5. Monitoreo de Temperaturas Semanales (Filtrado de datos)
* **Escenario:** Una estación meteorológica registró las temperaturas máximas de los 7 días de la semana en grados Celsius y desea detectar los días considerados como "ola de calor" (más de 30 °C).
* **Tarea:** Dada la lista `temperaturas = [28, 31, 33, 29, 27, 34, 30]`, recórrela con un `for` y guarda en una nueva lista llamada `dias_calurosos` únicamente aquellas temperaturas que superen los 30 °C. Muestra cuántos días hubo con calor extremo y cuáles fueron esas temperaturas.
* **Ejemplo de salida:**
  ```text
  Se detectaron 3 días con temperatura mayor a 30°C.
  Temperaturas registradas esos días: [31, 33, 34]
  ```

---

### 6. Buscador de Productos en Inventario
* **Escenario:** Un empleado de una ferretería necesita verificar rápidamente si un artículo solicitado por un cliente se encuentra disponible en el catálogo de la tienda.
* **Tarea:** Crea una lista `inventario = ["martillo", "taladro", "desarmador", "pinzas", "cinta", "llave"]`. Pide al usuario el nombre de un producto. Usa un ciclo `for` para buscarlo en la lista (sin usar el operador `in` directamente, para practicar la búsqueda manual con bandera booleana). Indica si está disponible o agotado.
* **Ejemplo de salida:**
  ```text
  ¿Qué herramienta buscas?: taladro
  Producto disponible en inventario.
  ```

---

### 7. Reporte de Ventas Mensuales (Máximo y Mínimo manual)
* **Escenario:** El gerente de una cafetería quiere analizar las ventas diarias de una semana para identificar cuál fue el monto de venta más alto y cuál el más bajo.
* **Tarea:** Dada la lista `ventas = [1450, 980, 2100, 1750, 890, 2450, 1900]`, utiliza un ciclo `for` para encontrar el valor máximo y el valor mínimo **sin usar las funciones `max()` ni `min()`**.
* **Ejemplo de salida:**
  ```text
  La venta más alta de la semana fue: $2450
  La venta más baja de la semana fue: $890
  ```

---

### 8. Limpieza de Lista de Correos Electrónicos (Validación)
* **Escenario:** El departamento de marketing exportó una base de datos de correos de clientes, pero algunos registros están mal escritos porque no contienen el símbolo `@`.
* **Tarea:** Dada la lista `correos = ["ana@gmail.com", "carlos.hotmail.com", "luis@empresa.mx", "maria_correo.com", "sofia@yahoo.com"]`, recórrela con un ciclo `for` y clasifica los correos en dos listas nuevas: `correos_validos` (si contienen `"@"`) y `correos_invalidos`. Imprime ambas listas.
* **Ejemplo de salida:**
  ```text
  Correos válidos: ['ana@gmail.com', 'luis@empresa.mx', 'sofia@yahoo.com']
  Correos con error para corregir: ['carlos.hotmail.com', 'maria_correo.com']
  ```

---

### 9. Control de Gastos Hormiga
* **Escenario:** Una persona quiere llevar el control de sus gastos diarios. No sabe exactamente cuántos gastos hará, pero primero indicará cuántos movimientos desea registrar.
* **Tarea:** Pregunta al usuario: *"¿Cuántos gastos realizaste hoy?"*. Usa ese número en un `for` con `range()` para pedir cada monto y guardarlo en una lista `gastos`. Al final, muestra el desglose de todos los gastos, el gasto promedio y cuántos gastos superaron los $100.
* **Ejemplo de salida:**
  ```text
  ¿Cuántos gastos realizaste hoy?: 4
  Monto del gasto 1: 45
  Monto del gasto 2: 150
  Monto del gasto 3: 30
  Monto del gasto 4: 220
  Gastos registrados: [45.0, 150.0, 30.0, 220.0]
  Total gastado: $445.0 | Gastos mayores a $100: 2
  ```

---

### 10. Sincronización de Nombres y Teléfonos (Dos listas paralelas)
* **Escenario:** Una agenda digital almacena los nombres de los contactos en una lista y sus números telefónicos en otra lista distinta, respetando exactamente el mismo orden de posición (índice).
* **Tarea:** Dadas las listas:
  ```python
  contactos = ["Mamá", "Dr. Pérez", "Soporte Técnico", "Juan Trabajo"]
  telefonos = ["555-1234", "555-9876", "800-4567", "555-3322"]
  ```
  Utiliza un ciclo `for` con `range(len(contactos))` para imprimir un directorio telefónico organizado mostrando cada nombre junto con su número correspondiente.
* **Ejemplo de salida:**
  ```text
  --- DIRECTORIO TELEFÓNICO ---
  1. Mamá -> Tel: 555-1234
  2. Dr. Pérez -> Tel: 555-9876
  3. Soporte Técnico -> Tel: 800-4567
  4. Juan Trabajo -> Tel: 555-3322
  ```
