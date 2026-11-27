---

## Pseudocódigo

```text
Algoritmo SistemaInventario
    Definir inventario Como Caracter
    Dimension inventario[10]
    Definir opcionM, totalProd, i Como Entero
    Definir productoBuscado Como Caracter
    Definir encontrado Como Logico
    totalProd <- 0
    opcionM <- 0
    Mientras opcion <> 4 Hacer
        Escribir "--- MENU INVENTARIO ---"
        Escribir "1. Agregar producto"
        Escribir "2. Listar productos"
        Escribir "3. Buscar producto"
        Escribir "4. Salir"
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
