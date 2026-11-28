
# Ejercicio 14: Ordenamiento de un Vector mediante el Método Burbuja

## Enunciado
Desarrollar un algoritmo que permita almacenar 8 números enteros en un vector (arreglo unidimensional), para posteriormente ordenarlos de menor a mayor utilizando el método de ordenamiento burbuja, mostrando finalmente el vector ordenado.

---

## Análisis
1. **Definición de variables y dimensiones:**
   * Se declaran variables de tipo `Entero` (`i`, `j` y `aux`) para controlar los ciclos y realizar el intercambio de valores.
   * Se declara un vector llamado `vec` de tipo entero y se dimensiona con un tamaño de 8 posiciones.

2. **Entrada de datos (`Para`):**
   * Se implementa un ciclo `Para` que recorre las 8 posiciones del vector.
   * En cada posición se solicita al usuario ingresar un número entero, el cual se almacena en el vector.

3. **Proceso de ordenamiento (`Para`):**
   * Se utiliza el método de ordenamiento burbuja, que consiste en comparar elementos consecutivos del vector.
   * Se implementan dos ciclos `Para`: el primero controla las pasadas del ordenamiento y el segundo realiza las comparaciones.
   * Si el elemento actual es mayor que el siguiente, se intercambian sus valores utilizando una variable auxiliar llamada `aux`.
   * Este proceso se repite hasta que todos los números quedan ordenados de menor a mayor.

4. **Intercambio de valores:**
   * Se almacena temporalmente el valor de `vec[j]` en la variable `aux`.
   * Se asigna el valor de `vec[j + 1]` a `vec[j]`.
   * Finalmente, se asigna el valor de `aux` a `vec[j + 1]`.

5. **Salida:**
   * Se realiza un último recorrido del vector para mostrar todos los números ordenados de menor a mayor.

---

## Pseudocódigo

```text
Algoritmo OrdenamientoBurbuja
    Definir vec Como Entero
    Dimension vec[8]
    Definir i, j, aux Como Entero

    // 1. Lectura de los 8 números
    Para i <- 1 Hasta 8 Con Paso 1 Hacer
        Escribir "Ingrese el numero ", i, ":"
        Leer vec[i]
    FinPara

    // 2. Ordenamiento mediante el metodo burbuja
    Para i <- 1 Hasta 7 Con Paso 1 Hacer
        Para j <- 1 Hasta 8 - i Con Paso 1 Hacer
            Si vec[j] > vec[j + 1] Entonces
                aux <- vec[j]
                vec[j] <- vec[j + 1]
                vec[j + 1] <- aux
            FinSi
        FinPara
    FinPara

    // 3. Mostrar el vector ordenado
    Escribir "Vector ordenado de menor a mayor:"

    Para i <- 1 Hasta 8 Con Paso 1 Hacer
        Escribir vec[i]
    FinPara

FinAlgoritmo
```

---

## Ejemplo de ejecución

```text
Ingrese el numero 1:
8
Ingrese el numero 2:
3
Ingrese el numero 3:
6
Ingrese el numero 4:
1
Ingrese el numero 5:
9
Ingrese el numero 6:
4
Ingrese el numero 7:
2
Ingrese el numero 8:
5

Vector ordenado de menor a mayor:
1
2
3
4
5
6
8
9
```
