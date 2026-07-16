# Superficie de Ataque y Modelo de Confianza del Model Context Protocol (MCP)

**Un análisis de riesgo multidimensional con escenarios ilustrativos y un marco de mitigación**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21401863.svg)](https://doi.org/10.5281/zenodo.21401863)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Repositorio de publicación del reporte técnico. Contiene el documento final y los
metadatos de cita. El registro oficial y citable está en **Zenodo**:
<https://doi.org/10.5281/zenodo.21401863>

- **Autor:** René Valdés — ORCID [0009-0004-2431-8045](https://orcid.org/0009-0004-2431-8045) — Ciberlabs / DUOC UC
- **DOI:** [10.5281/zenodo.21401863](https://doi.org/10.5281/zenodo.21401863)
- **Licencia:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Idioma:** español (abstract bilingüe ES/EN)

## Resumen

El Model Context Protocol (MCP), introducido por Anthropic en noviembre de 2024, se
ha consolidado como el estándar de facto para conectar modelos de lenguaje de gran
escala (LLM) con herramientas y sistemas externos. Su adopción, sin embargo, ha
superado la madurez de sus controles de seguridad. Este reporte analiza el modelo de
confianza de MCP y su superficie de ataque; formaliza el problema de la *confianza
implícita por diseño*; aplica el marco de modelado de amenazas STRIDE a la topología
Cliente–Servidor–Recurso; evalúa el impacto en los planos estratégico, táctico y
operativo a partir de tres escenarios ilustrativos (agotamiento de cuota, ejecución
remota de comandos vía *prompt injection* indirecto y exfiltración de credenciales);
y propone un marco de mitigación de diez controles priorizados, alineado con OWASP
Top 10 for LLM Applications, NIST AI RMF, CIS Controls e ISO/IEC 27001:2022.

## Contenido

| Archivo | Descripción |
|---|---|
| [`reporte-tecnico-mcp.pdf`](reporte-tecnico-mcp.pdf) | Reporte técnico completo (20 pp., A4) |
| `CITATION.cff` | Metadatos de cita (GitHub muestra "Cite this repository") |
| `.zenodo.json` | Metadatos del depósito en Zenodo |
| `LICENSE` | Texto legal de la licencia CC BY 4.0 |

## Cómo citar

> Valdés, R. (2026). *Superficie de Ataque y Modelo de Confianza del Model Context
> Protocol (MCP): un análisis de riesgo multidimensional con escenarios ilustrativos
> y un marco de mitigación.* Zenodo. https://doi.org/10.5281/zenodo.21401863

```bibtex
@techreport{valdes_mcp_2026,
  author       = {Valdés, René},
  title        = {Superficie de Ataque y Modelo de Confianza del Model Context Protocol (MCP): un análisis de riesgo multidimensional con escenarios ilustrativos y un marco de mitigación},
  year         = {2026},
  institution  = {Ciberlabs},
  doi          = {10.5281/zenodo.21401863},
  url          = {https://doi.org/10.5281/zenodo.21401863}
}
```

## Nota de alcance

Los casos de estudio del reporte son **escenarios ilustrativos (sintéticos)**
construidos a partir de patrones documentados; las cifras de impacto son
estimaciones para análisis comparativo, no incidentes auditados individuales. El uso
de asistencia de IA y de fuentes abiertas se declara de forma explícita en el
documento (Sección 7.3).
