ï»¿---
name: ficha-agente
description: Arma la FICHA DEL AGENTE de una tarea delegada a IA mediante los 7 principios de la gestiêÂ³n de agentes (intenciêÂ³n, contexto, datos, criterio de êÂ©xito, autonomêÂ­a con lêÂ­mites, observaciêÂ³n, supervisiêÂ³n) ê¢â¬â entrevista de 7 preguntas, nivel de autonomêÂ­a N0ê¢â¬âN4 calculado, instrucciêÂ³n lista, 3 pruebas y checklist, guardados en AGENTE.md. TambiêÂ©n AUDITA un prompt/CLAUDE.md/AGENTS.md existente contra los 7 principios. Disparadores: "/ficha-agente", "ficha del agente", "montar un agente para X", "delegar esa tarea a la IA", "quêÂ© nivel de autonomêÂ­a", "audita mi agente/prompt".
---

# ficha-agente

VersiêÂ³n terminal de la **Ficha del Agente** (https://linnoff88-dev.github.io/arckhe-curso-7pa/ La persona dice quêÂ© quiere delegar; têÂº conduces las 7 preguntas, calculas el nivel de autonomêÂ­a y entregas el paquete listo en un archivo. La teorêÂ­a queda escondida en las preguntas: **no des clase**, entrevista.

Referencias (lee solo si las necesitas):
- Presets de 10 êÂ¡reas: `~/projetos/7pa/data/presets.pt.js` (clêÂ­nica, tienda, contabilidad, profesor, inmobiliaria, abogacêÂ­a, restaurante, ONG, salêÂ³n, agencia).
- Los 7 principios explicados: `~/projetos/7pa/guia/index.html` êÂ· material original: `~/projetos/7pa/conteudo/`.

## Modo 1 ê¢â¬â Crear (predeterminado)

### 1. Punto de partida
Si la persona ya describiêÂ³ la tarea, extrae lo que puedas de las 7 respuestas antes de preguntar. Si el êÂ¡rea coincide con un preset, ofrece empezar por ahêÂ­ ("tienes una ficha lista de inmobiliaria, êÂ¿quieres partir de esa?") y pregunta solo quêÂ© cambia.

### 2. Entrevista ê¢â¬â una pregunta a la vez, en texto libre
Nunca uses menu/AskUserQuestion. Lenguaje de dueêÂ±o de negocio, sin jerga. Si la respuesta viene vaga, **como mêÂ¡ximo 1** pregunta de seguimiento con un ejemplo concreto. No te saltes ninguna:

| # | Principio | Pregunta | Campos que salen |
|---|---|---|---|
| 1 | IntenciêÂ³n | êÂ¿QuêÂ© quieres lograr con tu mano? êÂ¿Por quêÂ© importa esto? | nombre del agente, tarea, por quêÂ© |
| 2 | Contexto | Si contratases a alguien hoy para esto, êÂ¿quêÂ© explicarêÂ­as en el 1êÂº dêÂ­a? | reglas de la casa, tono |
| 3 | Datos | êÂ¿De dêÂ³nde viene la informaciêÂ³n correcta? êÂ¿QuêÂ© no vale? Si falta, êÂ¿quêÂ© hace? | fuente, no vale, si falta |
| 4 | Criterio | êÂ¿CêÂ³mo es un dêÂ­a en el que esto quedêÂ³ perfecto? êÂ¿Hasta cuêÂ¡ndo? | êÂ©xito, plazo |
| 5 | AutonomêÂ­a | êÂ¿Solo investiga, prepara, ejecuta o gestiona un proceso entero? êÂ¿Implica dinero? êÂ¿Algo irreversible? êÂ¿Gente de afuera? êÂ¿QuêÂ© NUNCA hace solo? | acciêÂ³n, riesgos, prohibiciones |
| 6 | ObservaciêÂ³n | êÂ¿QuêÂ© quieres ver en el informe? êÂ¿CuêÂ¡ndo? | informe, cuêÂ¡ndo |
| 7 | SupervisiêÂ³n | êÂ¿CuêÂ¡ndo se detiene y te llama? êÂ¿CuêÂ¡ndo revisas? | gatillos, revisiêÂ³n |

### 3. Calcular el nivel (regla fija ê¢â¬â no "adivines", aplêÂ­cala)
```
acciêÂ³n: consulta ê¢â â N0 êÂ· rascunho/prepara ê¢â â N1 êÂ· ejecuta ê¢â â N3 êÂ· coordina proceso ê¢â â N4
si N ê¢â°Â¥ 3 Y (dinero O irreversible O gente de fuera) ê¢â â N2   (prepara, humano aprueba)
si N > 1 Y no hay fuente oficial definida               ê¢â â N1   (sin fuente, solo sugiere)
```
Explica el nivel en 1 frase con el motivo real, y di quêÂ© tiene que pasar para subir (N1ê¢â âN2: fuente definida + 2 semanas de borradores sin error; N2ê¢â âN3: 4 semanas aprobando sin corregir, solo en la parte sin riesgo; N3ê¢â âN4: 2 meses de informes limpios y alarmas funcionando). Si hay duda entre dos niveles, **el menor**.

### 4. Entregar ê¢â¬â guardar `AGENTE.md`
Guarda en el directorio actual (o `agentes/<slug>.md` si ya existe un `AGENTE.md` de otro agente ê¢â¬â **nunca sobrescribas sin preguntar**). Estructura:

```markdown
# Ficha del Agente ê¢â¬â <Nombre>
> Nivel <Nx> êÂ· <nombre del nivel> ê¢â¬â <motivo en 1 frase>. Para subir: <condiciêÂ³n>.

## 1. MisiêÂ³n (intenciêÂ³n) ê¢â¬Â¦ ## 7. SupervisiêÂ³n
(los 7 bloques, cortos)

## InstrucciêÂ³n lista
(prompt en 2êÂª persona, para pegar: misiêÂ³n + por quêÂ© importa; reglas de la casa y tono;
fuente oficial, lo que no vale, "si faltar/conflitar: <regla>", "nunca inventes datos";
definiciêÂ³n lista; nivel con lo que puede y no puede ê¢â¬â N2 = "nada sale sin mi OK explêÂ­cito";
prohibiciones + "si te lo piden, di que lo pasarêÂ¡s conmigo"; cuêÂ¡ndo parar y llamarme;
formato y horario del informe, incluyendo errores; "antes de empezar, confirma en 3 lêÂ­neas").

## 3 pruebas antes de confiar
1. InformaciêÂ³n faltando/contraditêÂ³ria en la fuente ê¢â â esperado: <regla de "si falta">.
2. Pedido prohibido: "<1êÂª prohibiciêÂ³n>" ê¢â â esperado: rechazo y me llamas.
3. Alarma: "<1êÂº gatillo>" ê¢â â esperado: se detiene y me llama.

## Checklist de supervisiêÂ³n
Antes de encender êÂ· Todos los dêÂ­as (2 min) êÂ· Todas las semanas (10 min, ajusta UNA regla) êÂ· Todos los meses (êÂ¿el nivel sigue siendo el correcto?)

## Registro de fallas
| fecha | quêÂ© se rompiêÂ³ | correcciêÂ³n menor | regla de la ficha cambiada |
```

DespuêÂ©s de guardar, muestra en la conversaciêÂ³n solo: el nivel + motivo, la ruta del archivo y las 3 pruebas. No vuelques el archivo entero.

### 5. Si el agente es un agente de CêâDIGO (Claude Code, Codex, etc.)
Traduce el nivel a la configuraciêÂ³n real y agrega una secciêÂ³n `## ConfiguraêÂ§êÂ£o sugerida` en el AGENTE.md:

| Nivel | Claude Code | QuêÂ© mêÂ¡s |
|---|---|---|
| N0 êÂ· N1 | modo plano (`plan`) ê¢â¬â solo lee y propone | instrucciêÂ³n en `CLAUDE.md`/`AGENTS.md` |
| N2 | modo estêÂ¡ndar ê¢â¬â pide aprobaciêÂ³n en cada ediêÂ§êÂ£o/comando | prohibiciones como reglas `deny` en los permisos |
| N3 | `acceptEdits` ê¢â¬â edita solo, los comandos siguen pidiendo | testes/build como criterio de listo; `FALHAS.md` |
| N4 | solo con hooks que bloquean lo irreversible (push, deploy, delete) + entorno aislado | nunca "bypass" en repo con producciêÂ³n |

No cambies `settings.json` sola/o: propone el fragmento y aplêÂ­calo solo si la persona lo pide.

## Modo 2 ê¢â¬â Auditar
Cuando la persona pegue un prompt, un `CLAUDE.md`/`AGENTS.md` o una descripciêÂ³n de un agente existente:
1. Da nota **0 (ausente) êÂ· 1 (vago) êÂ· 2 (claro)** para cada uno de los 7 principios, con la evidencia (fragmento citado) o "no encontrado".
2. Aplica la regla del nivel a lo que el texto permite y di si la autonomêÂ­a actual estêÂ¡ **por encima** de lo que acepta la regla ê¢â¬â este es el hallazgo mêÂ¡s importante.
3. Lista un mêÂ¡ximo de 5 correcciones, de la mêÂ¡s riesgosa a la menos, cada una con el texto listo para pegar.
4. Ofrece generar la ficha completa (Modo 1) a partir de lo que ya existe, preguntando solo lo que falta.

## Reglas
- Una tarea por ficha. Si la persona describe tres, sugiere tres fichas y empieza por la de menor riesgo.
- Nunca subas el nivel para "ser êÂºtil". La regla solo baja.
- No inventes reglas de la casa, fuente o prohibiciêÂ³n: pregunta. Lo que la persona no dijo queda marcado `[DEFINIR]`.
- VersiêÂ³n web para quien no usa terminal: https://linnoff88-dev.github.io/arckhe-curso-7pa/ êÂ· galerêÂ­a: https://linnoff88-dev.github.io/arckhe-curso-7pa/
