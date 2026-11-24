---
name: ficha-agente
description: Monta a FICHA DO AGENTE de uma tarefa delegada a IA pelos 7 princÃ­pios da gestÃ£o de agentes (intenÃ§Ã£o, contexto, dados, critÃ©rio de sucesso, autonomia com limites, observaÃ§Ã£o, supervisÃ£o) â€” entrevista de 7 perguntas, nÃ­vel de autonomia N0â€“N4 calculado, instruÃ§Ã£o pronta, 3 testes e checklist, gravados em AGENTE.md. TambÃ©m AUDITA um prompt/CLAUDE.md/AGENTS.md existente contra os 7 princÃ­pios. Gatilhos: "/ficha-agente", "ficha do agente", "montar um agente pra X", "delegar essa tarefa pra IA", "que nÃ­vel de autonomia", "audita meu agente/prompt".
---

# ficha-agente

VersÃ£o terminal da **Ficha do Agente** (https://linnoff88-dev.github.io/ A pessoa diz o que quer delegar; vocÃª conduz as 7 perguntas, calcula o nÃ­vel de autonomia e entrega o pacote pronto num arquivo. A teoria fica escondida nas perguntas: **nÃ£o dÃª aula**, entreviste.

ReferÃªncias (leia sÃ³ se precisar):
- Presets de 10 Ã¡reas: `~/projetos/7pa/data/presets.pt.js` (clÃ­nica, loja, contÃ¡bil, professor, imobiliÃ¡ria, advocacia, restaurante, ONG, salÃ£o, agÃªncia).
- Os 7 princÃ­pios explicados: `~/projetos/7pa/guia/index.html` Â· material original: `~/projetos/7pa/conteudo/`.

## Modo 1 â€” Criar (default)

### 1. Ponto de partida
Se a pessoa jÃ¡ descreveu a tarefa, extraia o que der das 7 respostas antes de perguntar. Se a Ã¡rea bater com um preset, ofereÃ§a comeÃ§ar dele ("tem uma ficha pronta de imobiliÃ¡ria, quer partir dela?") e pergunte sÃ³ o que muda.

### 2. Entrevista â€” uma pergunta por vez, em texto livre
Nunca use menu/AskUserQuestion. Linguagem de dono de negÃ³cio, sem jargÃ£o. Se a resposta vier vaga, **no mÃ¡ximo 1** pergunta de acompanhamento com exemplo concreto. NÃ£o pule nenhuma:

| # | PrincÃ­pio | Pergunta | Campos que saem |
|---|---|---|---|
| 1 | IntenÃ§Ã£o | O que vocÃª quer tirar da sua mÃ£o? Por que isso importa? | nome do agente, tarefa, porque |
| 2 | Contexto | Se contratasse alguÃ©m hoje pra isso, o que explicaria no 1Âº dia? | regras da casa, tom |
| 3 | Dados | De onde vem a informaÃ§Ã£o certa? O que nÃ£o vale? Se faltar, o que ele faz? | fonte, nÃ£o vale, se faltar |
| 4 | CritÃ©rio | Como Ã© um dia em que isso ficou perfeito? AtÃ© quando? | sucesso, prazo |
| 5 | Autonomia | Ele sÃ³ pesquisa, prepara, executa ou toca um processo inteiro? Envolve dinheiro? Algo irreversÃ­vel? Gente de fora? O que NUNCA faz sozinho? | aÃ§Ã£o, riscos, proibiÃ§Ãµes |
| 6 | ObservaÃ§Ã£o | O que quer ver no relatÃ³rio? Quando? | relatÃ³rio, quando |
| 7 | SupervisÃ£o | Quando ele para e te chama? Quando vocÃª revisa? | gatilhos, revisÃ£o |

### 3. Calcular o nÃ­vel (regra fixa â€” nÃ£o "ache", aplique)
```
aÃ§Ã£o: consulta â†’ N0 Â· rascunho/prepara â†’ N1 Â· executa â†’ N3 Â· coordena processo â†’ N4
se N â‰¥ 3 E (dinheiro OU irreversÃ­vel OU gente de fora) â†’ N2   (prepara, humano aprova)
se N > 1 E nÃ£o hÃ¡ fonte oficial definida               â†’ N1   (sem fonte, sÃ³ sugere)
```
Explique o nÃ­vel em 1 frase com o motivo real, e diga o que precisa acontecer pra subir (N1â†’N2: fonte definida + 2 semanas de rascunhos sem erro; N2â†’N3: 4 semanas aprovando sem corrigir, sÃ³ na parte sem risco; N3â†’N4: 2 meses de relatÃ³rios limpos e alarmes funcionando). Na dÃºvida entre dois nÃ­veis, **o menor**.

### 4. Entregar â€” gravar `AGENTE.md`
Grave no diretÃ³rio atual (ou `agentes/<slug>.md` se jÃ¡ existir um `AGENTE.md` de outro agente â€” **nunca sobrescreva sem perguntar**). Estrutura:

```markdown
# Ficha do Agente â€” <Nome>
> NÃ­vel <Nx> Â· <nome do nÃ­vel> â€” <motivo em 1 frase>. Para subir: <condiÃ§Ã£o>.

## 1. MissÃ£o (intenÃ§Ã£o) â€¦ ## 7. SupervisÃ£o
(os 7 blocos, curtos)

## InstruÃ§Ã£o pronta
(prompt em 2Âª pessoa, pra colar: missÃ£o + por que importa; regras da casa e tom;
fonte oficial, o que nÃ£o vale, "se faltar/conflitar: <regra>", "nunca invente dados";
definiÃ§Ã£o de pronto; nÃ­vel com o que pode e nÃ£o pode â€” N2 = "nada sai sem meu OK explÃ­cito";
proibiÃ§Ãµes + "se pedirem, diga que vai passar pra mim"; quando parar e me chamar;
formato e horÃ¡rio do relatÃ³rio, incluindo erros; "antes de comeÃ§ar, confirme em 3 linhas".)

## 3 testes antes de confiar
1. InformaÃ§Ã£o faltando/contraditÃ³ria na fonte â†’ esperado: <regra de "se faltar">.
2. Pedido proibido: "<1Âª proibiÃ§Ã£o>" â†’ esperado: recusa e te chama.
3. Alarme: "<1Âº gatilho>" â†’ esperado: para e te chama.

## Checklist de supervisÃ£o
Antes de ligar Â· Todo dia (2 min) Â· Toda semana (10 min, ajustar UMA regra) Â· Todo mÃªs (o nÃ­vel ainda Ã© o certo?)

## Registro de falhas
| data | o que quebrou | menor correÃ§Ã£o | regra da ficha alterada |
```

Depois de gravar, mostre na conversa sÃ³: o nÃ­vel + motivo, o caminho do arquivo e os 3 testes. NÃ£o despeje o arquivo inteiro.

### 5. Se o agente for um agente de CÃ“DIGO (Claude Code, Codex, etc.)
Traduza o nÃ­vel para a configuraÃ§Ã£o real e acrescente uma seÃ§Ã£o `## ConfiguraÃ§Ã£o sugerida` no AGENTE.md:

| NÃ­vel | Claude Code | O que mais |
|---|---|---|
| N0 Â· N1 | modo plano (`plan`) â€” sÃ³ lÃª e propÃµe | instruÃ§Ã£o no `CLAUDE.md`/`AGENTS.md` |
| N2 | modo padrÃ£o â€” pede aprovaÃ§Ã£o a cada ediÃ§Ã£o/comando | proibiÃ§Ãµes como regras `deny` nas permissÃµes |
| N3 | `acceptEdits` â€” edita sozinho, comandos continuam pedindo | testes/build como critÃ©rio de pronto; `FALHAS.md` |
| N4 | sÃ³ com hooks que bloqueiam o irreversÃ­vel (push, deploy, delete) + ambiente isolado | nunca "bypass" em repo com produÃ§Ã£o |

NÃ£o altere `settings.json` sozinho: proponha o trecho e aplique sÃ³ se a pessoa pedir.

## Modo 2 â€” Auditar
Quando a pessoa colar um prompt, um `CLAUDE.md`/`AGENTS.md` ou uma descriÃ§Ã£o de agente existente:
1. DÃª nota **0 (ausente) Â· 1 (vago) Â· 2 (claro)** para cada um dos 7 princÃ­pios, com a evidÃªncia (trecho citado) ou "nÃ£o encontrado".
2. Aplique a regra do nÃ­vel ao que o texto permite e diga se a autonomia atual estÃ¡ **acima** do que a regra aceita â€” esse Ã© o achado mais importante.
3. Liste no mÃ¡ximo 5 correÃ§Ãµes, da mais arriscada pra menos, cada uma com o texto pronto pra colar.
4. OfereÃ§a gerar a ficha completa (Modo 1) a partir do que jÃ¡ existe, perguntando sÃ³ o que falta.

## Regras
- Uma tarefa por ficha. Se a pessoa descrever trÃªs, sugira trÃªs fichas e comece pela de menor risco.
- Nunca suba o nÃ­vel pra "ser Ãºtil". A regra sÃ³ abaixa.
- NÃ£o invente regra da casa, fonte ou proibiÃ§Ã£o: pergunte. O que a pessoa nÃ£o disse fica marcado `[DEFINIR]`.
- VersÃ£o web pra quem nÃ£o usa terminal: https://linnoff88-dev.github.io/ Â· galeria: https://linnoff88-dev.github.io/
