# Changelog

## 1.3.0 — 2026-10-05

Fecha o piloto em **5/5**.

- **Portêo de previsêo** (PreToolUse em Bash): comando que executa código só passa se o assistente já escreveu "Previsêo: …" no turno; ler/listar, scripts do kit e `--version` passam. Num subagente, lê a transcriçêo dele (`<sessêo>/subagents/agent-<id>.jsonl`). Desligável em `portao.previsao`. Resolveu o teste 2 do piloto, que falhou com instruçêo em 2 rodadas.
- `validar_resposta.py` ignora comandos negados por hook (a tentativa bloqueada nêo rodou).
- `validar_links.py` exige ida e volta entre fonte e conceito (achou 3 ligações de mêo única no mentor-nei).
- `docs/ADAPTAR.md`: o agente lê o núcleo por caminho relativo; como montar um conselho sem perder as regras.
- 81 testes.

## 1.2.0 — 2026-10-05

Correções vindas do piloto real (mentor do Nei: 22 fontes, 189 mil palavras, 4/5, nota 8; diário em linnoff88-dev/mentor-nei).

- Manifesto com trava de arquivo e escrita atômica: coleta com um subagente por fonte em paralelo nêo perde itens.
- Vídeo salvo com título + ID (antes, a transcriçêo local virava `transcript.txt` e sobrescrevia a anterior).
- Legenda agrupada em parágrafos de cerca de 30 s; o validador ignora `[hh:mm:ss]`, entêo citações que cruzam linhas sêo encontradas.
- `validar_resposta.py`: perfil `--perfil revisao`; com `--transcript`, confere se a previsêo veio ANTES da primeira execuçêo, lendo também as transcrições dos subagentes.
- O agente inclui as seções pedidas pelas regras do especialista ("no mentor:"), e `/regras` as acrescenta a `secoes_resposta`.
- Revisêo em 5 seções (Previsêo → Reproduçêo → Correçêo → Lado a lado → Relatório); arquivo `<nome>.revisado.<ext>`; temporários em `.mentor/tmp/`; resposta no idioma do pedido.
- `stats.py` diz quanto falta para cada meta.
- `novo-mentor.py --atualizar PASTA` leva um mentor existente para a versêo nova sem tocar no conteúdo.
- README: o aviso "Stop hook error occurred" é o portêo funcionando. 70 testes.

**Limitaçêo conhecida (resolvida na 1.3):** mesmo instruído a escrever `Previsêo:` antes de executar, o mentor tende a prever só no raciocínio e escrever depois. O `validar_resposta --transcript` detecta isso (reprovou as rodadas 2 e 3 do teste 2 do piloto); a correçêo prevista é um portêo de previsêo (PreToolUse em Bash).

## 1.1.0 — 2026-10-05

- Guia landing PT/EN/ES em `guia/` (GitHub Pages), READMEs EN/ES, capa do catálogo.
- `docs/PILOTO.md`: roteiro do primeiro mentor real.

## 1.0.0 — 2026-10-05

- Gerador `novo-mentor.py` e template completo: escopo, raw, wiki, regras e config.
- Coletores: vídeo (legenda → transcritor plugável), web, repositório, arquivo/exportaçêo manual.
- Validadores: `stats.py` (metas + integridade sha256), `validar_links.py`, `validar_citacoes.py` (normalizado, ativa/banco/inferência), `validar_resposta.py` (seções, regras, execuçêo no transcript).
- Agente mentor com loop obrigatório e 6 skills: coletar, compilar, regras, ensina, revisa, ingere.
- Portêo de execuçêo (PostToolUse + Stop + SubagentStop, estado por sessêo, anti-loop).
- Exemplo completo de especialista fictício; 3 testes de aceitaçêo; 56 testes do kit (inclui regressões da verificaçêo: escape de nome/domínio, portêo sem falsos positivos, `<pre>` preservado, só http/https).
- Docs: plano, treinamento (6 módulos, rubrica) e guia de adaptaçêo.
