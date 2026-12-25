<h1 align="center">Tekken 5 — port nativo para PC</h1>

<p align="center"><i>Tekken 5 (PS2, NTSC-U SLUS-21059): port nativo para PC por recompilação estática, com o motor PS2 próprio do projeto. Gera a partir da sua ISO. Beta.</i></p>

<p align="center">
  <a href="https://github.com/otavix010/tekken-5-pc/commits/main"><img alt="Última atualização" src="https://img.shields.io/github/last-commit/otavix010/tekken-5-pc?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o"></a>
  <a href="https://github.com/otavix010/otavix-launcher/releases/latest"><img alt="Baixar o Otavix Launcher" src="https://img.shields.io/badge/Otavix%20Launcher-baixar-b00020"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-0078d4">
  <img alt="Linux / SteamOS: beta" src="https://img.shields.io/badge/Linux%20%2F%20SteamOS-beta-e0a000">
</p>

<p align="center">
  <a href="#o-que-é">O que é</a> ·
  <a href="#estado-atual-beta">Estado atual: beta</a> ·
  <a href="#opções">Opções</a> ·
  <a href="#plataformas">Plataformas</a> ·
  <a href="#requisitos">Requisitos</a> ·
  <a href="#desempenho-medido">Desempenho</a> ·
  <a href="#como-gerar">Como gerar</a> ·
  <a href="#perguntas-frequentes">Perguntas frequentes</a> ·
  <a href="#como-funciona">Como funciona</a> ·
  <a href="#english-summary">English</a>
</p>

> **Projeto de fãs, sem fins lucrativos.** *Tekken* é marca registrada da Bandai Namco Entertainment; este projeto não tem relação com a Bandai Namco. Este repositório **não contém o jogo**: você precisa da **sua própria cópia** do DVD (a versão americana, **SLUS-21059**).

> [!IMPORTANT]
> **Para jogar, baixe o [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** Ele baixa este port, pede a sua ISO, gera o jogo no seu PC e o mantém atualizado. Para relatar um problema ou pedir algo, use **"Reportar problema"** na página do jogo no launcher: o relatório já vai com o log e as configurações, e é por ele que as correções saem mais rápido.
>
> **To play, download the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** It downloads this port, asks for your ISO, makes the game on your PC and keeps it updated. To report a problem or ask for something, use **"Report a problem"** on the game's page in the launcher: the report carries the log and the settings, and that is how fixes come out fastest.

[English summary below](#english-summary)

## O que é

Um port **nativo** do *Tekken 5* (PlayStation 2, 2005) para Windows. Não é um emulador: o código do jogo é **traduzido para C++ e compilado** para x86-64 (recompilação estática), com o motor PS2 próprio do projeto (Otavix).

Como o código do jogo não pode ser distribuído, **o seu PC gera e compila a parte do jogo a partir da sua ISO**. Um comando só faz tudo.

## Estado atual: beta

O jogo roda do começo: vídeo de abertura, tela de título, menus, **Story Battle** (lutas, pausa, K.O., replay, "Continue?") e a demonstração com os rankings, **a 60 FPS num PC atual** (testado num Ryzen 7 9800X3D). A parte gráfica do console (GS) roda na placa de vídeo (OpenGL 4.3). Os microprogramas de geometria do VU1 são traduzidos para C++ na sua máquina (a etapa "VU1" do gerador).

É a primeira versão: o jogo ainda não foi jogado até o fim no port, e os outros modos (Arcade History com os Tekken antigos, Devil Within e os demais) ainda não foram testados. Relate pelo launcher o que encontrar.

## Opções

Pelo [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest), no menu de opções do jogo: janela ou **tela cheia** (no jogo, F11 ou Alt+Enter alternam), tamanho da janela, **resolução interna (1x, 2x ou 4x)**, escalonador (**bilinear, AMD FSR 1 ou NVIDIA Image Scaling**) e a nitidez dele, anti-serrilhamento **FXAA** e predefinições. A imagem fica em 4:3 (tela larga e modo 30 FPS ainda não existem neste jogo). Sem o launcher, as mesmas opções são variáveis de ambiente: `PS2X_TELA_CHEIA=1`, `PS2X_JANELA_TAM=1920x1080`, `PS2X_RESOLUCAO=1|2|4`, `PS2X_ESCALA=nenhum|bilinear|fsr|nis`, `PS2X_NITIDEZ_PCT=0..100`, `PS2X_FXAA=1`.

## Teclado e mouse

O teclado e o mouse funcionam junto com o controle. As teclas são trocadas na página **Controles** do
[Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest), que também liga ou desliga o teclado e o mouse e ajusta a sensibilidade. Teclas padrão:

| Botão do PlayStation 2 | Tecla padrão |
|---|---|
| Analógico esquerdo | W A S D |
| Analógico direito | mouse (ou I J K L) |
| Direcional | setas |
| X | Espaço ou X |
| Bola | C ou Esc |
| Quadrado | botão esquerdo do mouse ou Z |
| Triângulo | botão direito do mouse ou V |
| L1 / R1 | Q / E |
| L2 / R2 | Shift esquerdo / Shift direito |
| L3 / R3 | F / botão do meio do mouse |
| START / SELECT | Enter / Tab |

Num jogo de luta vale trocar as teclas para o seu jeito na página **Controles**. O ponteiro do mouse só fica preso na janela depois da primeira tecla do jogo; Alt+Tab solta. F10 (medidor de desempenho), F11 e Alt+Enter (tela cheia) continuam sendo atalhos do port. Sem o launcher: `PS2X_TECLADO=0|1`, `PS2X_MOUSE=0|1`, `PS2X_MOUSE_SENS=5..200` e `PS2X_TECLAS="cross=space;square=mouse1 j;lstick_up=w"` (botão=teclas, separados por `;`).

## Salvar e carregar o estado (save state)

Além do save do próprio jogo (cartão de memória), dá para salvar o momento exato e voltar a ele, como nos emuladores, em 9 espaços:

- **Teclado:** F5 salva, F8 carrega, F6 e F7 trocam o espaço.
- **Controle:** segure **Select** e aperte **RB** para salvar, **LB** para carregar, e esquerda/direita no direcional para trocar o espaço. O Select usado nessas combinações não chega ao jogo; sozinho, ele funciona normalmente.

Um aviso curto na tela confirma ("Estado salvo no espaço 3"). Não dá para salvar durante um vídeo; o aviso diz quando. Os estados ficam em `estados\` na pasta do port e valem só para a mesma versão do port: depois de uma atualização, os estados antigos são recusados (os saves do cartão continuam valendo). Carregar um estado não volta o cartão de memória no tempo. Desligar: na página **Controles** do launcher, ou `PS2X_ESTADOS=0`.

## Plataformas

| | **Windows** | **Linux / SteamOS** |
|---|---|---|
| Situação | **beta** (este port) | **beta** (pelo Proton) |
| Como jogar | pelo launcher, ou `gerar.cmd` e `jogar.cmd` | pelo launcher (versão Linux), ou `scripts/linux/gerar.sh --iso <sua ISO>` e `jogar.sh` |

## Requisitos

- **Windows 10/11 64 bits**, com o **Visual Studio 2022 Build Tools** (C++ e CMake; o comando está em [Como gerar](#como-gerar)). O launcher confere isso para você.
- A **sua ISO** do *Tekken 5*, na versão americana (NTSC-U) (**SLUS-21059**). O gerador confere o executável e o código do jogo e, se não baterem, diz se é outra edição (outra região ou versão) ou o mesmo disco modificado.
- **Memória:** o gerador usa uns 3 GB de RAM por compilação em paralelo e escolhe o paralelismo pela memória livre; com pouca RAM funciona, só demora mais.
- **Disco:** uns 15 GB livres para os arquivos do disco, o código traduzido e a compilação.
- **AVX2 não é obrigatório**: o gerador detecta a CPU e usa as bibliotecas AVX2 ou SSE4.

## Desempenho medido

FPS de jogo, no motor 0.1.30, em resolução interna 1x (quadros que o jogo de fato produz, contados no motor). **Só colocamos o que foi medido**; as demais máquinas ainda não foram testadas com este jogo.

| Máquina | CPU | GPU | FPS |
|---|---|---|---|
| **PC 1** | Ryzen 7 9800X3D | RTX 5080 | 58 a 60 (lutas do Story Battle, 1x) |
| **PC 2** | Core i5-11400F | RX 9060 XT | não medido |
| **Notebook** | Core i5-10300H (4/8) | GTX 1650 | não medido |
| **Portátil** | Legion Go S (Linux) | Radeon 780M | roda pelo Proton (gerado do zero, jogado, save state salva e carrega): 60 nas lutas, com limite de 10 W |

## Problemas conhecidos

- Primeira versão: o jogo ainda não foi jogado até o fim no port; os modos extras não foram testados.
- Sem tela larga (16:9) e sem modo 30 FPS por enquanto.
- Esta é a **versão americana (NTSC-U)** apenas (SLUS-21059); outras regiões e versões são recusadas pelo gerador, com o motivo.

## Como gerar

### Pelo Otavix Launcher

O [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest) lista este port: ele baixa o port, pede a ISO, gera o jogo e abre.

### À mão

**1. O que você precisa ter:** a sua cópia do *Tekken 5* **americano** (SLUS-21059, "Tekken 5 (USA)") como imagem **.iso** do DVD (ou .bin/.img de setores brutos). O gerador confere o executável e o código do jogo pelo hash: outras versões não servem, porque o mapa de funções é o da americana.

**2. Instale as ferramentas (uma vez só)**, num terminal:
```
winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.CMake.Project --add Microsoft.VisualStudio.Component.VC.Llvm.Clang --includeRecommended"
```
O resto o gerador baixa sozinho: o motor do port (pacote pronto, conferido pelo SHA-256) e o FFmpeg (LGPL). Não precisa de Python nem de Git.

**3. Baixe este repositório** (botão *Code > Download ZIP*, ou `git clone`) e extraia numa pasta **sem espaços no caminho**, por exemplo `C:\tekken-5`. Deixe uns 15 GB livres nesse disco.

**4. Clique duas vezes em `gerar.cmd`** e escolha a ISO. Ele:
- confere a ISO e extrai os arquivos do disco para `trabalho\disc`;
- baixa o motor do port (pacote pronto, conferido pelo SHA-256);
- descomprime o código do jogo do arquivo `TK5DATA3.BIN` do seu disco e confere o resultado;
- traduz o código do jogo e os microprogramas do VU1 para C++ (só no seu PC);
- compila o código do jogo (de 5 a 30 minutos, conforme o PC; precisa de 16 GB de RAM ou mais).

**5. Jogue com `jogar.cmd`.** O jogo lê os arquivos de `trabalho\disc` e a ISO no lugar onde ela estava na geração (se mudar a ISO de lugar, rode `gerar.cmd -RefazerDe 2`).

Depois de atualizar o port, `gerar.cmd -RefazerDe 3` baixa o motor novo, retraduz e recompila sem extrair o disco de novo.

## Perguntas frequentes

**Este repositório tem o jogo?** Não. Você precisa da sua própria cópia do DVD; o gerador monta o port no seu PC a partir da sua ISO.

**Roda no Linux ou no SteamOS?** Sim, em beta, pelo Proton. Use o GE-Proton (testado: GE-Proton 11; outros Proton podem funcionar, mas não foram testados), instalado na Steam, e abra a Steam uma vez; depois use o launcher (versão Linux) ou gere com `scripts/linux/gerar.sh --iso <sua ISO>` e jogue com `jogar.sh`. Na primeira vez o gerador baixa as ferramentas de compilação (o LLVM e o SDK do Windows); quem já gerou um port do *God of War: Ascension* ou de PSP não baixa de novo. Testamos num portátil com Linux (Legion Go S): gera do zero, joga e o save state salva e carrega.

**O gerador disse "executável modificado", "edição diferente" ou que o código descomprimido não é o esperado. E agora?** "Edição diferente" é outra região ou versão do disco; "executável modificado" ou código diferente é o mesmo disco com arquivos alterados (patch, tradução, hack ou ISO danificada). Use uma cópia original sem modificações (SLUS-21059).

**Saiu uma atualização do port. O que faço?** Atualize pelo launcher e gere de novo (`gerar.cmd -RefazerDe 3` à mão): ele baixa o motor novo, retraduz e recompila sem extrair o disco de novo.

**Onde relato um problema?** No launcher, em **"Reportar problema"** na página do jogo.

## Como funciona

- **O motor** (tradutor MIPS R5900 → C++ e runtime: GS, VU1, DMA, IOP, áudio SPU2, cartão de memória) é próprio do projeto e vem pronto (bibliotecas compiladas); o seu PC só traduz e compila o código do jogo.
- **O código do jogo fica comprimido no disco.** O executável do DVD (`SLUS_210.59`) é só um carregador: ao rodar, ele descomprime o código do jogo do `TK5DATA3.BIN` para a memória. O gerador faz a mesma descompressão no seu PC (o formato está descrito no `gerar.ps1`), confere o resultado pelo SHA-1 e traduz esse código; o jogo continua descomprimindo sozinho ao rodar, como no console.
- **O mapa de funções** (`jogo\ghidra_funcoes.csv`) veio de uma análise com o [Ghidra](https://ghidra-sre.org/) e a extensão ghidra-emotionengine-reloaded: são só endereços e nomes, nada do código do jogo. `jogo\entradas_extra.txt` lista funções chamadas só por ponteiro e alvos de tabelas de salto que a análise não marcou.
- **A receita do VU1** (`jogo\vu1_receita.json`) diz onde os microprogramas de geometria ficam no código descomprimido (offsets e tamanhos, conferidos por SHA-1) e como montar a memória de código do VU1.
- **O ritmo do jogo** segue o relógio do PC (`PS2X_RELOGIO_REAL=1` no `jogo\jogo.json`). A geometria do VU1 roda na mesma thread do jogo (`PS2X_MTVU=0`): o Tekken para o VIF1 centenas de vezes por quadro, e numa thread separada isso não rendia mais.

## Licença e créditos

- **O nosso código** (`gerar.ps1`, `gerar.cmd`): [MIT](LICENSE); os avisos do motor e de marcas estão em [AVISOS.md](AVISOS.md).
- **O motor do port** (pacote `otx-motor-ps2`, baixado pronto pelo gerador) não é coberto pela licença MIT; os avisos de terceiros dele (raylib e glfw: zlib; FFmpeg: LGPL, DLLs à parte) estão no `TERCEIROS.txt` do pacote.
- O NIS vem do [NVIDIA Image Scaling SDK](https://github.com/NVIDIAGameWorks/NVIDIAImageScaling) (MIT) e o FSR 1 do [AMD FidelityFX FSR](https://github.com/GPUOpen-Effects/FidelityFX-FSR) (MIT).
- O ícone vem da capa do jogo no [libretro-thumbnails](https://github.com/libretro-thumbnails/Sony_-_PlayStation_2).
- *Tekken* é marca registrada da Bandai Namco Entertainment. Este é um projeto de fãs, sem fins lucrativos, sem relação com a Bandai Namco nem endossado por ela.

**Como é feito:** o Otavix é um projeto de fãs, sem fins lucrativos, desenvolvido com a ajuda de assistentes de IA (Claude, da Anthropic), que escrevem e testam boa parte do código sob a direção do autor. Cada versão passa por testes antes de ser publicada, e os reports dos jogadores entram no mesmo ciclo.

## English summary

A **native PC port** of *Tekken 5* (PlayStation 2, 2005) made by **static recompilation** with the project's own PS2 engine. **Beta, first release.** It runs from the start (intro video, title screen, menus, Story Battle fights with pause, K.O., replay and "Continue?", and the attract demo with the rankings) at **60 FPS on a current PC**; it has not been played to the end in the port yet, and the extra modes (Arcade History, Devil Within and the rest) have not been tested. The console's graphics chip (GS) runs on your GPU (OpenGL 4.3). **Save states** in 9 slots: F5 saves, F8 loads, F6/F7 change the slot (controller: hold Select + RB / LB / D-pad left-right); they work only with the same port version. Options in the launcher: window or fullscreen (F11 / Alt+Enter), window size, internal resolution (1x, 2x or 4x), upscaler (bilinear, AMD FSR 1, NVIDIA Image Scaling) and sharpness, FXAA. The picture stays 4:3 (no widescreen or 30 FPS mode yet). Keyboard and mouse work alongside the controller.

**Platforms:** Windows 10/11, and Linux / SteamOS in beta through Proton (tested with GE-Proton 11; other Proton versions may work but were not tested; install it in Steam, then use the Linux launcher or `scripts/linux/gerar.sh --iso <your ISO>` and `jogar.sh`). **Easiest: the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).**

**Bring your own game**: no game code or data here, only the function map (addresses), translation settings and the VU1 "recipe" (offsets and sizes). The disc's executable is only a loader; the game code is compressed in `TK5DATA3.BIN`, and the generator unpacks it from your disc and checks it by SHA-1 before translating. You need the **US** release (SLUS-21059, Redump "Tekken 5 (USA)") as an **.iso**. Install Visual Studio 2022 Build Tools with C++, CMake and Clang (commands above), download this repository to a path without spaces with about 15 GB free, double-click **`gerar.cmd`** (it checks your ISO, extracts the disc files, downloads the prebuilt engine package (no Git needed), translates the game code on your PC and builds it, in 5 to 30 minutes; 16 GB of RAM needed), then play with **`jogar.cmd`**.

License: our scripts are MIT; the engine package is not covered by it, and its third-party notices are in its `TERCEIROS.txt`. *Tekken* is a trademark of Bandai Namco Entertainment; this is a non-commercial fan project, not affiliated with or endorsed by Bandai Namco.

**How it is made:** Otavix is a non-profit fan project developed with the help of AI assistants (Anthropic's Claude), which write and test much of the code under the author's direction. Every release is tested before it is published, and player reports feed the same loop.
