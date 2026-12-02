# Kit de exemplos: vídeos com Claude Code + Hyperframes

Cada pasta numerada é um exemplo pronto: um `prompt.md` (o pedido) e os arquivos que ele usa. Você abre a pasta no Claude, cola o pedido e recebe um MP4.

| Pasta | Formato | O que é |
|---|---|---|
| `01-app-duolingo` | 1080x1920, 25 s | app famoso, com ícone e prints reais da App Store |
| `01b-app-spotify`, `01c-app-ifood` | 1080x1920, 25 s | o mesmo pedido para outros dois apps |
| `02-produto-cafe-serra` | 1080x1080, 15 s | seis fotos trocadas no ritmo da música |
| `03-motion-graphic-avaliacoes` | 1920x1080, 8 s | barras animadas com dado real |
| `04-storytelling-cigarra-formiga` | 1920x1080, 50 s | fábula narrada em português |
| `05-video-gravado` | 1920x1080, 16 s | um vídeo gravado para a câmera, editado pelo que é dito |
| `06-cafeteria-fotos-reais` | 1080x1920, 15 s | seis fotos reais, editadas pelo que aparece nelas |

## Instalar (uma vez)

Precisa de [Claude Code](https://claude.com/claude-code), [Node 22.19 ou mais novo](https://nodejs.org), [FFmpeg](https://ffmpeg.org/download.html) e [Git](https://git-scm.com).

```
git clone https://github.com/rmattos/video-editing-claude
cd video-editing-claude
npx hyperframes skills update
npx hyperframes doctor
node baixar-assets.mjs
```

- `npx hyperframes skills update` instala as 6 skills do Hyperframes no seu Claude Code, sem perguntas.
- `npx hyperframes doctor` mostra o que falta no computador. Whisper, TTS e MusicGen são opcionais e não são usados aqui.
- `node baixar-assets.mjs` baixa da App Store do Brasil os ícones e prints dos exemplos 01, 01b, 01c e 03.
- O Hyperframes coleta uso anônimo. Para desligar: `npx hyperframes telemetry disable`. Os pedidos deste kit também dispensam a nota de uso que a skill envia.
- O render pode buscar fontes no Google Fonts e o GSAP num CDN: precisa de internet na primeira vez.

Prefere pedir? Abra a pasta do kit no Claude e cole: *Leia o README deste projeto, instale o Hyperframes e as skills dele e me diga o que falta no meu computador.*

## Rodar um exemplo

1. Abra a pasta do exemplo numa **sessão nova** do Claude Code (as skills só carregam em sessão nova):
   `cd 02-produto-cafe-serra` e depois `claude`
2. Cole o texto de `prompt.md`. Quando terminar, o vídeo está em `renders/`.
3. Assista e peça o que mudar, na mesma conversa. Os exemplos 05 e 06 trazem um `ajuste.md` para experimentar.

Os exemplos 01 a 04 também têm `prompt-detalhado.md`: a mesma encomenda com mais regras, para quem quer controlar cada cena.

## Fazer o seu

Troque os arquivos mantendo os nomes (suas fotos em `assets/fotos/`, sua tabela em `dados.json`, seu texto em `roteiro.txt`) e mude no pedido só o que for diferente.

**A voz.** As narrações em `assets/audio/` (`voz-*.wav` e `par-*.wav`) são sintéticas e já vêm prontas. Se mudar o texto, troque a narração:

- **Com a sua voz:** grave cada frase no celular, salve em WAV ou MP3 e use o nome do seu arquivo no pedido. É o caminho mais simples.
- **Com voz sintética local, de graça:** precisa de Python. No Linux ou Mac:
  ```
  python3 -m venv ~/.venvs/kokoro
  ~/.venvs/kokoro/bin/pip install kokoro-onnx soundfile
  export HYPERFRAMES_PYTHON=~/.venvs/kokoro/bin/python
  npx hyperframes tts "Sua frase aqui." --lang pt-br --voice pm_alex -o voz-1.wav
  ```
  A primeira vez baixa um modelo de cerca de 340 MB. Ouça antes de usar: a voz `pf_dora`, por exemplo, puxa para o sotaque de Portugal.

## Se algo não funcionar

O Hyperframes lança versões novas quase todo dia. Este kit foi testado com a **0.10.4**. Se um pedido quebrar numa versão futura, volte para ela:

```
npx hyperframes@0.10.4 skills update
```

e acrescente ao pedido: *Use o Hyperframes na versão 0.10.4.*

## O que é real e o que é do kit

- Apps (Duolingo, Spotify, iFood, Nubank): nomes, notas e contagens de avaliação vêm da App Store do Brasil, consultada em 28/09/2026. Ícones e prints são material público da loja e pertencem aos donos. O pedido inclui o selo "Demonstração não oficial, sem vínculo com o app". Não sugira parceria e confira os termos antes de publicar algo comercial.
- Os prints e ícones mudam quando o app atualiza a loja (em 30/11/2026, o ícone do Duolingo era um temático, amarelo). O mapa "print-N mostra tal coisa" vale para 28/09/2026: abra os arquivos baixados e ajuste o pedido se a ordem mudou.
- Café Serra é uma marca fictícia. No 02, as seis imagens são ilustrações vetoriais. No 06, são fotos reais em CC0 (Wikimedia Commons), recortadas, com os logotipos do moedor removidos; autores e links em `06-cafeteria-fotos-reais/assets/fotos/creditos.json`.
- No 05, o vídeo e as capas são do canal [@roger_mattos](https://www.youtube.com/@roger_mattos), só para praticar: troque pelo seu vídeo. A transcrição (`palavras.json`) é automática e está com os erros originais, de propósito; só a saudação foi corrigida para "Fala, builders!". Para a sua, exporte a legenda do YouTube Studio e avise no pedido que ela é por frase.
- A fábula "A cigarra e a formiga" é de Esopo (domínio público); o texto de `roteiro.txt` é uma recontagem.
- As narrações foram geradas com Kokoro, voz `pm_alex`.
- As quatro trilhas são originais, sintetizadas para o kit, sem direitos de terceiros. O código que gerou imagens e música está em `_fontes`.
- `dados.json`: avaliações totais da loja BR (todas as versões) e nota média. Os números mudam com o tempo.

## O que foi testado

Em 30/11 e 01/12/2026, no Linux (WSL2), com Node 26.14 e Hyperframes 0.10.4, salvo onde a tabela diz outra versão. Nada foi testado no Windows nem no Mac.

| Item | Resultado |
|---|---|
| `npx hyperframes@0.10.4 skills update` numa pasta pessoal limpa | 6 skills instaladas em 10 s, sem perguntas |
| `node baixar-assets.mjs` | baixou tudo. Os prints 3 e 4 do Duolingo têm arquivos novos na loja, com o mesmo conteúdo |
| `02-produto-cafe-serra/prompt.md` | vídeo pronto e conferido em 9 min, 0 erros no check |
| `01-app-duolingo/prompt.md` | vídeo pronto e conferido em 13 min, 0 erros no check com a área segura do Reels (para TikTok e Shorts sobram avisos) |
| `03-motion-graphic-avaliacoes/prompt.md` | vídeo pronto e conferido em 7 min, 0 erros no check |
| `04-storytelling-cigarra-formiga/prompt.md` | vídeo pronto e conferido em 12 min, 0 erros no check |
| `05-video-gravado/prompt.md` | vídeo pronto e conferido em 22 min, 0 erros no check; a fala inteira foi conferida por Whisper |
| `06-cafeteria-fotos-reais/prompt.md` | rodado em 01/12 com o Hyperframes 0.10.6: vídeo pronto e conferido em 36 min, numa máquina sem placa de vídeo, 0 erros no check. Uns 10 min foram espera por uma segunda revisão que só existia no teste |
| `05` e `06`, `ajuste.md` | rodados numa sessão nova, sobre o projeto já pronto: o ajuste do 06 levou 5 min e o do 05 (versão em pé) levou 21 min, com Node 22.23 e Hyperframes 0.10.6, 0 erros no check |
| Narrações (20 arquivos) | transcritas por Whisper: 18 iguais ao texto. No 04, `par-2` saiu "Vem a cantar" (texto: "Venha cantar") e `par-3` saiu "nenhum único" (texto: "nem um único"), o que pode ser da transcrição. Volume em -16 LUFS. O sotaque não foi conferido de ouvido |
| Voz sintética local | `pip install kokoro-onnx soundfile` e `tts --voice pm_alex` funcionaram num ambiente Python limpo |

As rodadas usaram o pedido curto, num agente novo do Claude Code que não tinha a quem perguntar: numa sessão normal ele pode fazer perguntas. Depois delas, os pedidos receberam ajustes pequenos e não foram rodados de novo: 01 (texto do selo), 02 (mídia em `assets/` e tempos dos textos), 03 (fonte na tela por mais tempo) e 04 (legendas de uma linha e narração em WAV).

**Ainda não rodados na 0.10.4:** os pedidos 01b e 01c, todos os `prompt-detalhado.md` e o pedido de instalação em texto.
