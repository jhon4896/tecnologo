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
