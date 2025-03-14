# Justificación de Decisiones Arquitectónicas

Este documento describe las decisiones arquitectónicas clave adoptadas durante el desarrollo de la **Calculadora SOA (Sin Operadores Aritméticos)** y la justificación de cada una de ellas.

---

## 1. Uso de Python
Se eligió **Python** como lenguaje de programación por su simplicidad y facilidad para:
- Manejar la entrada y salida de datos en la línea de comandos.
- Implementar lógica algorítmica de manera clara y concisa.
- Facilitar el aprendizaje y la comprensión del código por parte de otros desarrolladores.

---

## 2. Interfaz Basada en CLI
Se optó por una **interfaz basada en línea de comandos (CLI)** debido a que:
- Permite una interacción rápida y sencilla sin necesidad de interfaces gráficas.
- Hace que el programa sea más ligero, portable y accesible desde cualquier entorno que disponga de una terminal.
- Simplifica la ejecución en múltiples sistemas operativos.

---

## 3. Estructura Modular
Cada operación matemática se implementa como una **función independiente**, lo cual:
- Mejora la **mantenibilidad**, facilitando la corrección de errores y la implementación de mejoras.
- Facilita la **escalabilidad**, permitiendo agregar nuevas operaciones sin modificar la estructura existente.
- Promueve la reutilización de código y la separación de responsabilidades.

---

## 4. Evitar Operadores Aritméticos
Se implementaron métodos alternativos basados en:
- **Lógica de bits**, ciclos y sumas/reducciones repetitivas.
- Esto garantiza el cumplimiento del requerimiento de no utilizar directamente los operadores aritméticos (`+`, `-`, `*`, `/`).
- Permite comprender y demostrar los fundamentos de la aritmética a bajo nivel.

---

## 5. Gestión de Errores
El sistema incluye mecanismos para:
- Validar las entradas del usuario, asegurando que solo se introduzcan números enteros positivos.
- Manejar excepciones como la **división por cero** o entradas **no numéricas**, aumentando la robustez del sistema.
- Mejorar la experiencia de usuario evitando cierres inesperados y guiando al usuario en caso de errores.

---

## 6. Extensibilidad
La arquitectura está diseñada para ser **extensible**, permitiendo:
- Agregar nuevas operaciones matemáticas (como cálculo de factorial, raíz cuadrada o potencias) sin impactar el comportamiento de las funciones ya existentes.
- Mantener la simplicidad y claridad en el código a medida que se incorporen nuevas funcionalidades.

---