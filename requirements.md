# Requirements – ParseaFácil

## Link al Tablero
(Agregar aquí el link real a Jira / Trello / GitHub Projects)

## Historias de Usuario

1. Analizar oración básica – Must
2. Identificar sujeto – Must
3. Identificar verbo principal – Must
4. Mostrar árbol sintáctico – Should
5. Resaltar categorías gramaticales – Should
6. Historial de análisis – Could
7. Exportar análisis en PDF – Could
8. Soporte para oraciones compuestas – Won’t (por ahora)

## Criterios Given/When/Then (Must)

### Historia: Analizar oración básica
Given que el usuario ingresa una oración válida
When presiona “Analizar”
Then el sistema muestra sujeto y verbo identificados

Given que el usuario ingresa una oración vacía
When presiona “Analizar”
Then el sistema muestra mensaje de error

### Historia: Identificar sujeto
Given una oración con sujeto explícito
When se procesa el análisis
Then el sujeto se resalta en pantalla

Given una oración sin sujeto explícito
When se analiza
Then el sistema indica “Sujeto tácito”

## MVP Rationale
El MVP se enfoca en las funcionalidades mínimas necesarias para validar la solución: análisis básico de oración, identificación de sujeto y verbo. Estas funciones permiten comprobar el valor educativo del sistema antes de invertir en visualizaciones avanzadas o exportaciones.
