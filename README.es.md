[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# geo-measurement-protocol

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE) ![Protocol version 1.0.0](https://img.shields.io/badge/protocol-v1.0.0-blue.svg)

`geo-measurement-protocol` es un protocolo abierto y reproducible para medir
si una marca o una URL es mencionada, recomendada, citada como fuente o
enlazada por las superficies de respuesta de IA: Google AI Mode, Google AI
Overviews, Gemini, Perplexity, ChatGPT y Claude. Define cómo escribir el
conjunto de prompts, cómo neutralizar la sesión, cuántas rondas ejecutar, qué
cuenta como cita, cómo tratar los rechazos y cómo calcular cada métrica, con
fórmulas explícitas. Es un protocolo de texto con plantillas de registro, no
un software, y no consulta ninguna IA por ti.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Protocolo abierto y reproducible para medir la mención, la recomendación y la cita de una marca o URL en las superficies de respuesta de IA (medición de Generative Engine Optimization) |
| Para quién es | Quien mide si una marca o URL aparece en las respuestas de IA, compara marcas o sigue el resultado a lo largo del tiempo |
| Problema que resuelve | Las respuestas de IA cambian entre ejecuciones, cuentas y versiones del modelo, así que una captura no prueba con qué frecuencia se recomienda una marca |
| Qué incluye | Diseño del conjunto de prompts, neutralización de la sesión, tres rondas por prompt y superficie, cuatro marcas de clasificación, tratamiento de los rechazos, fórmulas de las métricas con intervalos de Wilson, plantillas de registro |
| Dónde se ejecuta | Manual, es un protocolo de texto con plantillas y no consulta ninguna IA por ti |
| Idioma del contenido | Protocolo en inglés y en portugués de Brasil |
| Superficies relacionadas | Google AI Mode, Google AI Overviews, Gemini, Perplexity, ChatGPT, Claude |
| Limitaciones | Depende de una clasificación manual cuidadosa, y los resultados de una ubicación, idioma, configuración de cuenta o canal no se trasladan a otros |
| Licencia | CC BY 4.0 |
| Versión | 1.0.0 (versión del protocolo) |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué cubre el protocolo](#qué-cubre-el-protocolo)
- [Archivos](#archivos)
- [Cómo usarlo](#cómo-usarlo)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Cómo citar](#cómo-citar)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Las respuestas de las superficies de IA cambian entre ejecuciones, entre
cuentas y entre versiones del modelo. Una captura de pantalla de una
respuesta no prueba nada sobre la frecuencia con que se recomienda una marca.
Para comparar a lo largo del tiempo, o para comparar marcas, la medición
tiene que ser repetible: las mismas preguntas fijas, hechas en sesiones
limpias, varias veces por superficie, clasificadas con las mismas reglas y
registradas en el mismo formato. Este protocolo pone esas reglas por escrito
para que cualquiera pueda ejecutar la misma medición y llegar a un resultado
comparable.

## Qué cubre el protocolo

1. **Alcance, y lo que no mide.** No es una previsión de posicionamiento, ni
   prueba de causa, ni tráfico, ni una promesa de cita.
2. **Superficies y canales.** Seis ids de superficie y cómo registrar el
   canal (navegador, app, API), el modo, el estado de inicio de sesión y la
   búsqueda web.
3. **Diseño del conjunto de prompts.** La intención primero, ninguna marca en
   el prompt, variación de redacción, prompts fijos y versionados para series
   temporales.
4. **Neutralización de la sesión.** Sesión limpia, sin historial ni memoria,
   un preámbulo fijo y versionado, ubicación e idioma declarados.
5. **Rondas.** Tres rondas por prompt por superficie, dentro de una ventana
   de tiempo corta, con una regla de estabilidad de 2 de 3.
6. **Clasificación.** Cuatro indicadores independientes: mención,
   recomendación, cita como fuente y enlace, además de la posición y el
   motivo textual.
7. **Rechazos.** Un rechazo técnico es `n/d (refusal)` y sale del
   denominador; nunca se cuenta como "marca ausente".
8. **Métricas.** Tasa de presencia, tasa de recomendación, tasa de cita,
   tasa de enlace, share of voice, posición media, estabilidad, tasa de
   activación de AI Overviews e intervalos de Wilson, cada una con su
   fórmula.
9. **Amenazas a la validez, ética y versionado.**

## Archivos

| Archivo | Contenido |
|---|---|
| [PROTOCOL.md](PROTOCOL.md) | El protocolo completo, en inglés |
| [PROTOCOL.pt-BR.md](PROTOCOL.pt-BR.md) | El protocolo completo, en portugués de Brasil |
| [templates/rounds-template.csv](templates/rounds-template.csv) | Registro de rondas, una fila por marca por ronda, con filas de ejemplo ficticias |
| [templates/prompt-set-template.md](templates/prompt-set-template.md) | Plantilla para un conjunto de prompts versionado (inglés) |
| [templates/prompt-set-template.pt-BR.md](templates/prompt-set-template.pt-BR.md) | La misma plantilla en portugués de Brasil |
| [CITATION.cff](CITATION.cff) | Metadatos de citación |

Los nombres de las columnas del CSV son los mismos en ambos idiomas, así que
un único archivo sirve para los dos. Las seis primeras columnas (`data`,
`ia`, `prompt`, `marca`, `mencionada`, `posicao`) mantienen los nombres de
campo de
[citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger),
por eso están en portugués.

## Cómo usarlo

**1. Lee el protocolo** ([PROTOCOL.md](PROTOCOL.md)) una vez, de principio a
fin.

**2. Escribe el conjunto de prompts** con
[templates/prompt-set-template.md](templates/prompt-set-template.md):
prompts de decisión y prompts informativos, sin nombres de marca, cada uno
con un id estable. Declara el conjunto de marcas de comparación, las
superficies, la ubicación y el idioma antes de la primera ronda.

**3. Ejecuta una ola.** Tres rondas por prompt por superficie, cada una en
una sesión limpia nueva con el preámbulo de neutralización, todas dentro de
una ventana corta.

**4. Registra cada ronda** en
[templates/rounds-template.csv](templates/rounds-template.csv) y guarda el
texto bruto de cada respuesta.

**5. Calcula las métricas** con las fórmulas de la sección 9 del protocolo y
publícalas con la línea de informe de la sección 12 (versión del protocolo,
número de prompts, rondas válidas, rechazos, ventana, ubicación).

**6. Repite** con una cadencia fija y compara olas separadas por al menos 2 a
4 semanas, nunca rondas sueltas.

Si prefieres la línea de comandos a una hoja de cálculo, las mismas rondas se
pueden registrar con
[citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger)
(del autor). La sección 9 del protocolo explica cómo sus números se
corresponden con las métricas definidas aquí.

## Preguntas frecuentes

**¿Este protocolo garantiza que una IA citará mi marca?**
No. Mide lo que las superficies respondieron en fechas determinadas, en
condiciones declaradas. No controla, predice ni garantiza ninguna respuesta.

**¿Por qué tres rondas y no una?**
Porque la misma pregunta recibe respuestas distintas en la misma superficie.
Una ejecución es una anécdota. Tres es el menor número impar que permite una
lectura por mayoría (estable cuando el resultado se repite en al menos 2 de
3 rondas).

**¿Por qué un rechazo queda fuera del denominador?**
Un rechazo no dice nada sobre si la marca habría sido nombrada. Contarlo
como ausencia bajaría la tasa de la marca por un motivo ajeno a la marca.

**¿Puedo automatizar las rondas?**
Solo con APIs oficiales o herramientas que las plataformas permitan, según
sus términos, y sin eludir inicios de sesión, límites de uso ni CAPTCHAs.
Las respuestas de la API difieren de la interfaz de consumo, así que
mantenlas en una serie aparte.

**¿El share of voice es lo mismo que la tasa de presencia?**
No. La tasa de presencia es la fracción de rondas válidas en las que aparece
una marca. El share of voice es la fracción de la marca en todas las
menciones de marcas del conjunto de comparación, por lo que cambia cuando
añades o quitas una marca.

## Limitaciones

El protocolo depende de una lectura y una clasificación manuales cuidadosas.
No puede eliminar la varianza de los modelos, solo hacerla visible. Los
conjuntos de prompts pequeños dan intervalos amplios. Los resultados
obtenidos en una ubicación, idioma, configuración de cuenta o canal no se
trasladan a otros. Las superficies cambian sus interfaces y funciones, y una
versión futura del protocolo puede necesitar reglas nuevas para ellas.

## Metodología

El protocolo surge de la rutina de medición usada internamente desde 2026 en
[lucasferrazseo.com](https://lucasferrazseo.com) para medir la cita y la
recomendación por IA, generalizada aquí para uso público, sin datos de
clientes, sin mediciones internas y sin reglas específicas de un sitio.

## Cómo citar

Usa los metadatos de [CITATION.cff](CITATION.cff), o:

> Ferraz, L. (2026). *GEO Measurement Protocol* (Version 1.0.0). https://github.com/LucasFerrazSEO/geo-measurement-protocol

Cita siempre la versión del protocolo usada en tu medición.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é Método Rodada de Citação?](https://lucasferrazseo.com/glossario/metodo-rodada-de-citacao/) (entrada del glosario de Lucas Ferraz SEO): el método de GEO que mide en rondas si la IA cita a una empresa, y sus etapas.
- [Protocolo de medição de IA com versão e changelog](https://lucasferraz.com/blog/protocolo-de-medicao-com-versao/) (artículo en lucasferraz.com): qué rompe la comparación de la visibilidad en IA a lo largo del tiempo y qué versionar para evitarlo.
- [Vocabulário de medição de citação por IA](https://lucasferraz.com/vocabulario-de-medicao/) (página en lucasferraz.com): los términos para medir la citación y la recomendación por IA, cada uno con fórmula o criterio.
- [Como desenhar prompts para medir visibilidade em IA](https://lucasferraz.com/blog/prompts-para-medir-visibilidade-em-ia/) (artículo en lucasferraz.com): intención, variantes, neutralización de cuenta y memoria, ubicación y tamaño de la muestra en un conjunto de prompts.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rondas de citación en IA y calcula el share of voice por marca.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Informe de GA4 con sesiones y conversiones que llegan desde asistentes de IA, por la fuente real.
- [awesome-generative-engine-optimization](https://github.com/LucasFerrazSEO/awesome-generative-engine-optimization): Lista curada y verificada de fuentes primarias sobre Generative Engine Optimization.
- [llm-api-python](https://github.com/LucasFerrazSEO/llm-api-python): Scripts de Python listos para enviar un prompt a 13 API de IA y recibir la respuesta.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).

## Cómo contribuir

Las sugerencias, correcciones y relatos de cómo funcionó el protocolo en tus
mediciones son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/geo-measurement-protocol/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

Texto y plantillas bajo Creative Commons Attribution 4.0 International (CC BY 4.0). Consulta [LICENSE](LICENSE).
