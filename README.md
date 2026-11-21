# saudeviral

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![saudeviral â€” Radar SaÃºde](guia/assets/banner.jpg)](https://inematds.github.io/saudeviral/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O saudeviral Ã© um sistema que faz, sozinho, vÃ­deos curtos (9:16) sobre o que os maiores influenciadores de saÃºde do Brasil disseram nos vÃ­deos deles: mÃ©dicos, nutricionistas e psicÃ³logos com maior audiÃªncia. Ele assiste aos vÃ­deos do YouTube por transcriÃ§Ã£o, separa os fatos, os nÃºmeros e as polÃªmicas, e monta um vÃ­deo com nÃºmeros grandes animados, a fonte de cada dado na tela e o Nei comentando (avatar). Tudo Ã© relatado e atribuÃ­do, e o que nÃ£o tem consenso na medicina sai com o carimbo "SEM CONSENSO". NÃ£o substitui consulta mÃ©dica. Roda num computador com GPU, com a assinatura do Claude Code e do HeyGen. Ã‰ o irmÃ£o do [finviral](https://github.com/inematds/finviral) (mesmo motor, outro tema).

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/saudeviral/guia/**

## Como funciona

1. **Coleta:** lista os vÃ­deos dos canais de `canais.json` (sÃ³ metadados, yt-dlp), baixa o Ã¡udio e transcreve localmente (inemavox, Whisper large-v3).
2. **Roteiro:** o `claude -p` (assinatura, sem API) lÃª as transcriÃ§Ãµes e grava trÃªs arquivos:
   - `base.md`: cada fato ou nÃºmero, quem disse, o vÃ­deo e o trecho literal;
   - `roteiro.json`: falas e visuais;
   - `legenda.txt`: o texto para aprovaÃ§Ã£o.
3. **ConferÃªncia (`auto/checar.py`):** confere se cada trecho do `base.md` estÃ¡ de fato na transcriÃ§Ã£o. TambÃ©m confere se os nÃºmeros da fala estÃ£o por extenso, se as imagens existem, se o CTA estÃ¡ presente e se aparece "NÃ£o substitui consulta mÃ©dica". Se reprovar, o roteiro volta uma vez para correÃ§Ã£o. Se reprovar de novo, o vÃ­deo nÃ£o Ã© feito.
4. **Avatar:** o HeyGen gera o avatar do Nei pelo estÃºdio (assinatura, sem API de geraÃ§Ã£o). Se falhar, sai a versÃ£o com a foto e a voz do Nei (Chatterbox).
5. **VÃ­deo:** o `motor/palco.html` Ã© renderizado quadro a quadro pelo Playwright, com contadores, carimbo, legenda palavra a palavra e fonte em toda cena. O avatar fica no canto.
6. **PublicaÃ§Ã£o:** o vÃ­deo Ã© publicado no YouTube **Radar Viral (lives24)** pelo `yt-pubx` (`auto/publicar.sh`) e vai sempre ao bot v3 no Telegram, com o link. Se o avatar falhar, a versÃ£o com foto sÃ³ vai ao bot.
7. **SÃ¡bado e domingo â€” o longo 16:9:** depois do curto, sai "A semana explicada" (5 a 7 min, um capÃ­tulo por influenciador), com as cenas animadas do explicavideo v2 (`motor/longo.html`, `auto/roteiro-longo.md`, `auto/checar.py --longo`, `auto/longo.sh`).

## Agenda (systemd, usuÃ¡rio)

| Quando | Rodada | O que sai |
|---|---|---|
| Segunda a sexta, 05:00 | `diario` | 40â€“60 s com o que eles publicaram ontem e anteontem |
| SÃ¡bado, 05:00 | `semanal` | 90 s a 2 min: balanÃ§o da semana + longo 16:9 "A semana explicada" |
| Domingo, 05:00 | `domingo` | ~90 s: os alertas, hÃ¡bitos e mitos da semana + longo 16:9 |

O horÃ¡rio Ã© 05:00 para nÃ£o disputar a GPU e o HeyGen com o finviral, que roda Ã s 02:00. O bot v3 sempre recebe uma de trÃªs coisas: o vÃ­deo (com o link do lives24), "sem pauta" ou "falhou em X".

```bash
cp systemd/saudeviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now saudeviral-diario.timer saudeviral-semanal.timer saudeviral-domingo.timer
systemctl --user list-timers 'saudeviral-*'
```

## Avulso (fora da agenda)

```bash
auto/rodar.sh diario 2026-10-09                # rodada de um dia especÃ­fico
SEM_AVATAR=1 SEM_BOT=1 auto/rodar.sh semanal   # teste: sem HeyGen e sem enviar
echo "2026-10-17 diario" >> auto/pular.txt     # pular uma rodada
```

## Influenciadores

A lista fica em `canais.json`, com `"ativo": false` para pausar. A base Ã© a pesquisa de 10/10/2026 (`pesquisa/influenciadores.md`): Drauzio Varella, Dayan Siebra, Fernando Lemos, Ana Beatriz Barbosa (PodPeople), Patricia Leite, Paulo Muzy, Rossandro Klinjey, Marcio Atalla, Ana Escobar, Lair Ribeiro, Instituto Dr. Barakat, Christian Aguiar e Victor Sorrentino; em 13/10/2026 entraram Juliano Teles, Moacir Rosa, Leiliane Rocha, Daniel Cady e Thiago Castro. A coleta lÃª sÃ³ o YouTube; quem Ã© forte sÃ³ no Instagram estÃ¡ listado na pesquisa.

Se aparecer em destaque outro profissional de saÃºde consolidado, com registro e confiÃ¡vel, o sistema sugere a inclusÃ£o na mensagem do bot. Nome emergente nunca entra, e a inclusÃ£o sÃ³ acontece com o ok do Nei.

## Regras de cada vÃ­deo

- Quadro 0 cheio: data dd/mm/aaaa e o fato mais forte.
- SÃ³ entra fato ou nÃºmero que estÃ¡ na transcriÃ§Ã£o, com a fonte (canal, data, tÃ­tulo) na tela.
- Tudo relatado e atribuÃ­do ("segundo ele"). Nada de dose, remÃ©dio ou dieta como instruÃ§Ã£o.
- Tratamento sem consenso cientÃ­fico leva o carimbo "SEM CONSENSO" ou fica de fora.
- PolÃ­tica: atribuÃ­da, sem tomar lado.
- "NÃ£o substitui consulta mÃ©dica." em todo vÃ­deo.
- Fala no tom do Nei ("vocÃª"), com nÃºmeros e anos por extenso. Fim: gancho de comentÃ¡rio e CTA de gestÃ£o de agentes de IA no inema.club.

## Requisitos

- yt-dlp
- inemavox (`~/projetos/inemavox`)
- cardshorts (voz Chatterbox `nei`)
- Node com Playwright (`motor/node_modules` â†’ link para o do eventosextremospub)
- ffmpeg
- `claude` (Claude Code logado na assinatura)
- Xvfb `:99` e o perfil do HeyGen do explicavideos
- bot v3 (`refazvideo/ferramentas/enviar_bot_v3.mjs`)

LicenÃ§a MIT. O conteÃºdo citado pertence aos canais de origem, sempre creditados na tela.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>