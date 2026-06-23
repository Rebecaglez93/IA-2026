````markdown
---
name: conventional-commits
description: Use this skill when the user asks to create, improve, or review a Git commit message following the Conventional Commits format.
---

# Skill de Conventional Commits

## Propósito

Ayudar a generar mensajes de commit claros utilizando el estándar Conventional Commits.

## Formato

El mensaje debe seguir esta estructura:

```text
<type>(optional scope): <descripción corta>
```

### Ejemplos

```text
feat(auth): add login validation
fix(api): handle empty response
docs(readme): update installation steps
refactor(email): simplify validation logic
test(user): add unit tests for registration
```

## Tipos permitidos

- feat: nueva funcionalidad
- fix: corrección de errores
- docs: cambios en documentación
- style: cambios de formato sin modificar lógica
- refactor: reorganización de código sin cambiar comportamiento
- test: incorporación o actualización de pruebas
- chore: tareas de mantenimiento
- ci: cambios relacionados con integración continua
- build: cambios en compilación o dependencias

## Instrucciones

Cuando el usuario solicite un mensaje de commit:

1. Leer la descripción del cambio realizado.
2. Seleccionar el tipo más adecuado.
3. Añadir un scope solo cuando sea evidente.
4. Generar una descripción breve y clara.
5. Mantener el mensaje conciso.
6. No inventar detalles técnicos que no hayan sido proporcionados.
7. Si falta información, generar la opción más segura posible.

## Salida esperada

Devolver un único mensaje de commit recomendado.

Opcionalmente se puede incluir una alternativa.

## No hacer

- No usar emojis.
- No generar mensajes vagos.
- No modificar código.
````
