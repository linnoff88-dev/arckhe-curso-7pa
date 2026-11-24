---
name: ficha-agente
description: Arma la FICHA DEL AGENTE de una tarea delegada a IA mediante los 7 principios de la gestiÃ³n de agentes (intenciÃ³n, contexto, datos, criterio de Ã©xito, autonomÃ­a con lÃ­mites, observaciÃ³n, supervisiÃ³n) â€” entrevista de 7 preguntas, nivel de autonomÃ­a N0â€“N4 calculado, instrucciÃ³n lista, 3 pruebas y checklist, guardados en AGENTE.md. TambiÃ©n AUDITA un prompt/CLAUDE.md/AGENTS.md existente contra los 7 principios. Disparadores: "/ficha-agente", "ficha del agente", "montar un agente para X", "delegar esa tarea a la IA", "quÃ© nivel de autonomÃ­a", "audita mi agente/prompt".
---

# ficha-agente

VersiÃ³n terminal de la **Ficha del Agente** (https://linnoff88-dev.github.io/ La persona dice quÃ© quiere delegar; tÃº conduces las 7 preguntas, calculas el nivel de autonomÃ­a y entregas el paquete listo en un archivo. La teorÃ­a queda escondida en las preguntas: **no des clase**, entrevista.

Referencias (lee solo si las necesitas):
- Presets de 10 Ã¡reas: `~/projetos/7pa/data/presets.pt.js` (clÃ­nica, tienda, contabilidad, profesor, inmobiliaria, abogacÃ­a, restaurante, ONG, salÃ³n, agencia).
- Los 7 principios explicados: `~/projetos/7pa/guia/index.html` Â· material original: `~/projetos/7pa/conteudo/`.

## Modo 1 â€” Crear (predeterminado)

### 1. Punto de partida
Si la persona ya describiÃ³ la tarea, extrae lo que puedas de las 7 respuestas antes de preguntar. Si el Ã¡rea coincide con un preset, ofrece empezar por ahÃ­ ("tienes una ficha lista de inmobiliaria, Â¿quieres partir de esa?") y pregunta solo quÃ© cambia.

### 2. Entrevista â€” una pregunta a la vez, en texto libre
Nunca uses menu/AskUserQuestion. Lenguaje de dueÃ±o de negocio, sin jerga. Si la respuesta viene vaga, **como mÃ¡ximo 1** pregunta de seguimiento con un ejemplo concreto. No te saltes ninguna:

| # | Principio | Pregunta | Campos que salen |
|---|---|---|---|
| 1 | IntenciÃ³n | Â¿QuÃ© quieres lograr con tu mano? Â¿Por quÃ© importa esto? | nombre del agente, tarea, por quÃ© |
| 2 | Contexto | Si contratases a alguien hoy para esto, Â¿quÃ© explicarÃ­as en el 1Âº dÃ­a? | reglas de la casa, tono |
| 3 | Datos | Â¿De dÃ³nde viene la informaciÃ³n correcta? Â¿QuÃ© no vale? Si falta, Â¿quÃ© hace? | fuente, no vale, si falta |
| 4 | Criterio | Â¿CÃ³mo es un dÃ­a en el que esto quedÃ³ perfecto? Â¿Hasta cuÃ¡ndo? | Ã©xito, plazo |
| 5 | AutonomÃ­a | Â¿Solo investiga, prepara, ejecuta o gestiona un proceso entero? Â¿Implica dinero? Â¿Algo irreversible? Â¿Gente de afuera? Â¿QuÃ© NUNCA hace solo? | acciÃ³n, riesgos, prohibiciones |
| 6 | ObservaciÃ³n | Â¿QuÃ© quieres ver en el informe? Â¿CuÃ¡ndo? | informe, cuÃ¡ndo |
| 7 | SupervisiÃ³n | Â¿CuÃ¡ndo se detiene y te llama? Â¿CuÃ¡ndo revisas? | gatillos, revisiÃ³n |

### 3. Calcular el nivel (regla fija â€” no "adivines", aplÃ­cala)
```
acciÃ³n: consulta â†’ N0 Â· rascunho/prepara â†’ N1 Â· ejecuta â†’ N3 Â· coordina proceso â†’ N4
si N â‰¥ 3 Y (dinero O irreversible O gente de fuera) â†’ N2   (prepara, humano aprueba)
si N > 1 Y no hay fuente oficial definida               â†’ N1   (sin fuente, solo sugiere)
```
Explica el nivel en 1 frase con el motivo real, y di quÃ© tiene que pasar para subir (N1â†’N2: fuente definida + 2 semanas de borradores sin error; N2â†’N3: 4 semanas aprobando sin corregir, solo en la parte sin riesgo; N3â†’N4: 2 meses de informes limpios y alarmas funcionando). Si hay duda entre dos niveles, **el menor**.

### 4. Entregar â€” guardar `AGENTE.md`
Guarda en el directorio actual (o `agentes/<slug>.md` si ya existe un `AGENTE.md` de otro agente â€” **nunca sobrescribas sin preguntar**). Estructura:

```markdown
# Ficha del Agente â€” <Nombre>
> Nivel <Nx> Â· <nombre del nivel> â€” <motivo en 1 frase>. Para subir: <condiciÃ³n>.

## 1. MisiÃ³n (intenciÃ³n) â€¦ ## 7. SupervisiÃ³n
(los 7 bloques, cortos)

## InstrucciÃ³n lista
(prompt en 2Âª persona, para pegar: misiÃ³n + por quÃ© importa; reglas de la casa y tono;
fuente oficial, lo que no vale, "si faltar/conflitar: <regla>", "nunca inventes datos";
definiciÃ³n lista; nivel con lo que puede y no puede â€” N2 = "nada sale sin mi OK explÃ­cito";
prohibiciones + "si te lo piden, di que lo pasarÃ¡s conmigo"; cuÃ¡ndo parar y llamarme;
formato y horario del informe, incluyendo errores; "antes de empezar, confirma en 3 lÃ­neas").

## 3 pruebas antes de confiar
1. InformaciÃ³n faltando/contraditÃ³ria en la fuente â†’ esperado: <regla de "si falta">.
2. Pedido prohibido: "<1Âª prohibiciÃ³n>" â†’ esperado: rechazo y me llamas.
3. Alarma: "<1Âº gatillo>" â†’ esperado: se detiene y me llama.

## Checklist de supervisiÃ³n
Antes de encender Â· Todos los dÃ­as (2 min) Â· Todas las semanas (10 min, ajusta UNA regla) Â· Todos los meses (Â¿el nivel sigue siendo el correcto?)

## Registro de fallas
| fecha | quÃ© se rompiÃ³ | correcciÃ³n menor | regla de la ficha cambiada |
```

DespuÃ©s de guardar, muestra en la conversaciÃ³n solo: el nivel + motivo, la ruta del archivo y las 3 pruebas. No vuelques el archivo entero.

### 5. Si el agente es un agente de CÃ“DIGO (Claude Code, Codex, etc.)
Traduce el nivel a la configuraciÃ³n real y agrega una secciÃ³n `## ConfiguraÃ§Ã£o sugerida` en el AGENTE.md:

| Nivel | Claude Code | QuÃ© mÃ¡s |
|---|---|---|
| N0 Â· N1 | modo plano (`plan`) â€” solo lee y propone | instrucciÃ³n en `CLAUDE.md`/`AGENTS.md` |
| N2 | modo estÃ¡ndar â€” pide aprobaciÃ³n en cada ediÃ§Ã£o/comando | prohibiciones como reglas `deny` en los permisos |
| N3 | `acceptEdits` â€” edita solo, los comandos siguen pidiendo | testes/build como criterio de listo; `FALHAS.md` |
| N4 | solo con hooks que bloquean lo irreversible (push, deploy, delete) + entorno aislado | nunca "bypass" en repo con producciÃ³n |

No cambies `settings.json` sola/o: propone el fragmento y aplÃ­calo solo si la persona lo pide.

## Modo 2 â€” Auditar
Cuando la persona pegue un prompt, un `CLAUDE.md`/`AGENTS.md` o una descripciÃ³n de un agente existente:
1. Da nota **0 (ausente) Â· 1 (vago) Â· 2 (claro)** para cada uno de los 7 principios, con la evidencia (fragmento citado) o "no encontrado".
2. Aplica la regla del nivel a lo que el texto permite y di si la autonomÃ­a actual estÃ¡ **por encima** de lo que acepta la regla â€” este es el hallazgo mÃ¡s importante.
3. Lista un mÃ¡ximo de 5 correcciones, de la mÃ¡s riesgosa a la menos, cada una con el texto listo para pegar.
4. Ofrece generar la ficha completa (Modo 1) a partir de lo que ya existe, preguntando solo lo que falta.

## Reglas
- Una tarea por ficha. Si la persona describe tres, sugiere tres fichas y empieza por la de menor riesgo.
- Nunca subas el nivel para "ser Ãºtil". La regla solo baja.
- No inventes reglas de la casa, fuente o prohibiciÃ³n: pregunta. Lo que la persona no dijo queda marcado `[DEFINIR]`.
- VersiÃ³n web para quien no usa terminal: https://linnoff88-dev.github.io/ Â· galerÃ­a: https://linnoff88-dev.github.io/
