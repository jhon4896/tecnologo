# TALLER 6 – TABLAS DE VERDAD Y OPERADORES LÓGICOS

## Portada

**Nombre del estudiante:** Jhon Fernando Castañeda mesa.   
**Fecha:** 28 de noviembre de 2026    

---

# Parte 1. Resumen: ¿Qué es una tabla de verdad y para qué sirve?

Una tabla de verdad es una herramienta de la lógica que permite representar todas las combinaciones posibles de los valores de una o varias proposiciones y determinar el resultado de una expresión lógica. Las proposiciones pueden ser verdaderas o falsas, y mediante operadores lógicos como Y, O y NO se pueden construir condiciones más complejas.

El operador **Y** (AND) produce un resultado verdadero únicamente cuando todas las condiciones que relaciona son verdaderas. El operador **O** (OR) produce un resultado verdadero cuando al menos una de las condiciones es verdadera. Por su parte, el operador **NO** (NOT) invierte el valor lógico: si una proposición es verdadera, su negación es falsa, y si es falsa, su negación es verdadera.

En lógica de programación, las tablas de verdad sirven para analizar y comprobar las condiciones que se utilizan en estructuras como `Si`, `Mientras` y otros ciclos o decisiones. Permiten conocer exactamente en qué casos un algoritmo ejecutará una instrucción y en cuáles tomará una alternativa. También ayudan a encontrar errores en expresiones que combinan varios operadores.

De acuerdo con los conceptos de lógica proposicional estudiados en el capítulo 4.4.3 de *Lógica de programación*, de Omar Iván Trejos Buriticá, las tablas de verdad permiten comprender de manera organizada el comportamiento de las expresiones lógicas. Su uso es importante porque facilita la construcción de condiciones correctas, mejora el razonamiento lógico y ayuda a desarrollar algoritmos más claros y confiables.

### Operadores lógicos principales

| Operador | Significado | Resultado verdadero cuando... |
|---|---|---|
| Y | AND | Todas las condiciones son verdaderas |
| O | OR | Al menos una condición es verdadera |
| NO | NOT | La condición original es falsa |

### Tablas básicas

#### Operador Y

| A | B | A Y B |
|---|---|---|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

#### Operador O

| A | B | A O B |
|---|---|---|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

#### Operador NO

| A | NO A |
|---|---|
| V | F |
| F | V |

---

# Parte 2. Ejercicios resueltos

## Ejercicio 1. Operador Y

### Objetivo
Evaluar si una persona puede conducir según su edad y si tiene licencia.

### Variables lógicas
- A: La persona tiene 18 años o más.
- L: La persona tiene licencia.

### Tabla de verdad

| A | L | A Y L |
|---|---|---|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej01_operador_y
    Definir edad Como Entero
    Definir tiene_licencia Como Logico
    Escribir "Ingrese su edad:"
    Leer edad
    Escribir "¿Tiene licencia? (Verdadero/Falso):"
    Leer tiene_licencia
    Si (edad >= 18) Y (tiene_licencia = Verdadero) Entonces
        Escribir "Puede conducir."
    Sino
        Escribir "No puede conducir."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera únicamente cuando la persona tiene 18 años o más y también tiene licencia. Si alguna de las dos condiciones es falsa, no puede conducir según el algoritmo.

---

## Ejercicio 2. Operador O

### Objetivo
Determinar si un día corresponde al fin de semana.

### Variables lógicas
- S: El día es sábado.
- D: El día es domingo.

### Tabla de verdad

| S | D | S O D |
|---|---|---|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej02_operador_o
    Definir dia Como Cadena
    Escribir "Ingrese el dia de la semana (en minusculas y sin tilde):"
    Leer dia
    Si (dia = "sabado") O (dia = "domingo") Entonces
        Escribir "Es fin de semana."
    Sino
        Escribir "No es fin de semana."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando el día ingresado es sábado o domingo. Es falsa cuando el día no corresponde a ninguno de esos dos días.

---

## Ejercicio 3. Operador NO

### Objetivo
Determinar si una persona puede salir sin paraguas según si está lloviendo.

### Variable lógica
- L: Está lloviendo.

### Tabla de verdad

| L | NO L |
|---|---|
| V | F |
| F | V |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej03_operador_no
    Definir esta_lloviendo Como Logico
    Escribir "¿Esta lloviendo? (Verdadero/Falso):"
    Leer esta_lloviendo
    Si NO (esta_lloviendo) Entonces
        Escribir "Puede salir sin paraguas."
    Sino
        Escribir "Lleve paraguas."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando no está lloviendo. Si está lloviendo, la negación es falsa y el algoritmo recomienda llevar paraguas.

---

## Ejercicio 4. Operador Y con NO

### Objetivo
Determinar si una persona puede comprar en una tienda.

### Variables lógicas
- D: Tiene dinero.
- C: La tienda está cerrada.

### Condición
D Y NO C

### Tabla de verdad

| D | C | NO C | D Y NO C |
|---|---|---|---|
| V | V | F | F |
| V | F | V | V |
| F | V | F | F |
| F | F | V | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej04_y_con_no
    Definir tengo_dinero, esta_cerrado Como Logico
    Escribir "¿Tiene dinero? (Verdadero/Falso):"
    Leer tengo_dinero
    Escribir "¿Esta cerrado? (Verdadero/Falso):"
    Leer esta_cerrado
    Si (tengo_dinero) Y NO (esta_cerrado) Entonces
        Escribir "Puede comprar en la tienda."
    Sino
        Escribir "No puede comprar en la tienda."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando la persona tiene dinero y la tienda no está cerrada. Si no tiene dinero o la tienda está cerrada, la condición es falsa.

---

## Ejercicio 5. Operador O con NO

### Objetivo
Determinar si una persona puede salir a jugar.

### Variables lógicas
- T: Tiene tarea.
- F: Es fin de semana.

### Condición
NO T O F

### Tabla de verdad

| T | F | NO T | NO T O F |
|---|---|---|---|
| V | V | F | V |
| V | F | F | F |
| F | V | V | V |
| F | F | V | V |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej05_o_con_no
    Definir tengo_tarea, es_fin_de_semana Como Logico
    Escribir "¿Tiene tarea? (Verdadero/Falso):"
    Leer tengo_tarea
    Escribir "¿Es fin de semana? (Verdadero/Falso):"
    Leer es_fin_de_semana
    Si NO (tengo_tarea) O (es_fin_de_semana) Entonces
        Escribir "Puede salir a jugar."
    Sino
        Escribir "No puede salir a jugar."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando no tiene tarea o cuando es fin de semana. Solo es falsa cuando tiene tarea y no es fin de semana.

---

## Ejercicio 6. Acceso al sistema

### Objetivo
Evaluar si se permite el acceso al sistema.

### Variables lógicas
- P: La contraseña es correcta.
- B: La cuenta está bloqueada.

### Condición
P Y NO B

### Tabla de verdad

| P | B | NO B | P Y NO B |
|---|---|---|---|
| V | V | F | F |
| V | F | V | V |
| F | V | F | F |
| F | F | V | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej06_acceso_sistema
    Definir password_correcta, cuenta_bloqueada Como Logico
    Escribir "¿La contrasena es correcta? (Verdadero/Falso):"
    Leer password_correcta
    Escribir "¿La cuenta esta bloqueada? (Verdadero/Falso):"
    Leer cuenta_bloqueada
    Si password_correcta Y NO (cuenta_bloqueada) Entonces
        Escribir "Acceso concedido."
    Sino
        Escribir "Acceso denegado."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando la contraseña es correcta y la cuenta no está bloqueada. En cualquier otro caso, el acceso es denegado.

---

## Ejercicio 7. Descuento en tienda

### Objetivo
Determinar si un cliente obtiene un descuento.

### Variables lógicas
- A: La compra es mayor a $100.
- B: Es cliente frecuente.
- C: La compra es mayor a $200.

### Condición
(A Y B) O C

### Tabla de verdad

| A | B | C | A Y B | (A Y B) O C |
|---|---|---|---|---|
| V | V | V | V | V |
| V | V | F | V | V |
| V | F | V | F | V |
| V | F | F | F | F |
| F | V | V | F | V |
| F | V | F | F | F |
| F | F | V | F | V |
| F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej07_descuento_tienda
    Definir compra_mayor_100, cliente_frecuente, compra_mayor_200 Como Logico
    Escribir "¿Compra mayor a $100? (Verdadero/Falso):"
    Leer compra_mayor_100
    Escribir "¿Es cliente frecuente? (Verdadero/Falso):"
    Leer cliente_frecuente
    Escribir "¿Compra mayor a $200? (Verdadero/Falso):"
    Leer compra_mayor_200
    Si (compra_mayor_100 Y cliente_frecuente) O compra_mayor_200 Entonces
        Escribir "Aplica descuento."
    Sino
        Escribir "No aplica descuento."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando la compra es mayor a $100 y el cliente es frecuente, o cuando la compra es mayor a $200, sin importar si es cliente frecuente.

---

## Ejercicio 8. Aprobación de crédito

### Objetivo
Determinar si una persona puede obtener un crédito.

### Variables lógicas
- A: Tiene ingresos mayores a $1000.
- B: No tiene deudas.
- C: Tiene fiador.

### Condición
(A Y B) O C

### Tabla de verdad

| A | B | C | A Y B | (A Y B) O C |
|---|---|---|---|---|
| V | V | V | V | V |
| V | V | F | V | V |
| V | F | V | F | V |
| V | F | F | F | F |
| F | V | V | F | V |
| F | V | F | F | F |
| F | F | V | F | V |
| F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej08_aprobacion_credito
    Definir ingresos_mayores_1000, sin_deudas, tiene_fiador Como Logico
    Escribir "¿Ingresos mayores a $1000? (Verdadero/Falso):"
    Leer ingresos_mayores_1000
    Escribir "¿No tiene deudas? (Verdadero/Falso):"
    Leer sin_deudas
    Escribir "¿Tiene fiador? (Verdadero/Falso):"
    Leer tiene_fiador
    Si (ingresos_mayores_1000 Y sin_deudas) O tiene_fiador Entonces
        Escribir "Credito aprobado."
    Sino
        Escribir "Credito no aprobado."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando la persona tiene ingresos mayores a $1000 y no tiene deudas, o cuando tiene fiador. Si no cumple ninguna de esas alternativas, el crédito no se aprueba.

---

## Ejercicio 9. Validar triángulo

### Objetivo
Determinar si tres lados pueden formar un triángulo válido.

### Variables lógicas
- A: a + b > c.
- B: a + c > b.
- C: b + c > a.

### Condición
A Y B Y C

### Tabla de verdad

| A | B | C | A Y B | A Y B Y C |
|---|---|---|---|---|
| V | V | V | V | V |
| V | V | F | V | F |
| V | F | V | F | F |
| V | F | F | F | F |
| F | V | V | F | F |
| F | V | F | F | F |
| F | F | V | F | F |
| F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej09_validar_triangulo
    Definir a, b, c Como Real
    Escribir "Ingrese el lado a:"
    Leer a
    Escribir "Ingrese el lado b:"
    Leer b
    Escribir "Ingrese el lado c:"
    Leer c
    Si (a + b > c) Y (a + c > b) Y (b + c > a) Entonces
        Escribir "Los lados forman un triangulo valido."
    Sino
        Escribir "Los lados NO forman un triangulo valido."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera únicamente cuando las tres desigualdades se cumplen al mismo tiempo. Si una de ellas es falsa, los lados no forman un triángulo válido.

---

## Ejercicio 10. Clasificar número especial

### Objetivo
Determinar si un número es especial según su signo y paridad.

### Variables lógicas
- P: El número es positivo.
- E: El número es par.
- N: El número es negativo.
- I: El número es impar.

### Condición
(P Y E) O (N Y I)

### Tabla de verdad completa

| P | E | N | I | P Y E | N Y I | Resultado |
|---|---|---|---|---|---|---|
| V | V | V | V | V | V | V |
| V | V | V | F | V | F | V |
| V | V | F | V | V | F | V |
| V | V | F | F | V | F | V |
| V | F | V | V | F | V | V |
| V | F | V | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | F | F | F | F | F |
| F | V | V | V | F | V | V |
| F | V | V | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | F | F | F | F | F |
| F | F | V | V | F | V | V |
| F | F | V | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej10_clasificar_numero
    Definir num Como Entero
    Definir es_positivo, es_par, es_negativo, es_impar Como Logico
    Escribir "Ingrese un numero entero:"
    Leer num
    es_positivo <- (num > 0)
    es_par <- (num MOD 2 = 0)
    es_negativo <- (num < 0)
    es_impar <- (num MOD 2 <> 0)
    Si (es_positivo Y es_par) O (es_negativo Y es_impar) Entonces
        Escribir "El numero es ESPECIAL."
    Sino
        Escribir "El numero NO es especial."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando el número es positivo y par, o cuando es negativo e impar. El cero no cumple ninguna de las dos alternativas y no se considera especial.

---

## Ejercicio 11. Login múltiple

### Objetivo
Determinar si un usuario puede iniciar sesión teniendo en cuenta sus credenciales, el estado de la cuenta y la verificación de correo o teléfono.

### Variables lógicas
- U: Usuario correcto.
- P: Contraseña correcta.
- B: Cuenta bloqueada.
- C: Correo verificado.
- T: Teléfono verificado.

### Condición
U Y P Y NO B Y (C O T)

### Tabla de verdad completa

| U | P | B | C | T | C O T | NO B | Resultado |
|---|---|---|---|---|---|---|---|
| V | V | V | V | V | V | F | F |
| V | V | V | V | F | V | F |
| V | V | V | F | V | V | F |
| V | V | V | F | F | F | F |
| V | V | F | V | V | V | V |
| V | V | F | V | F | V | V |
| V | V | F | F | V | V | V |
| V | V | F | F | F | F | F |
| V | F | V | V | V | V | F |
| V | F | V | V | F | V | F |
| V | F | V | F | V | V | F |
| V | F | V | F | F | F | F |
| V | F | F | V | V | V | F |
| V | F | F | V | F | V | F |
| V | F | F | F | V | V | F |
| V | F | F | F | F | F | F |
| F | V | V | V | V | V | F |
| F | V | V | V | F | V | F |
| F | V | V | F | V | V | F |
| F | V | V | F | F | F | F |
| F | V | F | V | V | V | F |
| F | V | F | V | F | V | F |
| F | V | F | F | V | V | F |
| F | V | F | F | F | F | F |
| F | F | V | V | V | V | F |
| F | F | V | V | F | V | F |
| F | F | V | F | V | V | F |
| F | F | V | F | F | F | F |
| F | F | F | V | V | V | F |
| F | F | F | V | F | V | F |
| F | F | F | F | V | V | F |
| F | F | F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej11_login_multiple
    Definir usuario_correcto, password_correcta, cuenta_bloqueada, correo_verificado, telefono_verificado Como Logico
    Escribir "¿Usuario correcto? (Verdadero/Falso):"
    Leer usuario_correcto
    Escribir "¿Contrasena correcta? (Verdadero/Falso):"
    Leer password_correcta
    Escribir "¿Cuenta bloqueada? (Verdadero/Falso):"
    Leer cuenta_bloqueada
    Escribir "¿Correo verificado? (Verdadero/Falso):"
    Leer correo_verificado
    Escribir "¿Telefono verificado? (Verdadero/Falso):"
    Leer telefono_verificado
    Si usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado) Entonces
        Escribir "Inicio de sesion exitoso."
    Sino
        Escribir "No se puede iniciar sesion."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera únicamente cuando el usuario y la contraseña son correctos, la cuenta no está bloqueada y al menos uno de los dos métodos de verificación —correo o teléfono— está verificado.

---

## Ejercicio 12. Elegibilidad para beca

### Objetivo
Determinar si un estudiante puede obtener una beca según su promedio, materias aprobadas y publicaciones.

### Variables lógicas
- A: Promedio mayor o igual a 8.5.
- B: No tiene materias reprobadas.
- C: Promedio mayor o igual a 9.0.
- D: Tiene al menos dos publicaciones.

### Condición
(A Y B) O (C Y D)

### Tabla de verdad completa

| A | B | C | D | A Y B | C Y D | Resultado |
|---|---|---|---|---|---|---|
| V | V | V | V | V | V | V |
| V | V | V | F | V | F | V |
| V | V | F | V | V | F | V |
| V | V | F | F | V | F | V |
| V | F | V | V | F | V | V |
| V | F | V | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | F | F | F | F | F |
| F | V | V | V | F | V | V |
| F | V | V | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | F | F | F | F | F |
| F | F | V | V | F | V | V |
| F | F | V | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | F | F | F | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej12_elegibilidad_beca
    Definir promedio_ge_8_5, sin_reprobadas, promedio_ge_9_0, tiene_publicaciones Como Logico
    Escribir "¿Promedio >= 8.5? (Verdadero/Falso):"
    Leer promedio_ge_8_5
    Escribir "¿Sin materias reprobadas? (Verdadero/Falso):"
    Leer sin_reprobadas
    Escribir "¿Promedio >= 9.0? (Verdadero/Falso):"
    Leer promedio_ge_9_0
    Escribir "¿Tiene al menos 2 publicaciones? (Verdadero/Falso):"
    Leer tiene_publicaciones
    Si (promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones) Entonces
        Escribir "Elegible para la beca."
    Sino
        Escribir "No elegible para la beca."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando el estudiante tiene promedio de 8.5 o más y no tiene materias reprobadas, o cuando tiene promedio de 9.0 o más y al menos dos publicaciones.

---

## Ejercicio 13. Acceso VIP

### Objetivo
Determinar si una persona puede entrar a la sala VIP.

### Variables lógicas
- I: Tiene invitación.
- M: Es mayor de edad.
- S: Es socio del club.
- A: Está acompañado de menores.

### Condición
(I Y M) O (S Y NO A)

### Tabla de verdad completa

| I | M | S | A | I Y M | NO A | S Y NO A | Resultado |
|---|---|---|---|---|---|---|---|
| V | V | V | V | V | F | F | V |
| V | V | V | F | V | V | V | V |
| V | V | F | V | V | F | F | V |
| V | V | F | F | V | V | F | V |
| V | F | V | V | F | F | F | F |
| V | F | V | F | F | V | V | V |
| V | F | F | V | F | F | F | F |
| V | F | F | F | F | V | F | F |
| F | V | V | V | F | F | F | F |
| F | V | V | F | F | V | V | V |
| F | V | F | V | F | F | F | F |
| F | V | F | F | F | V | F | F |
| F | F | V | V | F | F | F | F |
| F | F | V | F | F | V | V | V |
| F | F | F | V | F | F | F | F |
| F | F | F | F | F | V | F | F |

### Pseudocódigo PSeInt

```pseudocode
Algoritmo ej13_acceso_vip
    Definir tiene_invitacion, es_mayor, es_socio, acompanado_menores Como Logico
    Escribir "¿Tiene invitacion? (Verdadero/Falso):"
    Leer tiene_invitacion
    Escribir "¿Es mayor de edad? (Verdadero/Falso):"
    Leer es_mayor
    Escribir "¿Es socio del club? (Verdadero/Falso):"
    Leer es_socio
    Escribir "¿Esta acompanado de menores? (Verdadero/Falso):"
    Leer acompanado_menores
    Si (tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores)) Entonces
        Escribir "Puede entrar a la sala VIP."
    Sino
        Escribir "No puede entrar a la sala VIP."
    FinSi
FinAlgoritmo
```

### Conclusión
La condición es verdadera cuando tiene invitación y es mayor de edad, o cuando es socio del club y no está acompañado de menores.

---

## Ejercicio 14. Contraseña segura

### Objetivo
Determinar si una contraseña cumple con todos los requisitos de seguridad establecidos.

### Variables lógicas
- L: Tiene al menos ocho caracteres.
- M: Tiene al menos una mayúscula.
- N: Tiene al menos un número.
- E: Tiene al menos un carácter especial.

### Condición
L Y M Y N Y E

### Tabla de verdad completa

| L | M | N | E | L Y M | L Y M Y N | Resultado |
|---|---|---|---|---|---|---|
| V | V | V | V | V | V | V |
| V | V | V | F | V | V | F |
| V | V | F | V | V | F | F |
| V | V | F | F | V | F | F |
| V | F | V | V | F | F | F |
| V | F | V | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | F | F | F | F | F |
| F | V | V | V | F | F | F |
| F | V | V | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | F | F | F | F | F |
| F | F | V | V | F | F | F |
| F | F | V | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | F | F | F | F | F |
