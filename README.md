# Mentor-Especialista

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Mentor-Especialista](guia/assets/banner.jpg)](https://inematds.github.io/mentor-especialista/guia/)

**Kit pronto para transformar o mÃ©todo de um especialista num mentor dentro do Claude Code.**
O mentor ensina construindo junto, revisa antes da entrega e sÃ³ diz "funciona" depois de rodar.

> NÃ£o Ã© clone de voz nem imitaÃ§Ã£o de pessoa. O kit copia o **mÃ©todo**: como o especialista explica, constrÃ³i, depura e verifica. Cada regra do mentor aponta para um trecho real do que a pessoa publicou.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/mentor-especialista/guia/**

## Por que existe

Quando vocÃª pede a uma IA para explicar algo, ela costuma:
- explicar demais (ou de menos) e te deixar mais perdido;
- **parecer** certa sem **estar** certa;
- supor coisas sem avisar;
- responder com conhecimento genÃ©rico.

O mentor corrige isso com quatro peÃ§as:

| PeÃ§a | O que faz |
|---|---|
| **Acervo + wiki** | Tudo o que o especialista publicou, compilado numa wiki interligada que a IA consulta sem se perder |
| **Regras com prova** | Cada regra de conduta tem citaÃ§Ã£o + localizador, conferidos por script; nada inventado |
| **Loop obrigatÃ³rio** | Definir pronto â†’ menor versÃ£o â†’ prever â†’ rodar â†’ mostrar a versÃ£o quebrada â†’ relatÃ³rio por regra |
| **PortÃ£o de execuÃ§Ã£o** | Um hook impede o turno de terminar se houve cÃ³digo escrito e nÃ£o executado |

## ComeÃ§o rÃ¡pido (5 minutos)

Requisitos: Python 3.10+, git, [Claude Code](https://claude.com/claude-code). Opcional: `yt-dlp` (legendas de vÃ­deo) e um transcritor local.

```bash
git clone https://github.com/inematds/mentor-especialista.git
cd mentor-especialista

# 1. veja o exemplo funcionando (especialista fictÃ­cio, 3 fontes, 7 regras)
python3 exemplo/tools/stats.py --raiz exemplo
python3 exemplo/tools/validar_citacoes.py --raiz exemplo

# 2. crie o SEU mentor
python3 novo-mentor.py prof-redes \
  --nome "Nome do especialista" \
  --dominio "ensinar redes neurais construindo do zero" \
  --destino ~/mentores
```

Depois, dentro de `~/mentores/mentor-prof-redes/`:

1. Preencha o `ESCOPO.md` (as fontes) e ajuste o `mentor.config.json` (metas e transcritor).
2. Abra o Claude Code nessa pasta e rode, em ordem:

| Fase | Comando | Pronto quando |
|---|---|---|
| 1 Coleta | `/prof-redes-coletar` | `python3 tools/stats.py` â†’ exit 0 |
| 2 Wiki | `/prof-redes-compilar` | `python3 tools/validar_links.py` â†’ exit 0 |
| 3 Regras | `/prof-redes-regras` | `python3 tools/validar_citacoes.py` â†’ exit 0 |
| 4 Uso | `/prof-redes-ensina <dÃºvida>` Â· `/prof-redes-revisa <arquivo>` | `python3 tools/validar_resposta.py <resposta>` â†’ exit 0 |
| 5 EvoluÃ§Ã£o | `/prof-redes-ingere <link>` | os trÃªs validadores â†’ exit 0 |

3. Rode os 3 testes de aceitaÃ§Ã£o em `testes/aceitacao/README.md`.

## O que vem no kit

```
novo-mentor.py            gera um mentor novo a partir do template
template/                 o projeto que cada mentor recebe
  â”œâ”€â”€ ESCOPO.md Â· regras.md Â· mentor.config.json Â· CLAUDE.md
  â”œâ”€â”€ raw/                acervo bruto (somente leitura depois de coletado)
  â”œâ”€â”€ wiki/               fontes Â· temas Â· principios Â· metodos Â· index Â· hot Â· log
  â”œâ”€â”€ tools/              4 coletores + 4 validadores (sÃ³ biblioteca padrÃ£o)
  â”œâ”€â”€ testes/aceitacao/   3 tarefas reais, incluindo um script que "funciona" mas quebra
  â””â”€â”€ .claude/            agente mentor Â· 6 skills Â· portÃ£o de execuÃ§Ã£o + settings.json
exemplo/                  um mentor completo de um especialista FICTÃCIO, passando em tudo
docs/                     plano da soluÃ§Ã£o, treinamento e guia de adaptaÃ§Ã£o
tests/                    81 testes do prÃ³prio kit (pytest)
```

## Ajuste ao seu ecossistema

Tudo o que muda entre uma casa e outra fica em `mentor.config.json`:

- **Transcritor:** `transcrever_cmd` aceita qualquer comando, como Whisper local, faster-whisper ou o pipeline da sua casa. Exemplos em [docs/ADAPTAR.md](docs/ADAPTAR.md).
- **Metas de coleta:** quantos itens e palavras por tipo de fonte.
- **SeÃ§Ãµes da resposta:** os tÃ­tulos que o validador exige.
- **PortÃ£o:** extensÃµes de cÃ³digo, pastas ignoradas e comandos de teste por linguagem.

Fontes sem coletor automÃ¡tico (posts de redes sociais, PDFs, notas) entram por `coletar_arquivo.py`, a partir de uma exportaÃ§Ã£o manual. **O kit nÃ£o chama nenhuma API paga.**

## Atualizar um mentor que vocÃª jÃ¡ criou

Quando sair uma versÃ£o nova do kit, atualize o seu mentor sem perder nada:

```bash
git pull
python3 novo-mentor.py --atualizar ~/mentores/mentor-prof-redes
```

Substitui os scripts (`tools/`), o agente, as skills e o portÃ£o; acrescenta ao `mentor.config.json` sÃ³ as chaves novas. **NÃ£o toca** em `raw/`, `wiki/`, `regras.md`, `ESCOPO.md` nem nas respostas. As versÃµes anteriores ficam em `.mentor/backup-<data>/`.

## "Stop hook error occurred"? Ã‰ o portÃ£o funcionando

Quando o mentor escreve cÃ³digo e tenta terminar sem rodar, o Claude Code mostra esse aviso. NÃ£o Ã© defeito: Ã© o portÃ£o de execuÃ§Ã£o devolvendo o turno com o recado "VocÃª escreveu cÃ³digo e nÃ£o rodou". O agente roda o cÃ³digo e segue.

## Piloto real

O kit foi validado com um especialista de verdade: o prÃ³prio Nei, com 22 fontes pÃºblicas e 189 mil palavras. Resultado: **5 de 5** critÃ©rios e nota 8 em "reconheÃ§o a pessoa nas regras". As falhas que ele encontrou viraram as versÃµes 1.2 e 1.3; a Ãºltima delas, o mentor rodar antes de prever, sÃ³ foi resolvida com um mecanismo (o portÃ£o de previsÃ£o), nÃ£o com instruÃ§Ã£o. O mentor completo Ã© pÃºblico em **[inematds/mentor-nei](https://github.com/inematds/mentor-nei)**: acervo, wiki, regras, diÃ¡rio e resultados.

## Testar o prÃ³prio kit

```bash
python3 -m pytest -q tests     # â†’ 81 passed
```

## DocumentaÃ§Ã£o

- [docs/PLANO.md](docs/PLANO.md): a soluÃ§Ã£o por inteiro, as fases, os riscos e as proteÃ§Ãµes
- [docs/TREINAMENTO.md](docs/TREINAMENTO.md): plano de treinamento em 6 mÃ³dulos, com rubrica
- [docs/ADAPTAR.md](docs/ADAPTAR.md): transcritores, outras linguagens, outros agentes
- [docs/PILOTO.md](docs/PILOTO.md): roteiro para levar o primeiro especialista real por todas as fases

## Uso responsÃ¡vel

- Use conteÃºdo **pÃºblico** e respeite os termos de cada plataforma.
- O mentor nunca se apresenta como a pessoa nem publica texto em nome dela.
- Para uso educacional e de estudo. Para distribuir o acervo coletado, vocÃª precisa de autorizaÃ§Ã£o de quem o escreveu.

## LicenÃ§a

MIT. Feito pela comunidade [INEMA.CLUB](https://inema.club).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe