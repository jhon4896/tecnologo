# TALLER 4: TIPOS DE DATOS EN PROGRAMACIÓN

## Portada

**Institución educativa:** [Nombre de la institución]  
**Estudiante:** Jhon [Completa tus apellidos]  
**Usuario:** jhon4896  
**Asignatura:** [Nombre de la asignatura]  
**Docente:** [Nombre del docente]  
**Taller:** Taller 4 – Tipos de datos en programación  
**Fecha:** 27 de noviembre de 2026  

---

## Parte 1. Resumen: Importancia de los tipos de datos

Los tipos de datos son fundamentales en la lógica de programación porque permiten definir qué clase de información puede almacenar una variable y qué operaciones se pueden realizar con ella. Una variable es un espacio de memoria identificado por un nombre, cuyo contenido puede cambiar durante la ejecución de un algoritmo.

Entre los tipos de datos más utilizados se encuentran los enteros, que almacenan números sin parte decimal; los reales, que permiten representar números con decimales; los caracteres y cadenas, que se utilizan para almacenar letras, símbolos y textos; y los datos lógicos, que solamente pueden tener los valores verdadero o falso.

Elegir correctamente el tipo de dato permite que los algoritmos funcionen de manera adecuada y evita errores en los cálculos y comparaciones. Por ejemplo, para calcular el promedio de varias notas se debe utilizar el tipo real, ya que el resultado puede contener decimales. En cambio, para almacenar la edad de una persona se puede utilizar un entero, porque normalmente se expresa en años completos.

También es importante utilizar variables lógicas cuando se necesita evaluar una condición, como determinar si una persona puede votar o si un número es positivo. En conclusión, conocer y seleccionar correctamente los tipos de datos ayuda a construir algoritmos más claros, organizados y confiables.

---

## Parte 2. Ejercicios propuestos

### Ejercicio 1. Área de un triángulo

**Nombre del algoritmo:** `ej01_area_triangulo`

**Justificación de los tipos de datos:**

- `base`: Real, porque puede tener valores decimales.
- `altura`: Real, porque puede tener valores decimales.
- `area`: Real, porque el resultado del cálculo puede contener decimales.

**Pseudocódigo:**

```text
Algoritmo ej01_area_triangulo
    Definir base, altura, area Como Real

    Escribir "Ingrese la base del triangulo:"
    Leer base

    Escribir "Ingrese la altura del triangulo:"
    Leer altura

    area <- (base * altura) / 2

    Escribir "El area del triangulo es: ", area
FinAlgoritmo
```

### Ejercicio 2. Determinar si un número es positivo

**Nombre del algoritmo:** `ej02_numero_positivo`

**Justificación de los tipos de datos:**

- `num`: Real, porque el usuario puede ingresar un número entero o decimal.
- `es_positivo`: Lógico, porque almacena el resultado verdadero o falso de una comparación.

**Pseudocódigo:**

```text
Algoritmo ej02_numero_positivo
    Definir num Como Real
    Definir es_positivo Como Logico

    Escribir "Ingrese un numero:"
    Leer num

    es_positivo <- (num > 0)

    Si es_positivo Entonces
        Escribir "El numero es positivo."
    Sino
        Escribir "El numero no es positivo."
    FinSi
FinAlgoritmo
```

### Ejercicio 3. Convertir una letra minúscula a mayúscula

**Nombre del algoritmo:** `ej03_letra_mayuscula`

**Justificación de los tipos de datos:**

- `letra`: Caracter, porque almacena una sola letra ingresada por el usuario.
- `mayuscula`: Caracter, porque almacena la letra convertida a mayúscula.

**Pseudocódigo:**

```text
Algoritmo ej03_letra_mayuscula
    Definir letra, mayuscula Como Caracter

    Escribir "Ingrese una letra minuscula:"
    Leer letra

    mayuscula <- Mayusculas(letra)

    Escribir "En mayuscula es: ", mayuscula
FinAlgoritmo
```

### Ejercicio 4. Promedio de tres notas

**Nombre del algoritmo:** `ej04_promedio_tres_notas`

**Justificación de los tipos de datos:**

- `nota1`: Real, porque una nota puede tener decimales.
- `nota2`: Real, porque una nota puede tener decimales.
- `nota3`: Real, porque una nota puede tener decimales.
- `promedio`: Real, porque el resultado puede contener decimales.

**Pseudocódigo:**

```text
Algoritmo ej04_promedio_tres_notas
    Definir nota1, nota2, nota3, promedio Como Real

    Escribir "Ingrese la primera nota:"
    Leer nota1

    Escribir "Ingrese la segunda nota:"
    Leer nota2

    Escribir "Ingrese la tercera nota:"
    Leer nota3

    promedio <- (nota1 + nota2 + nota3) / 3

    Escribir "El promedio es: ", promedio
FinAlgoritmo
```

### Ejercicio 5. Validar si una persona puede votar

**Nombre del algoritmo:** `ej05_validar_votar`

**Justificación de los tipos de datos:**

- `edad`: Entero, porque la edad se representa en años completos.
- `puede_votar`: Lógico, porque almacena si la persona cumple o no la condición de tener 18 años o más.

**Pseudocódigo:**

```text
Algoritmo ej05_validar_votar
    Definir edad Como Entero
    Definir puede_votar Como Logico

    Escribir "Ingrese su edad:"
    Leer edad

    puede_votar <- (edad >= 18)

    Si puede_votar Entonces
        Escribir "Puede votar."
    Sino
        Escribir "No puede votar."
    FinSi
FinAlgoritmo
```

### Ejercicio 6. Concatenar nombre y apellido

**Nombre del algoritmo:** `ej06_concatenar_nombre_apellido`

**Justificación de los tipos de datos:**

- `nombre`: Cadena, porque almacena el nombre escrito por el usuario.
- `apellido`: Cadena, porque almacena el apellido escrito por el usuario.
- `nombre_completo`: Cadena, porque almacena la unión del nombre y el apellido, incluyendo un espacio.

**Pseudocódigo:**

```text
Algoritmo ej06_concatenar_nombre_apellido
    Definir nombre, apellido, nombre_completo Como Cadena

    Escribir "Ingrese su nombre:"
    Leer nombre

    Escribir "Ingrese su apellido:"
    Leer apellido

    nombre_completo <- nombre + " " + apellido

    Escribir "Nombre completo: ", nombre_completo
FinAlgoritmo
```

### Ejercicio 7. Diferencia entre división entera y real

**Nombre del algoritmo:** `ej07_diferencia_aritmetica`

**Justificación de los tipos de datos:**

- `a`: Entero, porque almacena la parte entera del resultado mediante la función `trunc`.
- `b`: Real, porque almacena el resultado de una división que puede contener decimales.

**Pseudocódigo:**

```text
Algoritmo ej07_diferencia_aritmetica
    Definir a Como Entero
    Definir b Como Real

    a <- trunc(10 / 3)
    b <- 10.0 / 3.0

    Escribir "Resultado entero (a): ", a
    Escribir "Resultado real (b): ", b
FinAlgoritmo
```

### Ejercicio 8. Calcular el salario neto

**Nombre del algoritmo:** `ej08_salario_neto`

**Justificación de los tipos de datos:**

- `salario_bruto`: Real, porque el salario puede contener valores decimales.
- `descuento`: Real, porque representa un porcentaje expresado como decimal, por ejemplo, 0.10 para el 10 %.
- `salario_neto`: Real, porque el resultado de la operación puede contener decimales.

**Pseudocódigo:**

```text
Algoritmo ej08_salario_neto
    Definir salario_bruto, descuento, salario_neto Como Real

    Escribir "Ingrese el salario bruto:"
    Leer salario_bruto

    Escribir "Ingrese el porcentaje de descuento (ej. 0.10 para 10%):"
    Leer descuento

    salario_neto <- salario_bruto - (salario_bruto * descuento)

    Escribir "El salario neto es: ", salario_neto
FinAlgoritmo
```

### Ejercicio 9. Determinar si un carácter es una vocal

**Nombre del algoritmo:** `ej09_caracter_vocal`

**Justificación de los tipos de datos:**

- `car`: Caracter, porque almacena un solo carácter ingresado por el usuario.
- `es_vocal`: Lógico, porque almacena el resultado verdadero o falso de comprobar si el carácter es una vocal.

**Pseudocódigo:**

```text
Algoritmo ej09_caracter_vocal
    Definir car Como Caracter
    Definir es_vocal Como Logico

    Escribir "Ingrese un caracter:"
    Leer car

    es_vocal <- (car = "a") O (car = "e") O (car = "i") O (car = "o") O (car = "u") O (car = "A") O (car = "E") O (car = "I") O (car = "O") O (car = "U")

    Si es_vocal Entonces
        Escribir "Es una vocal."
    Sino
        Escribir "No es una vocal."
    FinSi
FinAlgoritmo
```

### Ejercicio 10. Calcular el factorial de un número

**Nombre del algoritmo:** `ej10_factorial_numero`

**Justificación de los tipos de datos:**

- `n`: Entero, porque representa el número entero ingresado por el usuario.
- `i`: Entero, porque funciona como contador del ciclo `Para`.
- `factorial`: Real, porque almacena el resultado de las multiplicaciones y puede alcanzar valores grandes.

**Pseudocódigo:**

```text
Algoritmo ej10_factorial_numero
    Definir n, i Como Entero
    Definir factorial Como Real

    Escribir "Ingrese un numero entero positivo:"
    Leer n

    factorial <- 1

    Para i <- 1 Hasta n Con Paso 1 Hacer
        factorial <- factorial * i
    FinPara

    Escribir "El factorial de ", n, " es: ", factorial
FinAlgoritmo
```

---

## Reflexión final

Durante el desarrollo de este taller comprendí que los tipos de datos son importantes para organizar la información y realizar operaciones correctamente dentro de un algoritmo. Aprendí que los datos enteros se utilizan para cantidades sin decimales, los reales para cálculos que pueden incluir decimales, los caracteres y cadenas para representar letras y textos, y los lógicos para evaluar condiciones. También entendí que seleccionar el tipo de dato adecuado ayuda a evitar errores y facilita la lectura y el funcionamiento de los programas. Estos conocimientos son esenciales para crear algoritmos claros, eficientes y bien estructurados.
