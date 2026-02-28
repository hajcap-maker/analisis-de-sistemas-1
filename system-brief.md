# System Brief – ParseaFácil

## Problema
Estudiantes de secundaria y primeros años universitarios tienen dificultades para analizar sintácticamente oraciones en español.

## Stakeholders
- Estudiantes
- Docentes
- Instituciones educativas
- Equipo de desarrollo

## Scope
- Ingreso de oración en español
- Identificación de sujeto y verbo
- Identificación básica de complementos
- Visualización estructural simple

## No-Scope
- Análisis semántico avanzado
- Soporte para otros idiomas
- Integración con LMS

## Diagrama de Contexto

```mermaid
graph TD
    Estudiante -->|Ingresa oración| ParseaFacil
    Docente -->|Utiliza herramienta| ParseaFacil
    ParseaFacil -->|Devuelve análisis| Estudiante
```
