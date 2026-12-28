# CAZADORES RPG — PROJECT RULES

## 1. Reglas generales

1. Todo el desarrollo debe estar orientado a Minecraft Bedrock Edition.
2. Mantener una estructura organizada y modular.
3. Documentar el funcionamiento de cada sistema.
4. Evitar código duplicado e innecesario.
5. Priorizar estabilidad, rendimiento y compatibilidad.
6. **Respetar que ya existe una versión funcional: Alpha 0.1.0.**
7. No tratar el proyecto como un desarrollo desde cero.

## 2. Protección de Alpha 0.1.0

La Alpha 0.1.0 es la línea base funcional del proyecto. Sus funciones conocidas son:

- NPC Haru y Genzo.
- Diálogo introductorio.
- Misión para derrotar a 3 demonios.
- Aparición nocturna de demonios.
- Reconocimiento de la misión completada.
- Desbloqueo de técnicas de Agua.

Reglas obligatorias:

1. No borrar ni reemplazar estas funciones durante la limpieza o reorganización.
2. Antes de modificar un archivo existente, revisar su contenido, dependencias y propósito.
3. Si falta el código fuente de Alpha 0.1.0 en el repositorio, localizarlo y recuperarlo; no recrearlo a ciegas.
4. Mantener una copia o rama de respaldo antes de cambios estructurales importantes.
5. Después de cada cambio, comprobar que las funciones anteriores siguen operativas.
6. Si una modificación rompe una función existente, corregirla o revertir el cambio antes de continuar.
7. No declarar una función terminada solo porque exista documentación o código: debe probarse.

## 3. Reglas técnicas

1. Utilizar APIs compatibles con la versión objetivo de Minecraft Bedrock.
2. Revisar dependencias y manifiestos antes de modificar código.
3. Probar cada sistema antes de integrarlo.
4. Corregir errores antes de avanzar.
5. Mantener separados Behavior Pack y Resource Pack cuando la arquitectura lo requiera.
6. Preferir cambios pequeños, revisables y reversibles.

## 4. Reglas de colaboración

1. Dl-seya es el Director General.
2. Dl-zoro es el Director Técnico.
3. Dl-joh es el Diseñador Principal de Sistemas.
4. Documentar las decisiones técnicas importantes.
5. Comunicar archivos modificados, motivos y pruebas realizadas.
6. No sobrescribir trabajo de otro integrante sin revisar sus cambios.
7. Cuando se reciban aportaciones de otro integrante, revisar compatibilidad antes de integrarlas.

## 5. Reglas de GitHub

1. Utilizar nombres claros para archivos y carpetas.
2. Registrar cambios mediante commits descriptivos.
3. No subir archivos temporales o innecesarios.
4. Revisar el contenido antes de modificar o eliminar archivos.
5. Mantener una versión estable y un historial recuperable.
6. No eliminar el historial del proyecto para limpiar el repositorio.
7. Separar cambios experimentales de la línea base estable.

## 6. Autonomía de desarrollo

Los integrantes pueden analizar problemas, proponer mejoras, corregir errores, crear documentación y desarrollar sistemas dentro de la visión aprobada.

La autonomía no autoriza a eliminar funciones de Alpha 0.1.0, sobrescribir trabajo ajeno sin revisión ni introducir cambios destructivos sin respaldo.

## 7. Criterios de calidad

Un sistema solo se considera terminado cuando:

- Está implementado en los archivos del proyecto.
- Sus dependencias y compatibilidad están verificadas.
- Se ha probado en Minecraft Bedrock.
- No tiene errores conocidos sin documentar.
- Su documentación está actualizada.
- Las funciones existentes que puedan verse afectadas siguen funcionando.
