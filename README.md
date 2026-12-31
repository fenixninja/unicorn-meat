# 🦄 Unicorn Meat

**Estudio de vídeo agéntico de Fénix. Trabajo 8h. Mi agente, 24h.**

> La parte de magia la pone el unicornio; el resto es ingeniería.

## Qué es

- App para crear vídeos: ideas, guiones, material, edición, carruseles, trial reels, respuestas, calendario y números.
- Editor en navegador: máscara de persona con texto detrás, Whisper tiny (transcripción y subtítulos con tiempos), cortes de silencio, 10 efectos profesionales, capturas y exportación.
- Robot unicornio metálico con gafas ámbar, siempre con la voz original de Fénix.

## Open Agentic Web

Siguiendo la spec MVP 0.3 de [cognizant-ai-labs/agentic-web](https://github.com/cognizant-ai-labs/agentic-web) y [worldwideagenticweb.org](https://worldwideagenticweb.org):

1. **Descubrible** — un agente encuentra qué ofrece: `agent-manifest.json`.
2. **Legible por máquina** — datos estructurados, no solo pantalla.
3. **Accionable** — herramientas declaradas con esquemas JSON.
4. **Seguro** — permisos, aprobación humana y registro. Nada se publica ni se envía sin el sí de Fénix.

Red portable `unicorn-meat`: director → guionista, editor, estratega, social. Ver `links.json`.

Conformidad parcial, sin humo: falta hosting público HTTPS+CORS y runtime nsDeploy/BYOK; los archivos quedan listos para fenix.ninja.

## Herramientas (13 acciones declaradas)

| # | Herramienta | Qué hace | Cómo usarla |
|---|---|---|---|
| 1 | `obtenerManifiestoAgente` | Manifiesto + red + catálogo | Léelo primero |
| 2 | `validarRedAgente` | Valida la red, falla cerrado | Antes de actuar |
| 3 | `listarEfectos` | Los 10 efectos profesionales | Elige por nombre |
| 4 | `guardarPlanEdicion` | Guarda plan fijo: transcripción, subtítulos, cortes, efectos, fotogramas | Tras analizar el bruto |
| 5 | `leerPlanesEdicion` | Lee planes guardados | Aplica exactamente lo mismo |
| 6 | `guardarCaptura` | Guarda fotograma JPEG | Para revisar encuadre |
| 7 | `leerCapturas` | Lee capturas guardadas | Verifica antes de entregar |
| 8 | `proponerEdicion` | Propuesta de edición | Queda «esperando tu sí» |
| 9 | `generate:ideas` | 5 ideas de vídeo | Tema opcional |
| 10 | `generate:guion` | Guion en voz de Fénix | Tema obligatorio |
| 11 | `generate:ganchos` | Ganchos / trial reels | Tema obligatorio |
| 12 | `generate:carrusel` | Carrusel de diapositivas | Tema obligatorio |
| 13 | `generate:respuesta` | Borrador de respuesta social | Nunca enviar sin aprobación |

## Instrucciones para cualquier IA que entre

1. Lee este README y `agent-manifest.json` antes de actuar.
2. Valida la red. Si falla, para.
3. Lee el plan de edición guardado y aplícalo tal cual: mismo resultado en cada interacción, no reinventes.
4. Transcribe con ASR, toma capturas y verifica fotogramas antes de entregar.
5. Efectos profesionales, nunca textos infantiles sobre la imagen.
6. Robot unicornio: elimina a Fénix, su ropa y subtítulos; pon robot metálico Hollywood con gafas ámbar; voz siempre la original de Fénix.
7. **Aprobación:** nada se publica, se envía ni se borra sin el sí explícito de Fénix sobre el texto/resultado exacto.
8. Sin secretos en el repo. Sin cifras inventadas. Español claro, en listado.

## Archivos

- `agent-manifest.json` — manifiesto legible por agentes
- `links.json` — red portable unicorn-meat
- `README.md` — este archivo
