---

## Pseudocódigo

```text
Algoritmo OrdenamientoBurbuja
    Definir vec Como Entero
    Dimension vec[8]
    Definir i, j, aux Como Entero
    Para i <- 1 Hasta 8 Con Paso 1 Hacer
        Escribir "Ingrese el numero ", i, ":"
        Leer vec[i]
    FinPara
    Para i <- 1 Hasta 7 Con Paso 1 Hacer
        Para j <- 1 Hasta 8 - i Con Paso 1 Hacer
            Si vec[j] > vec[j + 1] Entonces
                aux <- vec[j]
                vec[j] <- vec[j + 1]
                vec[j + 1] <- aux
            FinSi
        FinPara
    FinPara
    Escribir "Vector ordenado de menor a mayor:"
    Para i <- 1 Hasta 8 Con Paso 1 Hacer
        Escribir vec[i]
    FinPara
FinAlgoritmo
