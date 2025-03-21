# Plan de Pruebas Funcionales

Este documento describe las pruebas funcionales realizadas para la **Calculadora SOA (Sin Operadores Aritméticos)**.  
El objetivo es validar el correcto ingreso de datos por parte del usuario y la salida de los resultados esperados en la consola (CLI).

---

## ✅ Casos de Prueba Funcionales

| **Caso** | **Descripción**                                        | **Entrada**                        | **Resultado Esperado**                                                                 |
|:--------:|--------------------------------------------------------|-----------------------------------|----------------------------------------------------------------------------------------|
| **PF01** | Selección de operación válida (suma)                   | `1` → `4` → `5`                  | Mostrar: `✅ El resultado de 4 + 5 es: 9`                                              |
| **PF02** | Selección de operación inválida                        | `6`                               | Mostrar: `⚠️  Error: Opción inválida. Debe ingresar exactamente 1, 2, 3, 4 o 0.`      |
| **PF03** | Ingreso de número inválido (letras)                    | `1` → `a` → `5`                  | Mostrar: `⚠️  Entrada no válida. Debes ingresar números enteros.`                     |
| **PF04** | División por cero                                      | `4` → `5` → `0`                  | Mostrar: `❌ No se puede dividir por cero.` o `Math Error`                             |
| **PF05** | Secuencia de operaciones válidas y luego salir         | `2` → `10` → `5` → `0`           | Mostrar: `✅ El resultado de 10 - 5 es: 5` seguido de `👋 ¡Gracias por usar la calculadora SOA!` |
| **PF06** | Ingreso de número negativo (no permitido en esta versión) | `3` → `-4` → `5`                 | Mostrar: `⚠️ Error: Solo se permiten números enteros positivos.`                      |
| **PF07** | Resultado correcto de multiplicación                   | `3` → `4` → `3`                  | Mostrar: `✅ El resultado de 4 × 3 es: 12`                                             |
| **PF08** | Salir directamente del programa                        | `0`                               | Mostrar: `👋 ¡Gracias por usar la calculadora SOA!`                                   |

---

## 🔎 Notas:
- El menú de selección muestra opciones **numéricas**:  
  `1️⃣ Suma`  
  `2️⃣ Resta`  
  `3️⃣ Multiplicación`  
  `4️⃣ División`  
  `0️⃣ Salir`  
- Los resultados se muestran en pantalla a través de la consola (CLI).
- Todas las entradas de números deben ser **enteros positivos**, salvo los comandos de selección.
- Se contempla el manejo de errores para entradas inválidas (letras, negativos, opción fuera de rango).
- El flujo permite al usuario repetir operaciones o salir en cualquier momento.

---

## 🛠️ Entorno de Pruebas
- **Sistema Operativo:** Windows / Linux / macOS  
- **Entorno de ejecución:** Consola de comandos (CLI)  
- **Versión de Python:** 3.x  
