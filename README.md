# Plantilla de Repositorio de Demostración — Lenguaje de Programación 3

> Repositorio modelo para mostrar a los estudiantes el **resultado esperado** de una entrega académica profesional.

## 1. Datos generales
- **Asignatura:** Lenguaje de Programación 3
- **Modalidad:** Individual o por equipos
- **Formato documental:** Markdown
- **Tipo de proyecto:** Aplicación libre seleccionada por el estudiante
- **Objetivo formativo:** Diseñar, documentar y construir una aplicación usando buenas prácticas de análisis, arquitectura, desarrollo, pruebas y trabajo asistido con IA mediante **Rules** y **Agents**.

## 2. Propósito de esta plantilla
Esta plantilla sirve como referencia oficial para que el estudiante:
1. organice el código y la documentación en un solo repositorio;
2. mantenga trazabilidad entre problema, solución y evidencias;
3. documente su aplicación con criterio técnico y funcional;
4. prepare el terreno para construir y usar **Rules**, **Agents** y **Prompts**.

## 3. Estructura recomendada

```text
.
├── README.md
├── .gitignore
├── src/
│   ├── frontend/
│   ├── backend/
│   └── shared/
├── docs/
│   ├── 00-index.md
│   ├── 01-planteamiento-del-proyecto.md
│   ├── 02-objetivos-y-alcance.md
│   ├── 03-requerimientos-funcionales.md
│   ├── 04-requerimientos-no-funcionales.md
│   ├── 05-casos-de-uso.md
│   ├── 06-reglas-de-negocio.md
│   ├── 07-arquitectura-general.md
│   ├── 08-diseno-frontend.md
│   ├── 09-diseno-backend.md
│   ├── 10-modelo-de-datos.md
│   ├── 11-api-e-interfaces.md
│   ├── 12-plan-de-pruebas.md
│   ├── 13-manual-tecnico.md
│   ├── 14-manual-de-usuario.md
│   ├── 15-bitacora-de-avances.md
│   ├── 16-entrega-final-y-checklist.md
│   ├── 17-guia-de-uso-de-rules-y-agents.md
│   └── assets/
│       ├── diagramas/
│       ├── mockups/
│       └── imagenes/
├── ai/
│   ├── README.md
│   ├── rules/
│   │   ├── reglas-de-documentacion.md
│   │   ├── reglas-de-codigo.md
│   │   ├── reglas-de-arquitectura.md
│   │   └── reglas-de-pruebas.md
│   ├── agents/
│   │   ├── agent-arquitecto.md
│   │   ├── agent-frontend.md
│   │   ├── agent-backend.md
│   │   ├── agent-qa.md
│   │   └── agent-documentador.md
│   └── prompts/
│       ├── prompt-requerimientos.md
│       ├── prompt-casos-de-uso.md
│       ├── prompt-pruebas.md
│       └── prompt-debugging.md
├── deliverables/
│   ├── evidencia/
│   └── release-notes/
├── INSTRUCCIONES_PARA_EL_DOCENTE.md
└── .github/
    └── pull_request_template.md
```

## 4. Cómo usar esta plantilla
1. Reemplaza los textos de ejemplo por el contenido de tu proyecto.
2. Mantén el `README.md` como portada ejecutiva.
3. Usa `docs/00-index.md` como índice navegable.
4. Coloca diagramas, mockups e imágenes en `docs/assets/`.
5. Usa la carpeta `ai/` para definir reglas y agentes reutilizables.
6. Registra tus avances en `docs/15-bitacora-de-avances.md`.
7. Crea una versión final etiquetada en GitHub para la entrega.

## 5. Reglas mínimas de calidad
- La documentación debe coincidir con lo implementado.
- No debe haber secciones vacías al momento de la entrega final.
- Todo diagrama debe tener título y fecha.
- Toda API usada o creada debe estar descrita.
- Todo requerimiento importante debe tener al menos una evidencia de prueba.
- La carpeta `ai/` debe reflejar cómo se pensó el uso de IA en el proyecto.

## 6. Resultado esperado
Una entrega madura, ordenada y defendible, donde el profesor pueda revisar:
- el problema planteado,
- el análisis funcional,
- el diseño técnico,
- el modelo de datos,
- la implementación,
- las pruebas,
- la bitácora de avance,
- y la estrategia de uso de **Rules** y **Agents**.

## 7. Sugerencia de entrega
La entrega oficial debe realizarse mediante:
- **Repositorio GitHub**
- **Carpeta `docs/` obligatoria**
- **Carpeta `ai/` incluida**
- **README principal completo**
- **Release final o tag de entrega**
- **Opcional:** ZIP de respaldo
