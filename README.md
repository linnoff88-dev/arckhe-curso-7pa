# ê°Å¸Â§Â­ GestêÂ£o de Agentes de IA: os 7 PrincêÂ­pios

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![GestêÂ£o de Agentes de IA: os 7 PrincêÂ­pios](capa/capa.png)](https://linnoff88-dev.github.io/

> **NêÂ£o basta criar agentes. êâ° preciso gerenciêÂ¡-los.**
> Curso ARCKHê (formato v2) para delegar trabalho êÂ  IA com objetivo claro, limites certos e supervisêÂ£o que cabe na sua semana.

**Curso:** [PortuguêÂªs](https://linnoff88-dev.github.io/ êÂ· [English](https://linnoff88-dev.github.io/ êÂ· [EspaêÂ±ol](https://linnoff88-dev.github.io/

## Percurso ê¢â¬â 4 trilhas êÂ· 8 mêÂ³dulos êÂ· 48 têÂ³picos êÂ· 6ê¢â¬â8 h

| Trilha | MêÂ³dulos | PrincêÂ­pios |
|---|---|---|
| 1 êÂ· A virada | Da ferramenta êÂ  equipe êÂ· Separe o marketing do mêÂ©todo | fundamentos, os 7 em uma pêÂ¡gina |
| 2 êÂ· Delegar bem | IntenêÂ§êÂ£o e contexto êÂ· Dados confiêÂ¡veis e critêÂ©rio de sucesso | 1, 2, 3, 4 |
| 3 êÂ· Autonomia e supervisêÂ£o | Autonomia com limites êÂ· ObservaêÂ§êÂ£o e supervisêÂ£o | 5, 6, 7 |
| 4 êÂ· O segredo e o projeto | O segredo: vocêÂª jêÂ¡ sabe isso êÂ· Projeto final: seu agente em produêÂ§êÂ£o | as 5 revelaêÂ§êÂµes + projeto |

Cada têÂ³pico tem diagrama SVG, ê¢â¬ÅO que êÂ© / Por que aprender / Conceitos-chaveê¢â¬Â, exemplo pronto para copiar (com objetivo e como verificar), faêÂ§a/evite, exercêÂ­cio com resposta comentada, e cada mêÂ³dulo termina com uma checagem. Camada de aprendizagem v2: marcar lido, dêÂºvidas, grifos e notas, Minha jornada, export/import e 5 temas de leitura.

## Ferramentas usadas no curso (projeto [7PA](https://github.com/linnoff88-dev/7pa))

- [Ficha do Agente](https://linnoff88-dev.github.io/ ê¢â¬â 7 perguntas, nêÂ­vel de autonomia calculado, instruêÂ§êÂ£o pronta, testes e checklist
- [Galeria com 10 fichas prontas](https://linnoff88-dev.github.io/ êÂ· [Guia dos 7 princêÂ­pios](https://linnoff88-dev.github.io/ êÂ· [O Segredo dos 7 PrincêÂ­pios](https://linnoff88-dev.github.io/
- `materiais/entrevistador.md` (prompt para conversar com o ChatGPT/Claude) e `materiais/ficha-agente-SKILL.md` (skill `/ficha-agente` para Claude Code)

## Como êÂ© gerado

O conteêÂºdo autoral fica em `scripts/content_t1.py` ê¢â¬Â¦ `content_t4.py`; `scripts/build_course.py` gera as 13 pêÂ¡ginas PT; `scripts/build_locales.py` monta `en/` e `es/` a partir de traduêÂ§êÂµes em cache (`i18n/en.json`, `i18n/es.json`, GPT-5.4 nano via OpenRouter, sêÂ³ texto, com IDs, cêÂ³digo e URLs protegidos). Pipeline adaptado do curso Agent Skills.

```bash
python3 scripts/build_course.py                 # PT
python3 scripts/build_locales.py --source       # extrai unidades de texto
python3 scripts/acquire_locales.py              # traduz sêÂ³ o que êÂ© novo (cache + teto de custo)
python3 scripts/build_locales.py                # gera en/ e es/
npm test                                        # 37 checagens de navegador (PT)
node scripts/verify_locales.mjs                 # PT/EN/ES
```

---

[ARCKHê AI](https://ARCKHê AI) êÂ· [ARCKHê.PRO](https://ARCKHê.pro)

<!-- ARCKHê-backlink:v1 -->
## Mais no ARCKHê AI

- [Ficha completa deste curso](https://www.ARCKHê AI/cursos/282-gestao-de-agentes-de-ia-os-7-principios/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.ARCKHê AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHê AI/cursos/)
<!-- /ARCKHê-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>