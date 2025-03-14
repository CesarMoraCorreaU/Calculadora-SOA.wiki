# Escenarios de Calidad

Este documento describe los Escenarios de Calidad para la **Calculadora SOA (Sin Operadores Aritméticos)**.

---

## ID: CU001  
**Disponibilidad**  
**Versión:** 1  

| Fuente                           | Estímulo                                      | Artefacto                       | Ambiente                              |
|----------------------------------|-----------------------------------------------|--------------------------------|---------------------------------------|
| Usuario que utiliza la calculadora | Usuario ingresa "suma" y dos números válidos | Calculadora sin operadores aritméticos | Ejecución del programa en cualquier entorno |

**Respuesta:**  
El sistema realiza la suma utilizando métodos alternativos y muestra el resultado en stdout.

**Medida de la Respuesta:**  
El cálculo se ejecuta correctamente en menos de 1 segundo.

---

## ID: CU002  
**Disponibilidad**  
**Versión:** 1  

| Fuente                           | Estímulo                                      | Artefacto                       | Ambiente                              |
|----------------------------------|-----------------------------------------------|--------------------------------|---------------------------------------|
| Usuario que utiliza la calculadora | Usuario ingresa "resta" y dos números válidos | Calculadora sin operadores aritméticos | Ejecución del programa en cualquier entorno |

**Respuesta:**  
El sistema realiza la resta utilizando métodos alternativos y muestra el resultado en stdout.

**Medida de la Respuesta:**  
El cálculo se ejecuta correctamente en menos de 1 segundo.

---

## ID: CU003  
**Disponibilidad**  
**Versión:** 1  

| Fuente                           | Estímulo                                             | Artefacto                       | Ambiente                              |
|----------------------------------|------------------------------------------------------|--------------------------------|---------------------------------------|
| Usuario que utiliza la calculadora | Usuario ingresa "multiplicación" y dos números válidos | Calculadora sin operadores aritméticos | Ejecución del programa en cualquier entorno |

**Respuesta:**  
El sistema realiza la multiplicación sin utilizar el operador `*` y muestra el resultado en stdout.

**Medida de la Respuesta:**  
El cálculo se ejecuta correctamente en menos de 2 segundos.

---

## ID: CU004  
**Disponibilidad**  
**Versión:** 1  

| Fuente                           | Estímulo                                          | Artefacto                       | Ambiente                              |
|----------------------------------|---------------------------------------------------|--------------------------------|---------------------------------------|
| Usuario que utiliza la calculadora | Usuario ingresa "división" y dos números válidos | Calculadora sin operadores aritméticos | Ejecución del programa en cualquier entorno |

**Respuesta:**  
El sistema realiza la división sin utilizar el operador `/` y muestra el resultado en stdout.

**Medida de la Respuesta:**  
El cálculo se ejecuta correctamente en menos de 2 segundos.

---

## ID: CU007  
**Disponibilidad**  
**Versión:** 1  

| Fuente                           | Estímulo                                     | Artefacto                       | Ambiente                              |
|----------------------------------|----------------------------------------------|--------------------------------|---------------------------------------|
| Usuario que utiliza la calculadora | El usuario ingresa una operación inválida    | Calculadora sin operadores aritméticos | Ejecución del programa en cualquier entorno |

**Respuesta:**  
El sistema valida la entrada y solicita una opción correcta.

**Medida de la Respuesta:**  
El sistema muestra el mensaje de error
