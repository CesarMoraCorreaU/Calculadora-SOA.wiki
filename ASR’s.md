# Definición de ASR’s (Requerimientos de Atributos de Calidad)

Este documento describe los Requerimientos de Atributos de Calidad (ASR's) identificados para el proyecto **Calculadora SOA (Sin Operadores Aritméticos)**.  
Estos requisitos son significativos a nivel de arquitectura y afectan directamente la calidad y el diseño del sistema.

---

## ASR 1: Validación de Entradas
El sistema debe validar todas las entradas del usuario para:
- Garantizar que se ingresen valores numéricos enteros positivos.
- Evitar errores durante la ejecución de las operaciones.
- Proporcionar mensajes claros ante valores inválidos y solicitar la corrección sin finalizar la ejecución.

---

## ASR 2: Modularidad en el Código
El sistema debe implementarse de manera modular, mediante el uso de funciones independientes (o clases si se extiende), para:
- Facilitar la comprensión del código.
- Permitir la reutilización de componentes existentes.
- Simplificar la adición de nuevas operaciones matemáticas sin alterar el funcionamiento de las ya implementadas.

---

## ASR 3: Ejecución de Cálculos en Menos de 1 Segundo
El sistema debe ser capaz de realizar y mostrar el resultado de cualquier operación matemática básica en un tiempo máximo de 1 segundo, garantizando:
- Buena experiencia de usuario.
- Eficiencia en el procesamiento, incluso para valores numéricos altos.

---

## ASR 4: Manejo de Excepciones sin Interrupciones en la Ejecución
El sistema debe gestionar las excepciones mediante estructuras de control adecuadas, como `try` y `except`, para:
- Prevenir interrupciones inesperadas en la ejecución del programa.
- Asegurar que el sistema continúe funcionando correctamente después de un error controlado.
- Garantizar la robustez de la aplicación.

---