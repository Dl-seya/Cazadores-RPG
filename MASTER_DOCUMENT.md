# CAZADORES RPG — MASTER DOCUMENT

## 1. Visión del proyecto

Cazadores RPG es un addon RPG para Minecraft Bedrock Edition que convierte la supervivencia en una aventura de cazadores, exploración, misiones, combate y progresión.

## 2. Estado real del proyecto

**El proyecto ya tiene una versión funcional: Alpha 0.1.0.** El desarrollo no comienza desde cero.

Alpha 0.1.0 es la línea base funcional y debe preservarse. La reorganización del repositorio tiene que recuperar e integrar esa versión antes de ampliar su arquitectura o sustituir componentes.

### Funciones implementadas y probadas en Alpha 0.1.0

- NPC Haru y Genzo.
- Diálogo introductorio.
- Misión inicial para derrotar a 3 demonios.
- Aparición de demonios durante la noche.
- Detección y reconocimiento de la misión completada.
- Desbloqueo de las técnicas de Agua al completar la misión.

Estas funciones son existentes, no propuestas futuras. Cualquier cambio que las afecte requiere revisar su implementación y comprobar que continúan funcionando.

## 3. Objetivo de desarrollo

Ampliar la versión funcional hasta crear una experiencia RPG completa, con sistemas conectados y progresión desde cazador novato hasta rangos superiores.

## 4. Sistemas del proyecto

### Sistemas existentes en Alpha 0.1.0
- NPC Haru y Genzo.
- Diálogo introductorio.
- Misión inicial de los tres demonios.
- Aparición nocturna de demonios.
- Registro de finalización de misión.
- Desbloqueo de técnicas de Agua.

### Sistemas previstos para futuras fases
- Rangos de cazador.
- Niveles y experiencia.
- Misiones adicionales y cadenas de misiones.
- Combate ampliado.
- Más técnicas y habilidades.
- Nuevos enemigos y jefes.
- Armas y equipamiento.
- Recompensas y economía.
- NPC adicionales.
- Exploración y progresión avanzada.

La lista futura no debe confundirse con funciones ya implementadas.

## 5. Plataforma y criterios técnicos

- Plataforma objetivo: Minecraft Bedrock Edition.
- Mantener compatibilidad con la versión objetivo del juego y sus APIs.
- Separar Behavior Pack y Resource Pack cuando corresponda.
- Priorizar modularidad, estabilidad, rendimiento y facilidad de mantenimiento.
- Evitar dependencias innecesarias.

## 6. Equipo

- **Dl-seya** — Director General.
- **Dl-zoro** — Director Técnico.
- **Dl-joh** — Diseñador Principal de Sistemas.

## 7. Orden obligatorio de trabajo

1. Localizar y recuperar el código fuente de Alpha 0.1.0.
2. Integrarlo en GitHub sin perder su comportamiento funcional.
3. Revisar estructura, manifiestos, dependencias y compatibilidad.
4. Probar en Minecraft Bedrock las seis funciones existentes.
5. Corregir errores y documentar resultados.
6. Construir nuevos sistemas por módulos, sin romper la línea base.

## 8. Estado de integración en GitHub

La existencia de Alpha 0.1.0 está confirmada como antecedente funcional del proyecto. Sin embargo, la documentación por sí sola no demuestra que su código fuente ya esté integrado en este repositorio. Esa integración queda pendiente de localizar y verificar.

**Regla central:** nunca declarar que el proyecto está en Fase 0 ni que no existen sistemas implementados. La versión funcional Alpha 0.1.0 es el punto de partida.
