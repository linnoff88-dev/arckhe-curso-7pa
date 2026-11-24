# ðŸ§­ GestÃ£o de Agentes de IA: os 7 PrincÃ­pios

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![GestÃ£o de Agentes de IA: os 7 PrincÃ­pios](capa/capa.png)](https://linnoff88-dev.github.io/

> **NÃ£o basta criar agentes. Ã‰ preciso gerenciÃ¡-los.**
> Curso ARCKHÉ (formato v2) para delegar trabalho Ã  IA com objetivo claro, limites certos e supervisÃ£o que cabe na sua semana.

**Curso:** [PortuguÃªs](https://linnoff88-dev.github.io/ Â· [English](https://linnoff88-dev.github.io/ Â· [EspaÃ±ol](https://linnoff88-dev.github.io/

## Percurso â€” 4 trilhas Â· 8 mÃ³dulos Â· 48 tÃ³picos Â· 6â€“8 h

| Trilha | MÃ³dulos | PrincÃ­pios |
|---|---|---|
| 1 Â· A virada | Da ferramenta Ã  equipe Â· Separe o marketing do mÃ©todo | fundamentos, os 7 em uma pÃ¡gina |
| 2 Â· Delegar bem | IntenÃ§Ã£o e contexto Â· Dados confiÃ¡veis e critÃ©rio de sucesso | 1, 2, 3, 4 |
| 3 Â· Autonomia e supervisÃ£o | Autonomia com limites Â· ObservaÃ§Ã£o e supervisÃ£o | 5, 6, 7 |
| 4 Â· O segredo e o projeto | O segredo: vocÃª jÃ¡ sabe isso Â· Projeto final: seu agente em produÃ§Ã£o | as 5 revelaÃ§Ãµes + projeto |

Cada tÃ³pico tem diagrama SVG, â€œO que Ã© / Por que aprender / Conceitos-chaveâ€, exemplo pronto para copiar (com objetivo e como verificar), faÃ§a/evite, exercÃ­cio com resposta comentada, e cada mÃ³dulo termina com uma checagem. Camada de aprendizagem v2: marcar lido, dÃºvidas, grifos e notas, Minha jornada, export/import e 5 temas de leitura.

## Ferramentas usadas no curso (projeto [7PA](https://github.com/linnoff88-dev/7pa))

- [Ficha do Agente](https://linnoff88-dev.github.io/ â€” 7 perguntas, nÃ­vel de autonomia calculado, instruÃ§Ã£o pronta, testes e checklist
- [Galeria com 10 fichas prontas](https://linnoff88-dev.github.io/ Â· [Guia dos 7 princÃ­pios](https://linnoff88-dev.github.io/ Â· [O Segredo dos 7 PrincÃ­pios](https://linnoff88-dev.github.io/
- `materiais/entrevistador.md` (prompt para conversar com o ChatGPT/Claude) e `materiais/ficha-agente-SKILL.md` (skill `/ficha-agente` para Claude Code)

## Como Ã© gerado

O conteÃºdo autoral fica em `scripts/content_t1.py` â€¦ `content_t4.py`; `scripts/build_course.py` gera as 13 pÃ¡ginas PT; `scripts/build_locales.py` monta `en/` e `es/` a partir de traduÃ§Ãµes em cache (`i18n/en.json`, `i18n/es.json`, GPT-5.4 nano via OpenRouter, sÃ³ texto, com IDs, cÃ³digo e URLs protegidos). Pipeline adaptado do curso Agent Skills.

```bash
python3 scripts/build_course.py                 # PT
python3 scripts/build_locales.py --source       # extrai unidades de texto
python3 scripts/acquire_locales.py              # traduz sÃ³ o que Ã© novo (cache + teto de custo)
python3 scripts/build_locales.py                # gera en/ e es/
npm test                                        # 37 checagens de navegador (PT)
node scripts/verify_locales.mjs                 # PT/EN/ES
```

---

[ARCKHÉ AI](https://ARCKHÉ AI) Â· [ARCKHÉ.PRO](https://ARCKHÉ.pro)

<!-- ARCKHÉ-backlink:v1 -->
## Mais no ARCKHÉ AI

- [Ficha completa deste curso](https://www.ARCKHÉ AI/cursos/282-gestao-de-agentes-de-ia-os-7-principios/)
- [Guia: como aprender inteligÃªncia artificial](https://www.ARCKHÉ AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHÉ AI/cursos/)
<!-- /ARCKHÉ-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>