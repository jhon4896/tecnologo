
# Taller 3 – Arreglos

## Portada

**Nombre:** Jhon [Completa tus apellidos]  
**Fecha:** 27 de noviembre de 2026  
**Título:** Taller 3 – Arreglos  
**Asignatura:** [Nombre de la asignatura]  
**Docente:** [Nombre del docente]

---

## Parte 1. ¿Qué es un arreglo?

Un arreglo es una estructura de datos que permite almacenar varios valores relacionados bajo un mismo nombre de variable. Cada elemento ocupa una posición dentro del arreglo y se identifica mediante un índice. En muchos lenguajes, los índices comienzan en cero, aunque en PSeInt se suelen utilizar posiciones desde 1 cuando así se dimensiona y se recorre el arreglo. Los elementos normalmente son del mismo tipo de dato, como números enteros, reales o caracteres.

Entre sus características principales están que agrupa muchos datos, permite acceder a cada elemento mediante su índice y facilita el procesamiento de información usando ciclos. Los arreglos ayudan a organizar los datos y evitan declarar una variable distinta para cada valor. Por ejemplo, para guardar las notas de varios estudiantes se puede utilizar un arreglo llamado `notas` y recorrerlo para calcular un promedio.

Un **vector** es un arreglo unidimensional, es decir, sus elementos se organizan en una sola secuencia y se accede a ellos con un índice. Una **matriz** es un arreglo bidimensional, organizado en filas y columnas; para ubicar un elemento se necesitan dos índices: uno para la fila y otro para la columna. Por ejemplo, un vector puede guardar las notas de un grupo, mientras que una matriz puede guardar las notas de varios estudiantes en distintas materias. Ambos permiten almacenar y procesar datos de forma ordenada y eficiente.

---

## Parte 2. Los 15 ejercicios resueltos

### Ejercicio 1. Llenar y mostrar un vector

**Enunciado:** Leer 8 números enteros, almacenarlos en un vector y mostrarlos.

**Pseudocódigo:**

```text
Algoritmo Ejercicio1_LlenarMostrarVector
    Definir numeros, ubicacion Como Entero
    Dimension numeros[8]

    Para ubicacion <- 1 Hasta 8 Hacer
        Escribir "Ingrese el numero entero para la posicion ", ubicacion, ":"
        Leer numeros[ubicacion]
    FinPara

    Escribir "Los numeros ingresados son:"
    Para ubicacion <- 1 Hasta 8 Hacer
        Escribir numeros[ubicacion]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 3, 8, 1, 5, 9, 2, 6, 4.  
Salida: 3, 8, 1, 5, 9, 2, 6, 4.

---

### Ejercicio 2. Suma de un vector

**Enunciado:** Leer 6 números reales y calcular su suma.

**Pseudocódigo:**

```text
Algoritmo Ejercicio2_SumaVector
    Definir suma Como Real
    Definir num Como Real
    Definir indice Como Entero
    Dimension num[6]

    suma <- 0
    Para indice <- 1 Hasta 6 Hacer
        Escribir "Ingrese un numero:"
        Leer num[indice]
        suma <- suma + num[indice]
    FinPara

    Escribir "La suma de los elementos es: ", suma
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 2, 4, 1, 3, 5, 5.  
Cálculo: 2 + 4 + 1 + 3 + 5 + 5 = 20.  
Salida: 20.

---

### Ejercicio 3. Contar números pares e impares

**Enunciado:** Leer 10 números enteros y contar cuántos son pares y cuántos son impares.

**Pseudocódigo:**

```text
Algoritmo Ejercicio3_ContarParesImpares
    Definir numero, indice, numpares, numimpares Como Entero
    Dimension numero[10]

    numpares <- 0
    numimpares <- 0

    Para indice <- 1 Hasta 10 Hacer
        Escribir "Ingrese el numero ", indice, ":"
        Leer numero[indice]
    FinPara

    Para indice <- 1 Hasta 10 Hacer
        Si numero[indice] MOD 2 = 0 Entonces
            numpares <- numpares + 1
        SiNo
            numimpares <- numimpares + 1
        FinSi
    FinPara

    Escribir "Cantidad de pares: ", numpares
    Escribir "Cantidad de impares: ", numimpares
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 2, 7, 4, 9, 6, 3, 8, 1, 10, 5.  
Salida: 5 pares y 5 impares.

---

### Ejercicio 4. Promedio de un vector

**Enunciado:** Leer 5 notas y calcular su promedio.

**Pseudocódigo:**

```text
Algoritmo Ejercicio4_PromedioVector
    Definir notas, suma, promedio Como Real
    Definir i Como Entero
    Dimension notas[5]

    suma <- 0
    Para i <- 1 Hasta 5 Hacer
        Escribir "Ingrese la nota ", i, ":"
        Leer notas[i]
        suma <- suma + notas[i]
    FinPara

    promedio <- suma / 5
    Escribir "El promedio de las notas es: ", promedio
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 4.0, 3.5, 5.0, 4.5, 3.0.  
Suma: 20.  
Promedio: 20 / 5 = 4.0.

---

### Ejercicio 5. Mostrar en orden inverso

**Enunciado:** Leer 7 números y mostrarlos desde el último hasta el primero.

**Pseudocódigo:**

```text
Algoritmo Ejercicio5_OrdenInverso
    Definir datos, i Como Entero
    Dimension datos[7]

    Para i <- 1 Hasta 7 Hacer
        Escribir "Ingrese el numero entero ", i, ":"
        Leer datos[i]
    FinPara

    Escribir "Elementos en orden inverso:"
    Para i <- 7 Hasta 1 Con Paso -1 Hacer
        Escribir datos[i]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 1, 2, 3, 4, 5, 6, 7.  
Salida: 7, 6, 5, 4, 3, 2, 1.

---

### Ejercicio 6. Buscar el menor

**Enunciado:** Leer 8 números enteros y encontrar el menor y su posición.

**Pseudocódigo:**

```text
Algoritmo Ejercicio6_BuscarMenor
    Definir nums, i, menor, posMenor Como Entero
    Dimension nums[8]

    Para i <- 1 Hasta 8 Hacer
        Escribir "Ingrese el numero entero ", i, ":"
        Leer nums[i]
    FinPara

    menor <- nums[1]
    posMenor <- 1

    Para i <- 2 Hasta 8 Hacer
        Si nums[i] < menor Entonces
            menor <- nums[i]
            posMenor <- i
        FinSi
    FinPara

    Escribir "El numero menor es ", menor, " y esta en la posicion ", posMenor
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 12, 5, 9, -2, 7, 3, 8, 4.  
Salida: menor = -2, posición = 4.

---

### Ejercicio 7. Contar un valor específico

**Enunciado:** Leer 10 números, luego un valor a buscar y contar cuántas veces aparece.

**Pseudocódigo:**

```text
Algoritmo Ejercicio7_ContarValor
    Definir nums, i, buscado, contador Como Entero
    Dimension nums[10]

    Para i <- 1 Hasta 10 Hacer
        Escribir "Ingrese el numero entero ", i, ":"
        Leer nums[i]
    FinPara

    Escribir "Ingrese el numero a contar:"
    Leer buscado

    contador <- 0
    Para i <- 1 Hasta 10 Hacer
        Si nums[i] = buscado Entonces
            contador <- contador + 1
        FinSi
    FinPara

    Escribir "El numero ", buscado, " aparece ", contador, " veces."
FinAlgoritmo
```

**Prueba de escritorio:**  
Vector: 4, 2, 4, 7, 4, 1, 9, 4, 3, 4.  
Número buscado: 4.  
Salida: aparece 5 veces.

---

### Ejercicio 8. Vector de factoriales

**Enunciado:** Leer 5 números enteros no negativos y guardar en otro vector el factorial de cada número.

**Pseudocódigo:**

```text
Algoritmo Ejercicio8_VectorFactoriales
    Definir numeros, factoriales, i, j, factorial Como Entero
    Dimension numeros[5]
    Dimension factoriales[5]

    Para i <- 1 Hasta 5 Hacer
        Escribir "Ingrese un numero entero no negativo:"
        Leer numeros[i]
    FinPara

    Para i <- 1 Hasta 5 Hacer
        factorial <- 1

        Para j <- 1 Hasta numeros[i] Hacer
            factorial <- factorial * j
        FinPara

        factoriales[i] <- factorial
    FinPara

    Escribir "Vector de factoriales:"
    Para i <- 1 Hasta 5 Hacer
        Escribir factoriales[i]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada: 0, 1, 3, 4, 5.  
Factoriales: 1, 1, 6, 24, 120.

---

### Ejercicio 9. Invertir un vector

**Enunciado:** Leer 6 elementos, copiarlos en otro vector en orden inverso y mostrar ambos.

**Pseudocódigo:**

```text
Algoritmo Ejercicio9_InvertirVector
    Definir original, invertido, i Como Entero
    Dimension original[6]
    Dimension invertido[6]

    Para i <- 1 Hasta 6 Hacer
        Escribir "Ingrese el elemento ", i, ":"
        Leer original[i]
    FinPara

    Para i <- 1 Hasta 6 Hacer
        invertido[i] <- original[7 - i]
    FinPara

    Escribir "Vector original:"
    Para i <- 1 Hasta 6 Hacer
        Escribir original[i]
    FinPara

    Escribir "Vector invertido:"
    Para i <- 1 Hasta 6 Hacer
        Escribir invertido[i]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Original: 10, 20, 30, 40, 50, 60.  
Invertido: 60, 50, 40, 30, 20, 10.

---

### Ejercicio 10. Suma de vectores

**Enunciado:** Leer dos vectores de 5 elementos y sumar sus elementos posición por posición.

**Pseudocódigo:**

```text
Algoritmo Ejercicio10_SumaVectores
    Definir vecA, vecB, vecSuma, i Como Entero
    Dimension vecA[5]
    Dimension vecB[5]
    Dimension vecSuma[5]

    Para i <- 1 Hasta 5 Hacer
        Escribir "Ingrese vecA[", i, "]:"
        Leer vecA[i]
    FinPara

    Para i <- 1 Hasta 5 Hacer
        Escribir "Ingrese vecB[", i, "]:"
        Leer vecB[i]
    FinPara

    Para i <- 1 Hasta 5 Hacer
        vecSuma[i] <- vecA[i] + vecB[i]
    FinPara

    Escribir "Vector suma:"
    Para i <- 1 Hasta 5 Hacer
        Escribir vecSuma[i]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
vecA: 1, 2, 3, 4, 5.  
vecB: 5, 4, 3, 2, 1.  
Resultado: 6, 6, 6, 6, 6.

---

### Ejercicio 11. Llenar y mostrar una matriz

**Enunciado:** Leer y mostrar los elementos de una matriz de 3 filas por 3 columnas.

**Pseudocódigo:**

```text
Algoritmo Ejercicio11_Matriz3x3
    Definir mat, i, j Como Entero
    Dimension mat[3,3]

    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese elemento [", i, ",", j, "]:"
            Leer mat[i,j]
        FinPara
    FinPara

    Escribir "Matriz 3x3:"
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir Sin Saltar mat[i,j], " "
        FinPara
        Escribir ""
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Entrada por filas: 1, 2, 3 / 4, 5, 6 / 7, 8, 9.  
Salida: muestra las tres filas de la matriz.

---

### Ejercicio 12. Suma de filas y columnas

**Enunciado:** Leer una matriz 4x4 y calcular la suma de cada fila y cada columna.

**Pseudocódigo:**

```text
Algoritmo Ejercicio12_SumaFilasColumnas
    Definir mat, sumaFila, sumaCol, i, j Como Entero
    Dimension mat[4,4]
    Dimension sumaFila[4]
    Dimension sumaCol[4]

    Para i <- 1 Hasta 4 Hacer
        sumaFila[i] <- 0
        sumaCol[i] <- 0
    FinPara

    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Escribir "Ingrese mat[", i, ",", j, "]:"
            Leer mat[i,j]
            sumaFila[i] <- sumaFila[i] + mat[i,j]
            sumaCol[j] <- sumaCol[j] + mat[i,j]
        FinPara
    FinPara

    Para i <- 1 Hasta 4 Hacer
        Escribir "Suma de la fila ", i, ": ", sumaFila[i]
    FinPara

    Para j <- 1 Hasta 4 Hacer
        Escribir "Suma de la columna ", j, ": ", sumaCol[j]
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Matriz:

1, 2, 3, 4  
5, 6, 7, 8  
9, 10, 11, 12  
13, 14, 15, 16  

Sumas de filas: 10, 26, 42, 58.  
Sumas de columnas: 28, 32, 36, 40.

---

### Ejercicio 13. Buscar un valor en una matriz

**Enunciado:** Leer una matriz 3x3 y buscar un número, mostrando todas sus posiciones si aparece.

**Pseudocódigo:**

```text
Algoritmo Ejercicio13_BuscarMatriz
    Definir mat, i, j, buscado Como Entero
    Definir encontrado Como Logico
    Dimension mat[3,3]

    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese mat[", i, ",", j, "]:"
            Leer mat[i,j]
        FinPara
    FinPara

    Escribir "Ingrese el numero a buscar:"
    Leer buscado

    encontrado <- Falso
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Si mat[i,j] = buscado Entonces
                Escribir "Encontrado en fila ", i, ", columna ", j
                encontrado <- Verdadero
            FinSi
        FinPara
    FinPara

    Si NO encontrado Entonces
        Escribir "El numero ", buscado, " no se encuentra en la matriz."
    FinSi
FinAlgoritmo
```

**Prueba de escritorio:**  
Matriz: 1, 2, 3 / 4, 5, 6 / 7, 5, 9.  
Número buscado: 5.  
Salida: encontrado en fila 2, columna 2 y fila 3, columna 2.

---

### Ejercicio 14. Transponer una matriz

**Enunciado:** Leer una matriz 3x3 y obtener su transpuesta intercambiando filas por columnas.

**Pseudocódigo:**

```text
Algoritmo Ejercicio14_TransponerMatriz
    Definir mat, transpuesta, i, j Como Entero
    Dimension mat[3,3]
    Dimension transpuesta[3,3]

    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese mat[", i, ",", j, "]:"
            Leer mat[i,j]
            transpuesta[j,i] <- mat[i,j]
        FinPara
    FinPara

    Escribir "Matriz transpuesta:"
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir Sin Saltar transpuesta[i,j], " "
        FinPara
        Escribir ""
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:**  
Matriz original:

1, 2, 3  
4, 5, 6  
7, 8, 9  

Matriz transpuesta:

1, 4, 7  
2, 5, 8  
3, 6, 9

---

### Ejercicio 15. Contar números primos en una matriz

**Enunciado:** Leer una matriz 4x4 y contar cuántos elementos son números primos.

**Pseudocódigo:**

```text
Algoritmo Ejercicio15_ContarPrimosMatriz
    Definir mat, i, j, d, cantPrimos, divisores Como Entero
    Dimension mat[4,4]

    cantPrimos <- 0
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Escribir "Ingrese mat[", i, ",", j, "]:"
            Leer mat[i,j]

            Si mat[i,j] >= 2 Entonces
                divisores <- 0
                Para d <- 1 Hasta mat[i,j] Hacer
                    Si mat[i,j] MOD d = 0 Entonces
                        divisores <- divisores + 1
                    FinSi
                FinPara

                Si divisores = 2 Entonces
                    cantPrimos <- cantPrimos + 1
                FinSi
            FinSi
        FinPara
    FinPara

    Escribir "Cantidad de numeros primos en la matriz: ", cantPrimos
FinAlgoritmo
```

**Prueba de escritorio:**  
Matriz:

2, 4, 5, 6  
7, 8, 9, 10  
11, 12, 13, 14  
15, 16, 17, 18  

Números primos: 2, 5, 7, 11, 13, 17.  
Salida: 6 números primos.

---

## Reflexión final

Al realizar este taller aprendí que los arreglos permiten almacenar y organizar varios datos de manera ordenada usando una sola estructura. También comprendí la diferencia entre un vector, que tiene una sola dimensión, y una matriz, que organiza la información en filas y columnas. Practiqué cómo llenar, recorrer, buscar, sumar e invertir elementos, además de realizar operaciones con matrices. Considero que los arreglos son importantes en programación porque facilitan el procesamiento de grandes cantidades de datos, ayudan a escribir programas más claros y permiten resolver problemas de manera eficiente.

---


