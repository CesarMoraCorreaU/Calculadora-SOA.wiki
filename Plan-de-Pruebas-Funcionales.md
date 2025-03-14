# Plan de Pruebas Funcionales

Este documento describe las pruebas funcionales realizadas para la **Calculadora SOA (Sin Operadores Aritméticos)**.  
El objetivo es validar el correcto ingreso de datos por parte del usuario y la salida de los resultados esperados en la consola.

---

## Casos de Prueba Funcionales

| Caso  | Descripción                                      | Entrada                                   | Resultado Esperado                                                                 |
|-------|--------------------------------------------------|-------------------------------------------|------------------------------------------------------------------------------------|
| PF01  | Ingreso de operación válida (suma)               | `suma`, `4`, `5`                         | Mostrar `El resultado de 4 + 5 es: 9`                                             |
| PF02  | Ingreso de operación inválida                    | `multiplicacions`                        | Mostrar `Error: Opción inválida. Debe ingresar exactamente 'suma', 'resta', 'multiplicación', 'división' o 'salir'.` |
| PF03  | Ingreso de número inválido (letras)              | `suma`, `a`, `5`                         | Mostrar `Entrada no válida. Debes ingresar números enteros positivos.`            |
| PF04  | División por cero                                | `division`, `5`, `0`                     | Mostrar `No se puede dividir por cero.` o `Math Error`                            |
| PF05  | Secuencia de operaciones y salir                 | `resta`, `10`, `5`, luego `salir`        | Mostrar el resultado de la resta y finalizar el programa                         |
| PF06  | Ingreso de número negativo                       | `multiplicación`, `-4`, `5`              | Mostrar `Error: Solo se permiten números positivos.`                              |
| PF07  | Resultado de multiplicación                      | `multiplicación`, `4`, `3`               | Mostrar `El resultado de 4 × 3 es: 12`                                            |
| PF08  | Salir del programa                               | `salir`                                  | Mostrar `Gracias por usar la calculadora SOA`                                     |

---

## Notas:
- Los resultados se muestran en pantalla a través de la consola (CLI).
- Todas las entradas deben ser números enteros positivos, salvo los comandos de operación.
- Se contempla el manejo de errores para entradas inválidas o mal ingresadas.
