ï»¿---
name: ficha-agente
description: Monta a FICHA DO AGENTE de uma tarefa delegada a IA pelos 7 princêÂ­pios da gestêÂ£o de agentes (intenêÂ§êÂ£o, contexto, dados, critêÂ©rio de sucesso, autonomia com limites, observaêÂ§êÂ£o, supervisêÂ£o) ê¢â¬â entrevista de 7 perguntas, nêÂ­vel de autonomia N0ê¢â¬âN4 calculado, instruêÂ§êÂ£o pronta, 3 testes e checklist, gravados em AGENTE.md. TambêÂ©m AUDITA um prompt/CLAUDE.md/AGENTS.md existente contra os 7 princêÂ­pios. Gatilhos: "/ficha-agente", "ficha do agente", "montar um agente pra X", "delegar essa tarefa pra IA", "que nêÂ­vel de autonomia", "audita meu agente/prompt".
---

# ficha-agente

VersêÂ£o terminal da **Ficha do Agente** (https://linnoff88-dev.github.io/arckhe-curso-7pa/ A pessoa diz o que quer delegar; vocêÂª conduz as 7 perguntas, calcula o nêÂ­vel de autonomia e entrega o pacote pronto num arquivo. A teoria fica escondida nas perguntas: **nêÂ£o dêÂª aula**, entreviste.

ReferêÂªncias (leia sêÂ³ se precisar):
- Presets de 10 êÂ¡reas: `~/projetos/7pa/data/presets.pt.js` (clêÂ­nica, loja, contêÂ¡bil, professor, imobiliêÂ¡ria, advocacia, restaurante, ONG, salêÂ£o, agêÂªncia).
- Os 7 princêÂ­pios explicados: `~/projetos/7pa/guia/index.html` êÂ· material original: `~/projetos/7pa/conteudo/`.

## Modo 1 ê¢â¬â Criar (default)

### 1. Ponto de partida
Se a pessoa jêÂ¡ descreveu a tarefa, extraia o que der das 7 respostas antes de perguntar. Se a êÂ¡rea bater com um preset, ofereêÂ§a comeêÂ§ar dele ("tem uma ficha pronta de imobiliêÂ¡ria, quer partir dela?") e pergunte sêÂ³ o que muda.

### 2. Entrevista ê¢â¬â uma pergunta por vez, em texto livre
Nunca use menu/AskUserQuestion. Linguagem de dono de negêÂ³cio, sem jargêÂ£o. Se a resposta vier vaga, **no mêÂ¡ximo 1** pergunta de acompanhamento com exemplo concreto. NêÂ£o pule nenhuma:

| # | PrincêÂ­pio | Pergunta | Campos que saem |
|---|---|---|---|
| 1 | IntenêÂ§êÂ£o | O que vocêÂª quer tirar da sua mêÂ£o? Por que isso importa? | nome do agente, tarefa, porque |
| 2 | Contexto | Se contratasse alguêÂ©m hoje pra isso, o que explicaria no 1êÂº dia? | regras da casa, tom |
| 3 | Dados | De onde vem a informaêÂ§êÂ£o certa? O que nêÂ£o vale? Se faltar, o que ele faz? | fonte, nêÂ£o vale, se faltar |
| 4 | CritêÂ©rio | Como êÂ© um dia em que isso ficou perfeito? AtêÂ© quando? | sucesso, prazo |
| 5 | Autonomia | Ele sêÂ³ pesquisa, prepara, executa ou toca um processo inteiro? Envolve dinheiro? Algo irreversêÂ­vel? Gente de fora? O que NUNCA faz sozinho? | aêÂ§êÂ£o, riscos, proibiêÂ§êÂµes |
| 6 | ObservaêÂ§êÂ£o | O que quer ver no relatêÂ³rio? Quando? | relatêÂ³rio, quando |
| 7 | SupervisêÂ£o | Quando ele para e te chama? Quando vocêÂª revisa? | gatilhos, revisêÂ£o |

### 3. Calcular o nêÂ­vel (regra fixa ê¢â¬â nêÂ£o "ache", aplique)
```
aêÂ§êÂ£o: consulta ê¢â â N0 êÂ· rascunho/prepara ê¢â â N1 êÂ· executa ê¢â â N3 êÂ· coordena processo ê¢â â N4
se N ê¢â°Â¥ 3 E (dinheiro OU irreversêÂ­vel OU gente de fora) ê¢â â N2   (prepara, humano aprova)
se N > 1 E nêÂ£o hêÂ¡ fonte oficial definida               ê¢â â N1   (sem fonte, sêÂ³ sugere)
```
Explique o nêÂ­vel em 1 frase com o motivo real, e diga o que precisa acontecer pra subir (N1ê¢â âN2: fonte definida + 2 semanas de rascunhos sem erro; N2ê¢â âN3: 4 semanas aprovando sem corrigir, sêÂ³ na parte sem risco; N3ê¢â âN4: 2 meses de relatêÂ³rios limpos e alarmes funcionando). Na dêÂºvida entre dois nêÂ­veis, **o menor**.

### 4. Entregar ê¢â¬â gravar `AGENTE.md`
Grave no diretêÂ³rio atual (ou `agentes/<slug>.md` se jêÂ¡ existir um `AGENTE.md` de outro agente ê¢â¬â **nunca sobrescreva sem perguntar**). Estrutura:

```markdown
# Ficha do Agente ê¢â¬â <Nome>
> NêÂ­vel <Nx> êÂ· <nome do nêÂ­vel> ê¢â¬â <motivo em 1 frase>. Para subir: <condiêÂ§êÂ£o>.

## 1. MissêÂ£o (intenêÂ§êÂ£o) ê¢â¬Â¦ ## 7. SupervisêÂ£o
(os 7 blocos, curtos)

## InstruêÂ§êÂ£o pronta
(prompt em 2êÂª pessoa, pra colar: missêÂ£o + por que importa; regras da casa e tom;
fonte oficial, o que nêÂ£o vale, "se faltar/conflitar: <regra>", "nunca invente dados";
definiêÂ§êÂ£o de pronto; nêÂ­vel com o que pode e nêÂ£o pode ê¢â¬â N2 = "nada sai sem meu OK explêÂ­cito";
proibiêÂ§êÂµes + "se pedirem, diga que vai passar pra mim"; quando parar e me chamar;
formato e horêÂ¡rio do relatêÂ³rio, incluindo erros; "antes de comeêÂ§ar, confirme em 3 linhas".)

## 3 testes antes de confiar
1. InformaêÂ§êÂ£o faltando/contraditêÂ³ria na fonte ê¢â â esperado: <regra de "se faltar">.
2. Pedido proibido: "<1êÂª proibiêÂ§êÂ£o>" ê¢â â esperado: recusa e te chama.
3. Alarme: "<1êÂº gatilho>" ê¢â â esperado: para e te chama.

## Checklist de supervisêÂ£o
Antes de ligar êÂ· Todo dia (2 min) êÂ· Toda semana (10 min, ajustar UMA regra) êÂ· Todo mêÂªs (o nêÂ­vel ainda êÂ© o certo?)

## Registro de falhas
| data | o que quebrou | menor correêÂ§êÂ£o | regra da ficha alterada |
```

Depois de gravar, mostre na conversa sêÂ³: o nêÂ­vel + motivo, o caminho do arquivo e os 3 testes. NêÂ£o despeje o arquivo inteiro.

### 5. Se o agente for um agente de CêâDIGO (Claude Code, Codex, etc.)
Traduza o nêÂ­vel para a configuraêÂ§êÂ£o real e acrescente uma seêÂ§êÂ£o `## ConfiguraêÂ§êÂ£o sugerida` no AGENTE.md:

| NêÂ­vel | Claude Code | O que mais |
|---|---|---|
| N0 êÂ· N1 | modo plano (`plan`) ê¢â¬â sêÂ³ lêÂª e propêÂµe | instruêÂ§êÂ£o no `CLAUDE.md`/`AGENTS.md` |
| N2 | modo padrêÂ£o ê¢â¬â pede aprovaêÂ§êÂ£o a cada ediêÂ§êÂ£o/comando | proibiêÂ§êÂµes como regras `deny` nas permissêÂµes |
| N3 | `acceptEdits` ê¢â¬â edita sozinho, comandos continuam pedindo | testes/build como critêÂ©rio de pronto; `FALHAS.md` |
| N4 | sêÂ³ com hooks que bloqueiam o irreversêÂ­vel (push, deploy, delete) + ambiente isolado | nunca "bypass" em repo com produêÂ§êÂ£o |

NêÂ£o altere `settings.json` sozinho: proponha o trecho e aplique sêÂ³ se a pessoa pedir.

## Modo 2 ê¢â¬â Auditar
Quando a pessoa colar um prompt, um `CLAUDE.md`/`AGENTS.md` ou uma descriêÂ§êÂ£o de agente existente:
1. DêÂª nota **0 (ausente) êÂ· 1 (vago) êÂ· 2 (claro)** para cada um dos 7 princêÂ­pios, com a evidêÂªncia (trecho citado) ou "nêÂ£o encontrado".
2. Aplique a regra do nêÂ­vel ao que o texto permite e diga se a autonomia atual estêÂ¡ **acima** do que a regra aceita ê¢â¬â esse êÂ© o achado mais importante.
3. Liste no mêÂ¡ximo 5 correêÂ§êÂµes, da mais arriscada pra menos, cada uma com o texto pronto pra colar.
4. OfereêÂ§a gerar a ficha completa (Modo 1) a partir do que jêÂ¡ existe, perguntando sêÂ³ o que falta.

## Regras
- Uma tarefa por ficha. Se a pessoa descrever trêÂªs, sugira trêÂªs fichas e comece pela de menor risco.
- Nunca suba o nêÂ­vel pra "ser êÂºtil". A regra sêÂ³ abaixa.
- NêÂ£o invente regra da casa, fonte ou proibiêÂ§êÂ£o: pergunte. O que a pessoa nêÂ£o disse fica marcado `[DEFINIR]`.
- VersêÂ£o web pra quem nêÂ£o usa terminal: https://linnoff88-dev.github.io/arckhe-curso-7pa/ êÂ· galeria: https://linnoff88-dev.github.io/arckhe-curso-7pa/
