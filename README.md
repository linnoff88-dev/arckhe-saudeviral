ï»¿# saudeviral

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![saudeviral ê¢â¬â Radar SaêÂºde](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O saudeviral êÂ© um sistema que faz, sozinho, vêÂ­deos curtos (9:16) sobre o que os maiores influenciadores de saêÂºde do Brasil disseram nos vêÂ­deos deles: mêÂ©dicos, nutricionistas e psicêÂ³logos com maior audiêÂªncia. Ele assiste aos vêÂ­deos do YouTube por transcriêÂ§êÂ£o, separa os fatos, os nêÂºmeros e as polêÂªmicas, e monta um vêÂ­deo com nêÂºmeros grandes animados, a fonte de cada dado na tela e o Nei comentando (avatar). Tudo êÂ© relatado e atribuêÂ­do, e o que nêÂ£o tem consenso na medicina sai com o carimbo "SEM CONSENSO". NêÂ£o substitui consulta mêÂ©dica. Roda num computador com GPU, com a assinatura do Claude Code e do HeyGen. êâ° o irmêÂ£o do [finviral](https://github.com/linnoff88-dev/finviral) (mesmo motor, outro tema).

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Como funciona

1. **Coleta:** lista os vêÂ­deos dos canais de `canais.json` (sêÂ³ metadados, yt-dlp), baixa o êÂ¡udio e transcreve localmente (ARCKHÉvox, Whisper large-v3).
2. **Roteiro:** o `claude -p` (assinatura, sem API) lêÂª as transcriêÂ§êÂµes e grava trêÂªs arquivos:
   - `base.md`: cada fato ou nêÂºmero, quem disse, o vêÂ­deo e o trecho literal;
   - `roteiro.json`: falas e visuais;
   - `legenda.txt`: o texto para aprovaêÂ§êÂ£o.
3. **ConferêÂªncia (`auto/checar.py`):** confere se cada trecho do `base.md` estêÂ¡ de fato na transcriêÂ§êÂ£o. TambêÂ©m confere se os nêÂºmeros da fala estêÂ£o por extenso, se as imagens existem, se o CTA estêÂ¡ presente e se aparece "NêÂ£o substitui consulta mêÂ©dica". Se reprovar, o roteiro volta uma vez para correêÂ§êÂ£o. Se reprovar de novo, o vêÂ­deo nêÂ£o êÂ© feito.
4. **Avatar:** o HeyGen gera o avatar do Nei pelo estêÂºdio (assinatura, sem API de geraêÂ§êÂ£o). Se falhar, sai a versêÂ£o com a foto e a voz do Nei (Chatterbox).
5. **VêÂ­deo:** o `motor/palco.html` êÂ© renderizado quadro a quadro pelo Playwright, com contadores, carimbo, legenda palavra a palavra e fonte em toda cena. O avatar fica no canto.
6. **PublicaêÂ§êÂ£o:** o vêÂ­deo êÂ© publicado no YouTube **Radar Viral (lives24)** pelo `yt-pubx` (`auto/publicar.sh`) e vai sempre ao bot v3 no Telegram, com o link. Se o avatar falhar, a versêÂ£o com foto sêÂ³ vai ao bot.
7. **SêÂ¡bado e domingo ê¢â¬â o longo 16:9:** depois do curto, sai "A semana explicada" (5 a 7 min, um capêÂ­tulo por influenciador), com as cenas animadas do explicavideo v2 (`motor/longo.html`, `auto/roteiro-longo.md`, `auto/checar.py --longo`, `auto/longo.sh`).

## Agenda (systemd, usuêÂ¡rio)

| Quando | Rodada | O que sai |
|---|---|---|
| Segunda a sexta, 05:00 | `diario` | 40ê¢â¬â60 s com o que eles publicaram ontem e anteontem |
| SêÂ¡bado, 05:00 | `semanal` | 90 s a 2 min: balanêÂ§o da semana + longo 16:9 "A semana explicada" |
| Domingo, 05:00 | `domingo` | ~90 s: os alertas, hêÂ¡bitos e mitos da semana + longo 16:9 |

O horêÂ¡rio êÂ© 05:00 para nêÂ£o disputar a GPU e o HeyGen com o finviral, que roda êÂ s 02:00. O bot v3 sempre recebe uma de trêÂªs coisas: o vêÂ­deo (com o link do lives24), "sem pauta" ou "falhou em X".

```bash
cp systemd/saudeviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now saudeviral-diario.timer saudeviral-semanal.timer saudeviral-domingo.timer
systemctl --user list-timers 'saudeviral-*'
```

## Avulso (fora da agenda)

```bash
auto/rodar.sh diario 2026-10-09                # rodada de um dia especêÂ­fico
SEM_AVATAR=1 SEM_BOT=1 auto/rodar.sh semanal   # teste: sem HeyGen e sem enviar
echo "2026-10-17 diario" >> auto/pular.txt     # pular uma rodada
```

## Influenciadores

A lista fica em `canais.json`, com `"ativo": false` para pausar. A base êÂ© a pesquisa de 10/10/2026 (`pesquisa/influenciadores.md`): Drauzio Varella, Dayan Siebra, Fernando Lemos, Ana Beatriz Barbosa (PodPeople), Patricia Leite, Paulo Muzy, Rossandro Klinjey, Marcio Atalla, Ana Escobar, Lair Ribeiro, Instituto Dr. Barakat, Christian Aguiar e Victor Sorrentino; em 13/10/2026 entraram Juliano Teles, Moacir Rosa, Leiliane Rocha, Daniel Cady e Thiago Castro. A coleta lêÂª sêÂ³ o YouTube; quem êÂ© forte sêÂ³ no Instagram estêÂ¡ listado na pesquisa.

Se aparecer em destaque outro profissional de saêÂºde consolidado, com registro e confiêÂ¡vel, o sistema sugere a inclusêÂ£o na mensagem do bot. Nome emergente nunca entra, e a inclusêÂ£o sêÂ³ acontece com o ok do Nei.

## Regras de cada vêÂ­deo

- Quadro 0 cheio: data dd/mm/aaaa e o fato mais forte.
- SêÂ³ entra fato ou nêÂºmero que estêÂ¡ na transcriêÂ§êÂ£o, com a fonte (canal, data, têÂ­tulo) na tela.
- Tudo relatado e atribuêÂ­do ("segundo ele"). Nada de dose, remêÂ©dio ou dieta como instruêÂ§êÂ£o.
- Tratamento sem consenso cientêÂ­fico leva o carimbo "SEM CONSENSO" ou fica de fora.
- PolêÂ­tica: atribuêÂ­da, sem tomar lado.
- "NêÂ£o substitui consulta mêÂ©dica." em todo vêÂ­deo.
- Fala no tom do Nei ("vocêÂª"), com nêÂºmeros e anos por extenso. Fim: gancho de comentêÂ¡rio e CTA de gestêÂ£o de agentes de IA no ARCKHÉ AI.

## Requisitos

- yt-dlp
- ARCKHÉvox (`~/projetos/ARCKHÉvox`)
- cardshorts (voz Chatterbox `nei`)
- Node com Playwright (`motor/node_modules` ê¢â â link para o do eventosextremospub)
- ffmpeg
- `claude` (Claude Code logado na assinatura)
- Xvfb `:99` e o perfil do HeyGen do explicavideos
- bot v3 (`refazvideo/ferramentas/enviar_bot_v3.mjs`)

LicenêÂ§a MIT. O conteêÂºdo citado pertence aos canais de origem, sempre creditados na tela.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>