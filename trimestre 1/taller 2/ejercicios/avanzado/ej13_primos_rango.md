
# Ejercicio 13: Búsqueda de Números Primos en un Rango

## Enunciado
Desarrollar un algoritmo que permita ingresar dos números enteros que representen el límite inferior y el límite superior de un rango. Posteriormente, el algoritmo deberá recorrer todos los números comprendidos entre dichos límites y determinar cuáles son números primos, mostrando en pantalla cada uno de ellos.

---

## Análisis
1. **Definición de variables:**
   * Se declaran variables de tipo `Entero` (`inicioRango`, `finRango`, `temp`, `i` y `d`) para almacenar los límites del rango, controlar los ciclos y realizar las divisiones.
   * Se declara una variable de tipo `Logico` (`resultado`) para determinar si un número es primo o no.

2. **Entrada de datos (`Leer`):**
   * Se solicita al usuario ingresar el límite inferior y el límite superior del rango.

3. **Organización del rango (`Si`):**
   * Se verifica si el límite inferior es mayor que el superior.
   * Si esto ocurre, se intercambian los valores utilizando una variable auxiliar llamada `temp`, para garantizar que el recorrido se realice correctamente.

4. **Proceso de búsqueda (`Para`):**
   * Se utiliza un ciclo `Para` que recorre todos los números desde el límite inferior hasta el límite superior.
   * Para cada número se llama a la función `EsPrimo`, encargada de verificar si cumple las condiciones para ser un número primo.

5. **Verificación de números primos (`Funcion`):**
   * Se comprueba si el número es menor que 2. Si es así, no es primo.
   * Si el número es mayor o igual a 2, se inicializa la variable `resultado` en `Verdadero`.
   * Se utiliza un ciclo `Mientras` para comprobar si el número tiene divisores distintos de 1 y de sí mismo.
   * Si se encuentra un divisor exacto, el número no es primo y la variable `resultado` cambia a `Falso`.
   * La búsqueda de divisores se realiza hasta la raíz cuadrada del número, utilizando la condición `d * d <= n`.

6. **Salida:**
   * Se muestran en pantalla todos los números primos encontrados dentro del rango ingresado por el usuario.

---

## Pseudocódigo

```text
Funcion resultado <- EsPrimo(n)
    Definir d Como Entero
    Definir resultado Como Logico

    Si n < 2 Entonces
        resultado <- Falso
    Sino
        resultado <- Verdadero
        d <- 2

        Mientras d * d <= n Y resultado Hacer
            Si n MOD d = 0 Entonces
                resultado <- Falso
            FinSi

            d <- d + 1
        FinMientras
    FinSi
FinFuncion

Algoritmo PrimosEnRango
    Definir inicioRango, finRango, temp, i Como Entero

    Escribir "Ingrese el limite inferior del rango:"
    Leer inicioRango

    Escribir "Ingrese el limite superior del rango:"
    Leer finRango

    Si inicioRango > finRango Entonces
        temp <- inicioRango
        inicioRango <- finRango
        finRango <- temp
    FinSi

    Escribir "Numeros primos en el rango:"

    Para i <- inicioRango Hasta finRango Con Paso 1 Hacer
        Si EsPrimo(i) Entonces
            Escribir i
        FinSi
    FinPara
FinAlgoritmo
```
