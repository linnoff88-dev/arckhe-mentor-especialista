ï»¿# Mentor-Especialista

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Mentor-Especialista](guia/assets/banner.jpg)](https://inematds.github.io/mentor-especialista/guia/)

**Kit pronto para transformar o mêÂ©todo de um especialista num mentor dentro do Claude Code.**
O mentor ensina construindo junto, revisa antes da entrega e sêÂ³ diz "funciona" depois de rodar.

> NêÂ£o êÂ© clone de voz nem imitaêÂ§êÂ£o de pessoa. O kit copia o **mêÂ©todo**: como o especialista explica, constrêÂ³i, depura e verifica. Cada regra do mentor aponta para um trecho real do que a pessoa publicou.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/mentor-especialista/guia/**

## Por que existe

Quando vocêÂª pede a uma IA para explicar algo, ela costuma:
- explicar demais (ou de menos) e te deixar mais perdido;
- **parecer** certa sem **estar** certa;
- supor coisas sem avisar;
- responder com conhecimento genêÂ©rico.

O mentor corrige isso com quatro peêÂ§as:

| PeêÂ§a | O que faz |
|---|---|
| **Acervo + wiki** | Tudo o que o especialista publicou, compilado numa wiki interligada que a IA consulta sem se perder |
| **Regras com prova** | Cada regra de conduta tem citaêÂ§êÂ£o + localizador, conferidos por script; nada inventado |
| **Loop obrigatêÂ³rio** | Definir pronto ê¢â â menor versêÂ£o ê¢â â prever ê¢â â rodar ê¢â â mostrar a versêÂ£o quebrada ê¢â â relatêÂ³rio por regra |
| **PortêÂ£o de execuêÂ§êÂ£o** | Um hook impede o turno de terminar se houve cêÂ³digo escrito e nêÂ£o executado |

## ComeêÂ§o rêÂ¡pido (5 minutos)

Requisitos: Python 3.10+, git, [Claude Code](https://claude.com/claude-code). Opcional: `yt-dlp` (legendas de vêÂ­deo) e um transcritor local.

```bash
git clone https://github.com/inematds/mentor-especialista.git
cd mentor-especialista

# 1. veja o exemplo funcionando (especialista fictêÂ­cio, 3 fontes, 7 regras)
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
| 1 Coleta | `/prof-redes-coletar` | `python3 tools/stats.py` ê¢â â exit 0 |
| 2 Wiki | `/prof-redes-compilar` | `python3 tools/validar_links.py` ê¢â â exit 0 |
| 3 Regras | `/prof-redes-regras` | `python3 tools/validar_citacoes.py` ê¢â â exit 0 |
| 4 Uso | `/prof-redes-ensina <dêÂºvida>` êÂ· `/prof-redes-revisa <arquivo>` | `python3 tools/validar_resposta.py <resposta>` ê¢â â exit 0 |
| 5 EvoluêÂ§êÂ£o | `/prof-redes-ingere <link>` | os trêÂªs validadores ê¢â â exit 0 |

3. Rode os 3 testes de aceitaêÂ§êÂ£o em `testes/aceitacao/README.md`.

## O que vem no kit

```
novo-mentor.py            gera um mentor novo a partir do template
template/                 o projeto que cada mentor recebe
  ê¢âÅê¢ââ¬ê¢ââ¬ ESCOPO.md êÂ· regras.md êÂ· mentor.config.json êÂ· CLAUDE.md
  ê¢âÅê¢ââ¬ê¢ââ¬ raw/                acervo bruto (somente leitura depois de coletado)
  ê¢âÅê¢ââ¬ê¢ââ¬ wiki/               fontes êÂ· temas êÂ· principios êÂ· metodos êÂ· index êÂ· hot êÂ· log
  ê¢âÅê¢ââ¬ê¢ââ¬ tools/              4 coletores + 4 validadores (sêÂ³ biblioteca padrêÂ£o)
  ê¢âÅê¢ââ¬ê¢ââ¬ testes/aceitacao/   3 tarefas reais, incluindo um script que "funciona" mas quebra
  ê¢ââê¢ââ¬ê¢ââ¬ .claude/            agente mentor êÂ· 6 skills êÂ· portêÂ£o de execuêÂ§êÂ£o + settings.json
exemplo/                  um mentor completo de um especialista FICTêÂCIO, passando em tudo
docs/                     plano da soluêÂ§êÂ£o, treinamento e guia de adaptaêÂ§êÂ£o
tests/                    81 testes do prêÂ³prio kit (pytest)
```

## Ajuste ao seu ecossistema

Tudo o que muda entre uma casa e outra fica em `mentor.config.json`:

- **Transcritor:** `transcrever_cmd` aceita qualquer comando, como Whisper local, faster-whisper ou o pipeline da sua casa. Exemplos em [docs/ADAPTAR.md](docs/ADAPTAR.md).
- **Metas de coleta:** quantos itens e palavras por tipo de fonte.
- **SeêÂ§êÂµes da resposta:** os têÂ­tulos que o validador exige.
- **PortêÂ£o:** extensêÂµes de cêÂ³digo, pastas ignoradas e comandos de teste por linguagem.

Fontes sem coletor automêÂ¡tico (posts de redes sociais, PDFs, notas) entram por `coletar_arquivo.py`, a partir de uma exportaêÂ§êÂ£o manual. **O kit nêÂ£o chama nenhuma API paga.**

## Atualizar um mentor que vocêÂª jêÂ¡ criou

Quando sair uma versêÂ£o nova do kit, atualize o seu mentor sem perder nada:

```bash
git pull
python3 novo-mentor.py --atualizar ~/mentores/mentor-prof-redes
```

Substitui os scripts (`tools/`), o agente, as skills e o portêÂ£o; acrescenta ao `mentor.config.json` sêÂ³ as chaves novas. **NêÂ£o toca** em `raw/`, `wiki/`, `regras.md`, `ESCOPO.md` nem nas respostas. As versêÂµes anteriores ficam em `.mentor/backup-<data>/`.

## "Stop hook error occurred"? êâ° o portêÂ£o funcionando

Quando o mentor escreve cêÂ³digo e tenta terminar sem rodar, o Claude Code mostra esse aviso. NêÂ£o êÂ© defeito: êÂ© o portêÂ£o de execuêÂ§êÂ£o devolvendo o turno com o recado "VocêÂª escreveu cêÂ³digo e nêÂ£o rodou". O agente roda o cêÂ³digo e segue.

## Piloto real

O kit foi validado com um especialista de verdade: o prêÂ³prio Nei, com 22 fontes pêÂºblicas e 189 mil palavras. Resultado: **5 de 5** critêÂ©rios e nota 8 em "reconheêÂ§o a pessoa nas regras". As falhas que ele encontrou viraram as versêÂµes 1.2 e 1.3; a êÂºltima delas, o mentor rodar antes de prever, sêÂ³ foi resolvida com um mecanismo (o portêÂ£o de previsêÂ£o), nêÂ£o com instruêÂ§êÂ£o. O mentor completo êÂ© pêÂºblico em **[inematds/mentor-nei](https://github.com/inematds/mentor-nei)**: acervo, wiki, regras, diêÂ¡rio e resultados.

## Testar o prêÂ³prio kit

```bash
python3 -m pytest -q tests     # ê¢â â 81 passed
```

## DocumentaêÂ§êÂ£o

- [docs/PLANO.md](docs/PLANO.md): a soluêÂ§êÂ£o por inteiro, as fases, os riscos e as proteêÂ§êÂµes
- [docs/TREINAMENTO.md](docs/TREINAMENTO.md): plano de treinamento em 6 mêÂ³dulos, com rubrica
- [docs/ADAPTAR.md](docs/ADAPTAR.md): transcritores, outras linguagens, outros agentes
- [docs/PILOTO.md](docs/PILOTO.md): roteiro para levar o primeiro especialista real por todas as fases

## Uso responsêÂ¡vel

- Use conteêÂºdo **pêÂºblico** e respeite os termos de cada plataforma.
- O mentor nunca se apresenta como a pessoa nem publica texto em nome dela.
- Para uso educacional e de estudo. Para distribuir o acervo coletado, vocêÂª precisa de autorizaêÂ§êÂ£o de quem o escreveu.

## LicenêÂ§a

MIT. Feito pela comunidade [INEMA.CLUB](https://inema.club).

---

Projeto  - ARCKHÉe