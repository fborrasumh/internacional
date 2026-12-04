# Internacional

Sistema de aprendizaje de Economía Internacional (UMH 2169). Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/internacional/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24803399.svg)](https://doi.org/10.5281/zenodo.24803399)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Diagnóstico inicial**: 10 preguntas (2 por resultado de aprendizaje) para decidir por dónde empezar.
- **Práctica adaptativa**: el código elige cada pregunta (repasos espaciados tipo Leitner, RA con menor dominio, intercalado y tema que se ve en clase) y explica el motivo. Modelo de dominio tipo Rasch/Elo con olvido.
- **Simulacro del test**: 20 preguntas (4 por RA) con la regla de la guía (−0,33 por fallo, en blanco = 0), nota sobre 8 y análisis de estrategia según la seguridad declarada (valor esperado y nota contrafactual).
- **Plan de internacionalización (RA05)**: 7 secciones; el código cuenta palabras, detecta conceptos, el Incoterm, FOB/CIF con contenedor, DAFO incompleto y cifras sin fuente. Comentario opcional de la IA por sección, con citas verificadas, sin nota. Exporta a Word.
- **Laboratorio**: balanza de pagos (anotar operaciones, calcular saldos, diagnosticar 3 países ficticios), arancel y cuota (gráfico interactivo y retos con diagnóstico por recálculo), trilema monetario e Incoterms 2020 (11 reglas y 5 casos).
- **Profesorado**: alineación de la guía (con versión medible de cada RA), hallazgos del análisis de la guía, analítica de ítems a partir de ficheros anónimos y exportación a Moodle GIFT/XML (con −33,3 %) y Word.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador. No hace falta servidor.

## Privacidad

Todo (respuestas, progreso, plan, clave) se guarda en el navegador (IndexedDB/localStorage). Solo si el estudiante pide comentario sobre su plan, el texto sale hacia su proveedor de IA, con correos, DNI y teléfonos enmascarados y tras un aviso previo con muestra. El fichero para el profesorado es voluntario, seudónimo y sin textos.

## Límites

- El banco de 66 ítems es un **borrador** redactado a partir de la guía: debe revisarlo el profesorado antes de usarlo para evaluar.
- El dominio estimado es una orientación, no una nota. La app no produce evidencia publicable por sí sola (hace falta comité de ética, consentimiento y RGPD).
- El comentario de la IA puede equivocarse; no pone nota ni escribe el plan. Probado con IA simulada, no con una clave real.
- La parte de prácticas (20 %) no se simula.

## Adoptarla en otra asignatura o universidad

Cambia `src/curriculum.js` (RA literales, unidades, evaluación, ítems, secciones del plan) y vuelve a montar con `python3 build.py`.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), María José López Sánchez (Universidad Miguel Hernández de Elche; responsable de la asignatura), Luis Francisco Brotons Muro (Universidad Miguel Hernández de Elche) y Javier Riera Andrés (Universidad Miguel Hernández de Elche).

Basada en la Guía Docente 2026-2027 de la asignatura 2169 Economía Internacional, cuyo profesorado es María José López Sánchez (responsable), Luis Francisco Brotons Muro y Javier Riera Andrés.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. y López Sánchez, M. y Brotons Muro, L. y Riera Andrés, J. (2026). *Internacional* (v1.0.1) [Software]. DOI: [10.5281/zenodo.24803399](https://doi.org/10.5281/zenodo.24803399)

## Licencia

MIT. Véase [LICENSE](LICENSE).
