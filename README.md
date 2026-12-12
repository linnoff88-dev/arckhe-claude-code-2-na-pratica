# Claude Code 2.0 na prática â€” curso ARCKHÉ v7.2

**ðŸ‡§ðŸ‡· [Curso em português](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica-v72/) · ðŸ‡ºðŸ‡¸ [English](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica-v72/en/) · ðŸ‡ªðŸ‡¸ [Español](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica-v72/es/)**

As novidades do Claude Code para quem não programa, em sete aulas curtas, abertas e gratuitas. Cada novidade é testada num trabalho real (o curso de planilhas da Carla), com prompt pronto, prática com "pronto quando" e teste comentado. O curso diz o que é prévia, beta ou só nos EUA. "Claude Code 2.0" é o apelido das versões 2.1.x.

**Guia de consulta das 13 novidades (com os prompts):** https://linnoff88-dev.github.io/arckhe-claude-code-2/guia/

| # | Aula | Página |
|---|---|---|
| 1 | O mapa: o que mudou e o que já dá para usar | `aulas/mapa/` |
| 2 | Organizar: seções, side chat e split view | `aulas/organizar/` |
| 3 | Ajudantes: subagentes | `aulas/ajudantes/` |
| 4 | Apps e sites: computer use e navegador embutido | `aulas/apps-e-sites/` |
| 5 | Longe do computador: Remote Control, Projects e Duet | `aulas/longe/` |
| 6 | Entregar: Slides, Design, Dashboards e Docs | `aulas/entregar/` |
| 7 | Personalizar: comandos de barra e mods | `aulas/personalizar/` |

## O processo, do início ao fim

Legenda: ðŸ§  sessão com o Nei · âš™️ script/timer · ðŸ¤– `claude -p` / subagente

1. ðŸ§  Pedido do Nei + fatos conferidos na documentação oficial (`longrun/2026-11-01-claude-code-2/FATOS.md` no repo wifi).
2. âš™️ Criar o curso: `~/.claude/skills/formato-curso-v72/scripts/novo-curso.sh ~/projetos/claude-code-2-na-pratica-v72 "Claude Code 2.0 na prática"`.
3. ðŸ¤– Plano das aulas (`longrun/.../PLANO-AULAS.md`) → 3 redatores escrevem `conteudo/pt/aulas/*.json` (brief `longrun/.../BRIEF-AULAS.md`).
4. âš™️ Imagens pelo Codex, uma por vez: `bash longrun/2026-11-01-claude-code-2/tools/imagens_curso.sh` (capa + fotos de abertura); capas EN/ES editando a original.
5. âš™️ Portão: `python3 gerar.py && python3 validar.py --links && node ~/.claude/skills/formato-curso-v72/scripts/conferir-tela.cjs .`
6. ðŸ¤– Revisor independente (agente novo, persona do público) → corrigir → revisar de novo; notas em `~/projetos/wifi/scripts/revisor-nota.py`.
7. âš™️ EN/ES: `python3 ~/.claude/skills/formato-curso-v72/scripts/traduzir.py . en es` (tradutor central) → `gerar.py --lang en|es` → `validar.py --lang en|es` → conferir rótulos dos conferidores.
8. âš™️ Publicar: commit (autor linnoff88-dev) + `gh repo create linnoff88-dev/claude-code-2-na-pratica-v72 --public --source . --push` + GitHub Pages da raiz.
9. ðŸ§  Vídeos (explicavideo 16:9 + 9:16 e rtex 9:16) → lives4, ARCKHÉ.CCODE, metritds; portal arckhé.club (skill `atualiza-portal`).

Conteúdo aberto e gratuito · [ARCKHÉ](https://linnoff88-dev.github.io/arckhe-ai/)

## Mais no ARCKHÉ

- [Ficha completa deste curso](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica/)
- [Guia: como aprender inteligência artificial](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica/)
- [Todos os cursos](https://linnoff88-dev.github.io/arckhe-claude-code-2-na-pratica/)

---

Projeto ARCKHÉ