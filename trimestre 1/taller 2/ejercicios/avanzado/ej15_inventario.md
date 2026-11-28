
# Ejercicio 15: Sistema de Inventario de Productos

## Enunciado
Desarrollar un algoritmo que permita administrar un inventario de hasta 10 productos mediante un menú interactivo. El sistema deberá permitir agregar productos, listar los productos registrados, buscar un producto por su nombre y salir del programa. Para la búsqueda, se deberá comparar el nombre del producto sin distinguir entre letras mayúsculas y minúsculas.

---

## Análisis
1. **Definición de variables y dimensiones:**
   * Se declara un vector llamado `inventario` de tipo `Caracter`, con una capacidad de 10 productos.
   * Se declaran variables de tipo `Entero` (`opcion`, `totalProd` e `i`) para controlar el menú, contar los productos registrados y recorrer el inventario.
   * Se declara `productoBuscado` de tipo `Caracter` para almacenar el nombre del producto que se desea buscar.
   * Se declara `encontrado` de tipo `Logico` para indicar si el producto fue localizado.

2. **Inicialización:**
   * Se inicializa `totalProd` en 0, indicando que inicialmente no hay productos registrados.
   * Se inicializa `opcion` en 0 para permitir el ingreso al menú.

3. **Menú principal (`Mientras`):**
   * Se utiliza un ciclo `Mientras` que mantiene el sistema funcionando hasta que el usuario seleccione la opción 4.
   * Se muestran las opciones para agregar, listar, buscar productos o salir del sistema.

4. **Agregar producto (`Segun`):**
   * Si el usuario selecciona la opción 1, se verifica que el inventario tenga espacio disponible.
   * Si hay espacio, se incrementa `totalProd` y se solicita el nombre del producto para almacenarlo en el vector.
   * Si el inventario está lleno, se muestra un mensaje indicando que no se pueden agregar más productos.

5. **Listar productos:**
   * Si el usuario selecciona la opción 2, se verifica si existen productos registrados.
   * Si hay productos, se utiliza un ciclo `Para` para recorrer el inventario y mostrar cada producto con su posición.

6. **Buscar producto:**
   * Si el usuario selecciona la opción 3, se solicita el nombre del producto que desea buscar.
   * Se inicializa `encontrado` en `Falso`.
   * Se recorre el inventario comparando los nombres mediante la función `Minusculas`, para evitar diferencias entre mayúsculas y minúsculas.
   * Si el producto coincide, se muestra su posición y se cambia `encontrado` a `Verdadero`.
   * Si no se encuentra, se muestra un mensaje indicando que el producto no está registrado.

7. **Salida:**
   * Si el usuario selecciona la opción 4, se muestra un mensaje de despedida y el ciclo termina.
   * Si ingresa una opción diferente a las disponibles, se muestra un mensaje de opción inválida.

---

## Pseudocódigo

```text
Algoritmo SistemaInventario
    Definir inventario Como Caracter
    Dimension inventario[10]

    Definir opcion, totalProd, i Como Entero
    Definir productoBuscado Como Caracter
    Definir encontrado Como Logico

    totalProd <- 0
    opcion <- 0

    Mientras opcion <> 4 Hacer
        Escribir "--- MENU INVENTARIO ---"
        Escribir "1. Agregar producto"
        Escribir "2. Listar productos"
        Escribir "3. Buscar producto"
        Escribir "4. Salir"
        Escribir "Seleccione una opcion:"
        Leer opcion

        Segun opcion Hacer
            1:
                Si totalProd < 10 Entonces
                    totalProd <- totalProd + 1

                    Escribir "Ingrese el nombre del producto:"
                    Leer inventario[totalProd]

                    Escribir "Producto agregado."
                Sino
                    Escribir "Inventario lleno (maximo 10 productos)."
                FinSi

            2:
                Si totalProd = 0 Entonces
                    Escribir "No hay productos registrados."
                Sino
                    Para i <- 1 Hasta totalProd Con Paso 1 Hacer
                        Escribir i, ". ", inventario[i]
                    FinPara
                FinSi

            3:
                Si totalProd = 0 Entonces
                    Escribir "No hay productos para buscar."
                Sino
                    Escribir "Ingrese el nombre del producto a buscar:"
                    Leer productoBuscado

                    encontrado <- Falso

                    Para i <- 1 Hasta totalProd Con Paso 1 Hacer
                        Si Minusculas(inventario[i]) = Minusculas(productoBuscado) Entonces
                            Escribir "Encontrado en la posicion ", i, ": ", inventario[i]
                            encontrado <- Verdadero
                        FinSi
                    FinPara

                    Si NO encontrado Entonces
                        Escribir "Producto no encontrado."
                    FinSi
                FinSi

            4:
                Escribir "Saliendo del sistema..."

            De Otro Modo:
                Escribir "Opcion invalida."
        FinSegun
    FinMientras
FinAlgoritmo
```
