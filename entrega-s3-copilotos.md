# Entrega ejercicio S3 – Auditoría de contexto y creación de skill

## Parte A – Auditoría de contexto

### Proyecto auditado

Repositorio utilizado: sandbox de OpenSpec de la sesión S2.

### Readiness mínima

- Claude Code arranca correctamente dentro del repositorio.
- Cursor abre el proyecto sin errores.
- El código del proyecto está accesible para lectura.
- Se utilizó únicamente un prompt de exploración sin modificar archivos.

### Prompt utilizado

```text
Explora este repositorio y dime qué entiendes de su arquitectura:
stack, estructura de carpetas, cómo se arranca, convenciones que detectes.
No modifiques nada, solo análisis.
```

### Hallazgos: cosas que el agente no pudo inferir completamente

#### 1. Comandos exactos de trabajo

El agente puede analizar la estructura del proyecto, pero no puede saber con certeza qué comandos deben utilizarse para arrancar el proyecto, ejecutar pruebas o desplegarlo si no están documentados.

#### 2. Convenciones internas

El agente no puede conocer reglas específicas del equipo como convenciones para nombrar ramas, escribir commits o estructurar determinadas funcionalidades.

#### 3. Restricciones operativas

No puede saber qué carpetas o archivos no deben modificarse sin instrucciones explícitas.

#### 4. Objetivo real del proyecto

Puede inferir parte del propósito por la estructura, pero no entiende completamente el contexto de negocio o el objetivo final de la aplicación.

#### 5. Criterios de calidad esperados

No puede deducir el nivel de detalle esperado para pruebas, documentación o revisiones de código sin una guía adicional.


## Parte B – Skill creada en Claude Code

### Skill creada

**Nombre:** conventional-commits

**Propósito:** generar mensajes de commit siguiendo el estándar Conventional Commits.

### Ubicación

```text
.claude/skills/conventional-commits/SKILL.md
```

### Decisiones de diseño tomadas

#### Decisión 1

Elegí una skill para generar mensajes de commit porque es una tarea frecuente y fácil de estandarizar.

#### Decisión 2

Incluí una lista de tipos permitidos (`feat`, `fix`, `docs`, `refactor`, etc.) para asegurar consistencia en los mensajes generados.

#### Decisión 3

Añadí ejemplos concretos para facilitar que Claude entienda el formato esperado.

#### Decisión 4

Definí restricciones claras indicando que no debe generar mensajes vagos ni modificar código.

### Qué me resultó fácil

- Elegir una skill útil para el trabajo diario.
- Definir ejemplos de mensajes de commit.
- Identificar los tipos principales de Conventional Commits.

### Qué me resultó ambiguo o difícil de decidir

- Cuánto detalle incluir en la descripción para que la skill se active correctamente.
- Si escribir la skill completamente en español o parcialmente en inglés.
- Determinar cuántos ejemplos eran necesarios.

### Tiempo real invertido

- Lectura de documentación: 10 minutos.
- Diseño de la skill: 10 minutos.
- Creación del archivo: 15 minutos.
- Prueba inicial: 5 minutos.

**Tiempo total:** aproximadamente 40 minutos.

### Qué probaría si tuviera más tiempo

- Probar la skill con distintos tipos de cambios reales.
- Ajustar la descripción para mejorar su activación automática.
- Añadir validaciones para mensajes más complejos.

---

## Resultado de la prueba

### Prompt utilizado

```text
Genera un mensaje de commit para la creación de una skill de Conventional Commits y la documentación del ejercicio S3.
```

### Resultado esperado

```text
docs(s3): add exercise documentation and commit skill
```

### Observación

La skill se activó correctamente y generó un mensaje siguiendo el formato Conventional Commits. El resultado fue claro, corto y coherente con el cambio descrito.

### Posibles mejoras

La skill podría ampliarse para analizar automáticamente los archivos modificados y sugerir el tipo de commit más adecuado.