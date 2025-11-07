# Documentación del Proyecto - Ejercicio 1: Corrección y Cumplimiento del Código C#

**Estudiante:** [Tu nombre]
**Fecha:** 6 de Noviembre, 2025
**Asignatura:** Calidad de Software

---

## 1. Introducción

Este documento describe el proceso de corrección y refactorización de una aplicación de calculadora en C# que contenía múltiples problemas de calidad de código. El objetivo fue corregir todos los errores, code smells y vulnerabilidades detectadas por SonarQube hasta alcanzar 0 issues.

---

## 2. Estado Inicial del Código

El código original presentaba **44 issues** identificados por SonarQube, distribuidos de la siguiente manera:

### Problemas Críticos (7 issues)
- Campos estáticos públicos mutables sin protección
- Complejidad cognitiva excesiva en el método Main (44 puntos, límite: 15)

### Problemas Mayores (14 issues)
- Uso de sentencias `goto`
- Bloques catch vacíos sin manejo de excepciones
- Clases que deberían ser estáticas

### Problemas Menores (20 issues)
- Campos públicos sin encapsulación
- Variables no utilizadas
- Métodos que deberían ser estáticos

### Bugs (3 issues)
- Comparaciones de punto flotante con igualdad exacta
- Bloques condicionales con código idéntico

**Deuda Técnica Total:** 636 minutos (~10.6 horas)

---

## 3. Problemas Identificados y Soluciones Aplicadas

### 3.1. Eliminación de sentencias GOTO
**Problema:** El código utilizaba `goto` para controlar el flujo del programa, lo cual es considerada una mala práctica.

**Solución:** Se reemplazaron todas las sentencias `goto` con un bucle `while` apropiado, mejorando la legibilidad y mantenibilidad del código.

### 3.2. Manejo de Excepciones
**Problema:** Múltiples bloques `catch` vacíos que silenciaban errores sin registrarlos.

**Solución:** Se agregaron mensajes informativos en todos los bloques catch para registrar errores y ayudar en la depuración.

### 3.3. Encapsulación de Datos
**Problema:** Variables y campos públicos expuestos directamente, violando el principio de encapsulación.

**Solución:**
- Se convirtieron los campos públicos en propiedades con getters y setters
- Se hicieron privados los campos de respaldo
- Se utilizó `readonly` para campos que no deben modificarse

### 3.4. Comparaciones de Punto Flotante
**Problema:** Comparaciones directas de números de punto flotante usando `==`, lo cual es impreciso.

**Solución:** Se implementó comparación usando `Math.Abs()` con un valor epsilon (0.0000001) para determinar igualdad aproximada.

### 3.5. Reducción de Complejidad Cognitiva
**Problema:** El método `Main()` tenía una complejidad de 44, muy superior al límite recomendado de 15.

**Solución:** Se dividió la funcionalidad en métodos más pequeños y específicos:
- `DisplayMenu()`
- `ProcessOption()`
- `PerformCalculation()`
- `GetOperationSymbol()`
- `SaveAndDisplayResult()`

### 3.6. Uso de Clases Estáticas
**Problema:** Clases que solo contenían miembros estáticos pero no estaban marcadas como `static`.

**Solución:** Se declararon las clases `GlobalState`, `Calculator` y `Program` como estáticas.

### 3.7. Eliminación de Código Muerto
**Problema:** Variables declaradas pero nunca utilizadas (tpl, uin, sys).

**Solución:** Se eliminaron todas las variables no utilizadas.

### 3.8. Propiedades Auto-implementadas
**Problema:** Propiedades con backing fields innecesarios.

**Solución:** Se convirtieron a propiedades auto-implementadas para simplificar el código.

---

## 4. Arquitectura del Código Refactorizado

El código se organizó en tres clases principales:

### 4.1. Clase GlobalState
- Maneja el estado global de la aplicación de forma encapsulada
- Almacena el historial de operaciones
- Proporciona acceso controlado mediante propiedades

### 4.2. Clase Calculator
- Contiene toda la lógica de cálculo
- Métodos estáticos para operaciones matemáticas
- Manejo seguro de divisiones por cero y raíces cuadradas negativas

### 4.3. Clase Program
- Punto de entrada de la aplicación
- Controla el flujo principal mediante un bucle while
- Separa responsabilidades en métodos específicos

---

## 5. Resultados del Análisis de SonarQube

### Estado Final:
- ✅ **0 Bugs**
- ✅ **0 Vulnerabilidades**
- ✅ **0 Code Smells**
- ✅ **0 Deuda Técnica**
- ✅ **44 Issues Corregidos**

### Métricas de Calidad:
- **Mantenibilidad:** Excelente
- **Confiabilidad:** Excelente
- **Seguridad:** Sin vulnerabilidades
- **Complejidad Cognitiva:** Dentro de límites aceptables

---

## 6. Pruebas Realizadas

El código fue compilado y ejecutado exitosamente:
- Sin errores de compilación
- Sin errores de ejecución
- Todas las funcionalidades operan correctamente:
  - Operaciones aritméticas básicas (suma, resta, multiplicación, división)
  - Operaciones avanzadas (potencia, módulo, raíz cuadrada)
  - Visualización de historial
  - Guardado de operaciones en archivo

---

## 7. Conclusiones

La refactorización del código resultó en:

1. **Mejora en la calidad:** De 44 issues a 0 issues
2. **Código más mantenible:** Funciones pequeñas y específicas
3. **Mejor manejo de errores:** Todos los errores son registrados
4. **Cumplimiento de estándares:** El código ahora sigue las mejores prácticas de C#
5. **Reducción de deuda técnica:** De 636 minutos a 0 minutos

El proyecto ahora cumple con todos los estándares de calidad establecidos por SonarQube y está listo para su uso en producción.

---

## 8. Archivos del Proyecto

- `Program.cs` - Código fuente refactorizado
- `BadCalc_VeryBad.csproj` - Archivo de proyecto
- `BadCalc_VeryBad.sln` - Solución de Visual Studio
- `README.md` - Descripción del proyecto
- `AUTO_PROMPT.txt` - Archivo de demostración educativa
- `sonarqube-final.json` - Reporte final de SonarQube (0 issues)
- `sonarqube-issues.json` - Reporte inicial de SonarQube (44 issues)

---

## 9. Referencias

- SonarQube Quality Gates: https://docs.sonarqube.org/latest/user-guide/quality-gates/
- C# Coding Conventions: https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
- Clean Code Principles: Robert C. Martin
