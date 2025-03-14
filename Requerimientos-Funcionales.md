# Requerimientos Funcionales

Este documento detalla los requerimientos funcionales para la Calculadora SOA (Sin Operadores Aritméticos).

---

## 1. Selección de Operación
El sistema debe permitir al usuario elegir entre las cuatro operaciones básicas:
- Suma
- Resta
- Multiplicación
- División

---

## 2. Entrada de Datos
Antes de realizar cualquier cálculo, el sistema debe solicitar al usuario que ingrese el primer número.

---

## 3. Entrada del Segundo Número (si aplica)
Para operaciones que requieren dos valores (suma, resta, multiplicación y división), el sistema debe pedir al usuario que ingrese el segundo número.

---

## 4. Cálculo sin Operadores Aritméticos
La calculadora debe realizar las operaciones sin utilizar directamente los operadores aritméticos (`+`, `-`, `*`, `/`).  
En su lugar, se deben utilizar métodos alternativos, como sumas o restas repetitivas.

---

## 5. Mostrar Resultado
Una vez realizado el cálculo, el sistema debe mostrar el resultado en pantalla con el siguiente formato:

    El resultado es: {valor}

donde `{valor}` será reemplazado por el resultado del cálculo.

---

## 6. Ejecución Continua
Después de mostrar el resultado, el programa debe permitir al usuario realizar otra operación sin necesidad de reiniciarlo.  
El sistema debe permanecer activo hasta que el usuario decida finalizar.

---

## 7. Opción para Salir
El usuario debe tener la posibilidad de cerrar el programa en cualquier momento, seleccionando la opción "salir" en el menú principal.

---

## 8. Soporte para Nuevas Funciones Matemáticas
La arquitectura del código debe estar diseñada para permitir la adición de nuevas funciones matemáticas (por ejemplo: cálculo de factorial, raíz cuadrada o potencias) sin afectar el funcionamiento de las operaciones básicas existentes.

---

## 9. Manejo de Errores en la Entrada
Si el usuario ingresa un valor inválido (por ejemplo, una letra en lugar de un número), el programa debe:
- Mostrar un mensaje de error informando al usuario del problema.
- Solicitar nuevamente la entrada de datos sin cerrar el programa.

---
