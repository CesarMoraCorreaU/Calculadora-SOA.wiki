# Escenarios de Calidad de la Calculadora SOA

Este documento describe los **Escenarios de Calidad** para la **Calculadora SOA (Sin Operadores Aritméticos)**, destacando la nueva arquitectura modular del sistema.

---

## ID: CU001  
**Calidad**: Disponibilidad  
**Versión**: 2  

| Fuente                           | Estímulo                                      | Artefacto                    | Ambiente                          |
|----------------------------------|-----------------------------------------------|------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario selecciona la opción "suma" y proporciona dos números válidos | Módulo `sumar.py` de la Calculadora SOA | Ejecución en CLI (Windows, Linux o MacOS) |

**Respuesta:**  
El sistema realiza la suma utilizando el módulo `sumar.py`, sin emplear operadores aritméticos, y muestra el resultado al usuario.

**Medida de la Respuesta:**  
El cálculo se completa correctamente en menos de 1 segundo.

---

## ID: CU002  
**Calidad**: Disponibilidad  
**Versión**: 2  

| Fuente                           | Estímulo                                      | Artefacto                     | Ambiente                          |
|----------------------------------|-----------------------------------------------|-------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario selecciona "resta" e ingresa dos números válidos | Módulo `restar.py` de la Calculadora SOA | Ejecución en CLI en cualquier sistema operativo |

**Respuesta:**  
El sistema realiza la resta mediante el módulo `restar.py`, sin utilizar el operador `-`, y muestra el resultado.

**Medida de la Respuesta:**  
El cálculo se realiza en menos de 1 segundo, asegurando disponibilidad inmediata.

---

## ID: CU003  
**Calidad**: Disponibilidad  
**Versión**: 2  

| Fuente                           | Estímulo                                             | Artefacto                           | Ambiente                          |
|----------------------------------|------------------------------------------------------|-------------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario elige "multiplicación" e introduce dos valores válidos | Módulo `multiplicar.py` de la Calculadora SOA | CLI (Windows, Linux o MacOS) |

**Respuesta:**  
El sistema ejecuta la multiplicación utilizando el módulo `multiplicar.py` sin emplear el operador `*` y muestra el resultado en consola.

**Medida de la Respuesta:**  
La operación se completa en menos de 2 segundos.

---

## ID: CU004  
**Calidad**: Disponibilidad  
**Versión**: 2  

| Fuente                           | Estímulo                                          | Artefacto                         | Ambiente                          |
|----------------------------------|---------------------------------------------------|-----------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario selecciona "división" y proporciona dos números válidos | Módulo `dividir.py` de la Calculadora SOA | CLI (Windows, Linux o MacOS) |

**Respuesta:**  
El sistema realiza la división utilizando el módulo `dividir.py`, sin el operador `/`, mostrando el resultado en consola.

**Medida de la Respuesta:**  
El cálculo se realiza en menos de 2 segundos, garantizando una respuesta oportuna.

---

## ID: CU005  
**Calidad**: Usabilidad  
**Versión**: 2  

| Fuente                           | Estímulo                                          | Artefacto                    | Ambiente                          |
|----------------------------------|---------------------------------------------------|------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario elige una opción inválida desde el menú | `interfaz.py` | CLI en cualquier entorno |

**Respuesta:**  
El sistema informa sobre la opción inválida y vuelve a mostrar el menú sin cerrar la aplicación.

**Medida de la Respuesta:**  
El mensaje de error se presenta de inmediato y el menú se ofrece nuevamente en menos de 1 segundo.

---

## ID: CU006  
**Calidad**: Robustez  
**Versión**: 2  

| Fuente                           | Estímulo                                          | Artefacto                    | Ambiente                          |
|----------------------------------|---------------------------------------------------|------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario ingresa un valor no numérico al pedir un número | `interfaz.py` | CLI en cualquier entorno |

**Respuesta:**  
El sistema muestra un mensaje de error, solicitando nuevamente una entrada válida, sin que el sistema se bloquee.

**Medida de la Respuesta:**  
El mensaje de error se muestra inmediatamente. No hay cierre inesperado del programa.

---

## ID: CU007  
**Calidad**: Robustez  
**Versión**: 2  

| Fuente                           | Estímulo                                          | Artefacto                    | Ambiente                          |
|----------------------------------|---------------------------------------------------|------------------------------|-----------------------------------|
| Usuario que utiliza la calculadora | Usuario intenta dividir un número por cero        | `dividir.py` | CLI en cualquier entorno |

**Respuesta:**  
El sistema detecta la división por cero y muestra el mensaje "❌ No se puede dividir por cero." sin cerrar el programa.

**Medida de la Respuesta:**  
El mensaje es mostrado de inmediato y el sistema sigue funcionando correctamente.

---
