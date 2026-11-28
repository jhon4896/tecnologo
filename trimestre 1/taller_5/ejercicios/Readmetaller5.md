# Taller 5: Pruebas de Escritorio en Lógica de Programación

## Portada

**Nombre del estudiante:** Jhon Fernando Castañeda mesa 
**Fecha:** 28 de noviembre de 2026  
  
  

---

## Parte 1. Resumen: ¿Qué es una prueba de escritorio y por qué es importante?

Una prueba de escritorio es una técnica utilizada para comprobar el funcionamiento de un algoritmo mediante la ejecución manual de sus instrucciones. Consiste en seguir paso a paso el pseudocódigo, asignando valores a las variables y observando cómo cambian durante el proceso. Para realizarla, se utilizan datos de prueba y se registra el contenido de las variables en una tabla de memoria, junto con los mensajes que aparecen en pantalla.

Esta técnica es importante porque permite identificar errores antes de ejecutar el algoritmo en un computador. También ayuda a comprender el orden en que se ejecutan las instrucciones, el funcionamiento de las estructuras condicionales y repetitivas, y la forma en que se procesan los datos.

La prueba de escritorio permite verificar si los resultados obtenidos corresponden al objetivo planteado. Si se encuentra un error, es posible corregirlo antes de implementar el programa. De esta manera, se mejora la calidad del algoritmo y se fortalece el razonamiento lógico y la capacidad de resolver problemas mediante la programación.

---

# Parte 2. Ejercicios resueltos

## Ejercicio 1. Calcular el área de un círculo

### Objetivo

Calcular el área de un círculo utilizando el radio ingresado por el usuario y la fórmula:

Área = π × radio × radio

### Datos de prueba

- Radio: 3
- Pi: 3.1416

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej01_area_circulo
    Definir radio, area, pi Como Real
    pi <- 3.1416
    Escribir "Digite el radio del circulo:"
    Leer radio
    area <- pi * radio * radio
    Escribir "El area es: ", area
FinAlgoritmo
```

### Prueba de escritorio – Tabla de memoria

| Paso | Instrucción | radio | area | pi |
|---|---|---:|---:|---:|
| 1 | Definir variables | Sin valor | Sin valor | Sin valor |
| 2 | pi <- 3.1416 | Sin valor | Sin valor | 3.1416 |
| 3 | Leer radio | 3 | Sin valor | 3.1416 |
| 4 | area <- pi * radio * radio | 3 | 28.2744 | 3.1416 |

### Prueba de escritorio – Pantalla

| Paso | Mensaje o dato |
|---|---|
| 1 | Digite el radio del circulo: |
| 2 | 3 |
| 3 | El area es: 28.2744 |

### Resultado

El área del círculo es **28.2744**.

### Conclusión

Sí, el algoritmo cumple su objetivo porque recibe el radio, aplica correctamente la fórmula del área del círculo y muestra el resultado calculado.

---

## Ejercicio 2. Encontrar el mayor de dos números

### Objetivo

Comparar dos números enteros y mostrar cuál es el mayor.

### Datos de prueba

- Primer número: 12
- Segundo número: 7

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej02_mayor_dos_numeros
    Definir a, b Como Entero
    Escribir "Digite el primer numero:"
    Leer a
    Escribir "Digite el segundo numero:"
    Leer b
    Si a > b Entonces
        Escribir "El mayor es: ", a
    Sino
        Escribir "El mayor es: ", b
    FinSi
FinAlgoritmo
```

### Prueba de escritorio – Tabla de memoria

| Paso | Instrucción | a | b |
|---|---|---:|---:|
| 1 | Definir variables | Sin valor | Sin valor |
| 2 | Leer a | 12 | Sin valor |
| 3 | Leer b | 12 | 7 |
| 4 | Evaluar a > b | 12 | 7 |
| 5 | La condición es verdadera | 12 | 7 |

### Prueba de escritorio – Pantalla

| Paso | Mensaje o dato |
|---|---|
| 1 | Digite el primer numero: |
| 2 | 12 |
| 3 | Digite el segundo numero: |
| 4 | 7 |
| 5 | El mayor es: 12 |

### Resultado

El número mayor es **12**.

### Conclusión

Sí, el algoritmo cumple su objetivo cuando los números son diferentes, porque los compara y muestra el mayor. Sin embargo, si los dos números son iguales, el algoritmo muestra el segundo como si fuera el mayor. Se podría mejorar agregando una condición para indicar que ambos números son iguales.

---

## Ejercicio 3. Sumar los números desde 1 hasta N

### Objetivo

Calcular la suma de todos los números enteros desde 1 hasta el número positivo ingresado por el usuario.

### Datos de prueba

- n: 5

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej03_suma_n_numeros
    Definir n, i, suma Como Entero
    Escribir "Digite un numero entero positivo:"
    Leer n
    suma <- 0
    Para i <- 1 Hasta n Con Paso 1 Hacer
        suma <- suma + i
    FinPara
    Escribir "La suma de 1 a ", n, " es: ", suma
FinAlgoritmo
```

### Prueba de escritorio – Tabla de memoria

| Paso | i | suma | Operación |
|---|---:|---:|---|
| 1 | Sin valor | Sin valor | Definir variables |
| 2 | Sin valor | Sin valor | Leer n = 5 |
| 3 | Sin valor | 0 | Inicializar suma |
| 4 | 1 | 1 | 0 + 1 |
| 5 | 2 | 3 | 1 + 2 |
| 6 | 3 | 6 | 3 + 3 |
| 7 | 4 | 10 | 6 + 4 |
| 8 | 5 | 15 | 10 + 5 |

### Prueba de escritorio – Pantalla

| Paso | Mensaje o dato |
|---|---|
| 1 | Digite un numero entero positivo: |
| 2 | 5 |
| 3 | La suma de 1 a 5 es: 15 |

### Resultado

La suma de los números desde 1 hasta 5 es **15**.

### Conclusión

Sí, el algoritmo cumple su objetivo porque utiliza un ciclo para sumar consecutivamente los números desde 1 hasta N. Para mejorar el programa, se podría validar que el usuario ingrese un número positivo.

---

## Ejercicio 4. Contar números pares e impares

### Objetivo

Leer cinco números enteros, almacenarlos en un vector y contar cuántos son pares y cuántos son impares.

### Datos de prueba

| Posición | Número |
|---|---:|
| v[1] | 2 |
| v[2] | 7 |
| v[3] | 4 |
| v[4] | 9 |
| v[5] | 6 |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej04_contar_pares_impares
    Definir v, i, pares, impares Como Entero
    Dimension v[5]

    Para i <- 1 Hasta 5 Con Paso 1 Hacer
        Escribir "Digite el numero ", i, ":"
        Leer v[i]
    FinPara

    pares <- 0
    impares <- 0

    Para i <- 1 Hasta 5 Con Paso 1 Hacer
        Si v[i] MOD 2 = 0 Entonces
            pares <- pares + 1
        Sino
            impares <- impares + 1
        FinSi
    FinPara

    Escribir "Cantidad de pares: ", pares
    Escribir "Cantidad de impares: ", impares
FinAlgoritmo
```

### Prueba de escritorio – Tabla de memoria

#### Primera parte: llenar el vector

| Paso | i | v[1] | v[2] | v[3] | v[4] | v[5] |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 2 | - | - | - | - |
| 2 | 2 | 2 | 7 | - | - | - |
| 3 | 3 | 2 | 7 | 4 | - | - |
| 4 | 4 | 2 | 7 | 4 | 9 | - |
| 5 | 5 | 2 | 7 | 4 | 9 | 6 |

#### Segunda parte: contar pares e impares

| Paso | i | v[i] | ¿Es par? | pares | impares |
|---|---:|---:|---|---:|---:|
| 1 | 1 | 2 | Sí | 1 | 0 |
| 2 | 2 | 7 | No | 1 | 1 |
| 3 | 3 | 4 | Sí | 2 | 1 |
| 4 | 4 | 9 | No | 2 | 2 |
| 5 | 5 | 6 | Sí | 3 | 2 |

### Prueba de escritorio – Pantalla

| Paso | Mensaje o dato |
|---|---|
| 1 | Digite el numero 1: |
| 2 | 2 |
| 3 | Digite el numero 2: |
| 4 | 7 |
| 5 | Digite el numero 3: |
| 6 | 4 |
| 7 | Digite el numero 4: |
| 8 | 9 |
| 9 | Digite el numero 5: |
| 10 | 6 |
| 11 | Cantidad de pares: 3 |
| 12 | Cantidad de impares: 2 |

### Resultado

- Cantidad de números pares: **3**
- Cantidad de números impares: **2**

### Conclusión

Sí, el algoritmo cumple su objetivo porque almacena los cinco números en un vector, los analiza mediante un ciclo y utiliza el operador MOD para determinar si cada número es par o impar.

---

## Ejercicio 5. Validar una contraseña

### Objetivo

Solicitar una contraseña al usuario y permitir hasta tres intentos incorrectos. Si la contraseña es correcta, mostrar un mensaje de bienvenida. Si se equivoca tres veces, mostrar que la cuenta está bloqueada.

### Datos de prueba

- Contraseña correcta: 12345
- Primer intento: 11111
- Segundo intento: 22222
- Tercer intento: 33333

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej05_validar_contrasena
    Definir password Como Cadena
    Definir intentos Como Entero
    Definir acceso Como Logico

    intentos <- 0
    acceso <- Falso

    Mientras intentos < 3 Y NO acceso Hacer
        Escribir "Digite la contrasena:"
        Leer password

        Si password = "12345" Entonces
            acceso <- Verdadero
        Sino
            intentos <- intentos + 1
            Escribir "Contrasena incorrecta. Intento ", intentos, " de 3"
        FinSi
    FinMientras

    Si acceso Entonces
        Escribir "Bienvenido"
    Sino
        Escribir "Cuenta bloqueada"
    FinSi
FinAlgoritmo
```

### Prueba de escritorio – Tabla de memoria

| Paso | password | intentos | acceso | Resultado |
|---|---|---:|---|---|
| 1 | Sin valor | Sin valor | Sin valor | Definir variables |
| 2 | Sin valor | 0 | Falso | Inicializar variables |
| 3 | 11111 | 0 | Falso | Contraseña incorrecta |
| 4 | 11111 | 1 | Falso | Aumenta el contador |
| 5 | 22222 | 1 | Falso | Contraseña incorrecta |
| 6 | 22222 | 2 | Falso | Aumenta el contador |
| 7 | 33333 | 2 | Falso | Contraseña incorrecta |
| 8 | 33333 | 3 | Falso | Aumenta el contador |
| 9 | 33333 | 3 | Falso | El ciclo termina |

### Prueba de escritorio – Pantalla

| Paso | Mensaje o dato |
|---|---|
| 1 | Digite la contrasena: |
| 2 | 11111 |
| 3 | Contrasena incorrecta. Intento 1 de 3 |
| 4 | Digite la contrasena: |
| 5 | 22222 |
| 6 | Contrasena incorrecta. Intento 2 de 3 |
| 7 | Digite la contrasena: |
| 8 | 33333 |
| 9 | Contrasena incorrecta. Intento 3 de 3 |
| 10 | Cuenta bloqueada |

### Resultado

Después de tres intentos incorrectos, el sistema muestra **Cuenta bloqueada**.

### Conclusión

Sí, el algoritmo cumple su objetivo porque permite validar una contraseña, controla la cantidad de intentos y bloquea el acceso después de tres respuestas incorrectas. Además, si el usuario escribe la contraseña correcta antes de alcanzar los tres errores, el programa muestra el mensaje de bienvenida.

---

# Reflexión final

La realización de este taller permitió comprender la importancia de las pruebas de escritorio para verificar el funcionamiento de los algoritmos antes de ejecutarlos en un computador. Mediante las tablas de memoria fue posible observar cómo cambian las variables y cómo se procesan los datos en cada instrucción.

También se reforzó el uso de variables, operaciones matemáticas, estructuras condicionales, ciclos y vectores. Cada ejercicio permitió aplicar diferentes conceptos de programación y comprobar si el algoritmo alcanzaba el objetivo propuesto.

Las pruebas de escritorio ayudan a encontrar errores, mejorar la lógica y desarrollar una forma más organizada de resolver problemas. Por eso, son una herramienta fundamental en el aprendizaje de la programación.

---

## Bibliografía

Trejos Buriticá, Omar Iván. *Lógica de programación*. Material de consulta indicado para el desarrollo del taller.
