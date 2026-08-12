# DaVinci Resolve Audio Fix on Linux using PipeWire / Pro Audio
> **DaVinci Resolve sem Áudio no Linux — Solução com PipeWire / Pro Audio**

[![Language: EN](https://img.shields.io/badge/Language-English-blue.svg)](#english) [![Language: PT-BR](https://img.shields.io/badge/Language-Portugu%C3%Aas-green.svg)](#português)

---

## English

### 📌 Problem Description
DaVinci Resolve launches normally and video playback works, but:
- **There is no audio output**.
- **Fairlight** audio meters do not move.
- Audio is completely silent or muted.

> **⚠️ Important Format Limitation (Linux):**  
> The **free version of DaVinci Resolve on Linux does not support AAC audio codecs** natively (due to licensing restrictions). If your media files use AAC audio (common in `.mp4` and `.mov` recordings from phones or screen recorders), Resolve will import them as **video-only** or with silent audio tracks, regardless of your system's PipeWire settings.

#### 🛠️ Solutions for AAC Audio Files

##### Option A: Using Shutter Encoder (GUI - Recommended)
**Shutter Encoder** is a free, powerful open-source video converter for Linux:
1. Open **Shutter Encoder**.
2. **Convert Audio to ALAC (Lossless Audio):**
   - Under *Choose function*, select **Sound conversions → ALAC**.
   - Keep the original video container or convert the audio stream while retaining original video quality.
3. **Or Transcode to Editing Formats (DNxHR):**
   - Under *Choose function*, select **Editing codecs → DNxHR** (or **ProRes**).
   - Under *Audio settings*, set the codec to **PCM 16-bit / 24-bit**.
   - This creates production-ready video files fully compatible with Linux DaVinci Resolve.

##### Option B: Using FFmpeg (Command Line)
Convert the audio stream to PCM (WAV) without re-encoding the video stream:
```bash
ffmpeg -i input.mp4 -c:v copy -c:a pcm_s16le output.mov
```

---

#### Tested System Environment
- **OS:** Arch Linux / Manjaro based
- **Desktop Environment:** KDE Plasma
- **Sound Server:** PipeWire + WirePlumber
- **Audio Codec:** Onboard Realtek ALC662 (Ryzen HD Audio Controller)
- **Software:** DaVinci Resolve

---

### 🔍 Cause
By default, the sound card may be set to a simple stereo profile (`output:analog-stereo`). In this setup, PipeWire only exposes a single *Sink* (output) and no *Sources* (inputs):

```text
Sinks:
  Ryzen HD Audio Controller Analog Stereo
Sources:
  [empty]
```

DaVinci Resolve's audio engine requires an interface with mapped input and output channels. Switching the card profile to **Pro Audio** forces PipeWire to expose full I/O endpoints, allowing Resolve to initialize its ALSA/PipeWire subsystem properly.

---

### 🛠️ Step-by-Step Fix

#### 1. Find Your Sound Card Identifier
Run in your terminal:
```bash
pactl list cards short
```
*Example output:*
```text
0 alsa_card.pci-0000_07_00.6 module-alsa-card.c
```
> **⚠️ Note:** PCI addresses (`alsa_card.pci-0000_07_00.6`) vary by hardware. **Do not copy blindly**; use the ID returned on your system.

#### 2. Check if `pro-audio` Profile is Available
Run:
```bash
pactl list cards
```
Locate your sound card and look under the `Profiles:` section. Make sure `pro-audio` is listed:
```text
Profiles:
  output:analog-stereo+input:analog-stereo: Analog Stereo Duplex
  output:analog-stereo: Analog Stereo Output
  input:analog-stereo: Analog Stereo Input
  pro-audio: Pro Audio (sinks: 1, sources: 2)
```

#### 3. Enable Pro Audio Profile
Using the card ID obtained from **Step 1**, run:
```bash
pactl set-card-profile "alsa_card.pci-0000_07_00.6" pro-audio
```
*(Replace `"alsa_card.pci-0000_07_00.6"` with your actual card ID)*.

#### 4. Confirm the Change
Run:
```bash
wpctl status
```
**Before change:**
```text
Audio
├─ Sinks:
│  * 51. Ryzen HD Audio Controller Analog Stereo
└─ Sources:
```

**After changing to Pro Audio:**
```text
Audio
├─ Sinks:
│  * 55. Ryzen HD Audio Controller Pro
└─ Sources:
   * 67. Ryzen HD Audio Controller Pro
     76. Ryzen HD Audio Controller Pro 2
```
> 🎯 **Key Point:** System now has active *Sources* available.

#### 5. Relaunch DaVinci Resolve
Close DaVinci Resolve completely and launch it as a **regular user**:
```bash
/opt/resolve/bin/resolve
```
> **⚠️ Important:** NEVER run DaVinci Resolve using `sudo`.

#### 6. Verify Audio in Resolve
1. Go to **Preferences → System → Video and Audio I/O**.
2. Check **Playback processing buffer size**. If the engine initialized correctly, latency will show a non-zero value (e.g., `9.5 ms`).
3. Open a project with audio and check the **Fairlight** tab. VU meters should respond and audio should play normally.

---

### 💡 How It Works Under the Hood
When set to `pro-audio`, PipeWire exposes direct routing for input and output channels (`playback` and `capture`):
```text
PipeWire ALSA [resolve]

output_FR > ALC662 rev3 Analog:playback_AUX1 [active]
output_FL > ALC662 rev3 Analog:playback_AUX0 [active]

input_FR  < ALC662 rev3 Analog:capture_AUX1 [active]
input_FL  < ALC662 rev3 Analog:capture_AUX0 [active]
```

---

### 🔄 How to Revert
To switch back to the default stereo profile:
```bash
pactl set-card-profile "alsa_card.pci-0000_07_00.6" output:analog-stereo+input:analog-stereo
```

---

### 🚫 Unnecessary Steps (What NOT to do)
- ❌ Changing Desktop Environment (e.g., KDE to GNOME).
- ❌ Creating or modifying `.asoundrc` / `asound.conf`.
- ❌ Running DaVinci Resolve as `root` / `sudo`.
- ❌ Replacing sound server (PipeWire to PulseAudio/JACK).
- ❌ Manual ALSA configuration tweaks.

---

### ⚡ Quick Cheatsheet (EN)
```bash
# 1. Identify sound card ID
pactl list cards short

# 2. Check supported profiles
pactl list cards

# 3. Enable Pro Audio profile
pactl set-card-profile "YOUR_CARD_NAME" pro-audio

# 4. Check if Sinks and Sources are active
wpctl status

# 5. Launch Resolve as regular user
/opt/resolve/bin/resolve

# Bonus: Convert AAC to PCM using FFmpeg
ffmpeg -i input.mp4 -c:v copy -c:a pcm_s16le output.mov
```

---

## Português

### 📌 Descrição do Problema
O DaVinci Resolve inicia normalmente e a reprodução de vídeo funciona, mas:
- **Não há saída de áudio**.
- Os medidores do **Fairlight** não se movimentam.
- O áudio fica completamente mudo ou inativo.

> **⚠️ Atenção sobre limitação de formato no Linux:**  
> A versão **gratuita do DaVinci Resolve no Linux não tem suporte nativo ao codec de áudio AAC** (devido a restrições de licenciamento). Se os seus arquivos de mídia utilizam áudio em AAC (muito comum em gravações `.mp4` e `.mov` de celulares ou gravadores de tela), o Resolve importará o arquivo **apenas como vídeo** ou com a faixa de áudio em silêncio, independente da configuração do PipeWire no seu sistema.

#### 🛠️ Soluções para Arquivos com Áudio AAC

##### Opção A: Usando o Shutter Encoder (Interface Gráfica — Recomendado)
O **Shutter Encoder** é um conversor de mídia gratuito e open-source excelente para Linux:
1. Abra o **Shutter Encoder**.
2. **Converter apenas o áudio para ALAC (Lossless):**
   - Na opção *Escolher função*, selecione **Conversões de áudio → ALAC**.
   - O áudio será convertido para ALAC mantendo a qualidade original sem reencodar o vídeo de forma desnecessária.
3. **Ou Transcodificar para formato de edição nativo (DNxHR):**
   - Na opção *Escolher função*, selecione **Codecs de edição → DNxHR** (ou **ProRes**).
   - Em *Configurações de áudio*, garanta que o codec de áudio está em **PCM 16-bit / 24-bit**.
   - Isso gerará arquivos de vídeo otimizados para edição e totalmente compatíveis com o Resolve no Linux.

##### Opção B: Usando o FFmpeg (Linha de Comando)
Converta a faixa de áudio para PCM (WAV) sem reencodar o vídeo:
```bash
ffmpeg -i entrada.mp4 -c:v copy -c:a pcm_s16le Saida.mov
```

---

#### Contexto do Sistema Testado
- **OS:** Linux baseado em Arch / Manjaro
- **Interface:** KDE Plasma
- **Servidor de Áudio:** PipeWire + WirePlumber
- **Codec de Áudio:** Realtek ALC662 onboard (Ryzen HD Audio Controller)
- **Software:** DaVinci Resolve

---

### 🔍 Causa do Problema
Por padrão, a placa de áudio pode estar configurada no perfil estéreo simples (`output:analog-stereo`). Nesses cenários, o PipeWire expõe apenas um *Sink* (saída) e nenhum *Source* (entrada):

```text
Sinks:
  Ryzen HD Audio Controller Analog Stereo
Sources:
  [vazio]
```

O *engine* de áudio do DaVinci Resolve exige uma interface que disponibilize mapeamento direto de canais de entrada e saída. Ao mudar o perfil da placa para **Pro Audio**, o PipeWire expõe os endpoints necessários, permitindo que o Resolve inicialize o subsistema ALSA/PipeWire corretamente.

---

### 🛠️ Passo a Passo da Solução

#### 1. Descubra o Nome da Sua Placa de Áudio
Execute no terminal:
```bash
pactl list cards short
```
*Exemplo de saída:*
```text
0 alsa_card.pci-0000_07_00.6 module-alsa-card.c
```
> **⚠️ Atenção:** O endereço PCI (`alsa_card.pci-0000_07_00.6`) varia entre computadores. **Não copie cegamente**; use a identificação retornada no seu sistema.

#### 2. Verifique se o Perfil `pro-audio` está Disponível
Execute:
```bash
pactl list cards
```
Localize a sua placa e procure pela seção `Profiles:`. Certifique-se de que a opção `pro-audio` está presente:
```text
Profiles:
  output:analog-stereo+input:analog-stereo: Analog Stereo Duplex
  output:analog-stereo: Analog Stereo Output
  input:analog-stereo: Analog Stereo Input
  pro-audio: Pro Audio (sinks: 1, sources: 2)
```

#### 3. Ative o Perfil Pro Audio
Com o identificador obtido no **Passo 1**, execute:
```bash
pactl set-card-profile "alsa_card.pci-0000_07_00.6" pro-audio
```
*(Substitua `"alsa_card.pci-0000_07_00.6"` pelo ID real da sua placa)*.

#### 4. Confirme a Alteração
Execute:
```bash
wpctl status
```
**Antes da alteração:**
```text
Audio
├─ Sinks:
│  * 51. Ryzen HD Audio Controller Analog Stereo
└─ Sources:
```

**Após a alteração para Pro Audio:**
```text
Audio
├─ Sinks:
│  * 55. Ryzen HD Audio Controller Pro
└─ Sources:
   * 67. Ryzen HD Audio Controller Pro
     76. Ryzen HD Audio Controller Pro 2
```
> 🎯 **Ponto chave:** Agora existem *Sources* disponíveis no sistema.

#### 5. Reinicie o DaVinci Resolve
Feche o DaVinci Resolve completamente e abra-o via terminal ou pelo menu do sistema **como usuário comum**:
```bash
/opt/resolve/bin/resolve
```
> **⚠️ Importante:** NUNCA execute o Resolve usando `sudo`.

#### 6. Verifique o Áudio no Resolve
1. Vá em **Preferences → System → Video and Audio I/O**.
2. Verifique o **Playback processing buffer size**. Se o engine inicializou corretamente, a latência será diferente de `0.0 ms` (ex.: `9.5 ms`).
3. Abra um projeto com áudio e navegue até a aba **Fairlight**. Os medidores de nível devem responder normalmente.

---

### 💡 Como Funciona Internamente?
Ao utilizar o perfil `pro-audio`, o PipeWire establishes o roteamento direto dos canais de entrada/saída (`playback` e `capture`):
```text
PipeWire ALSA [resolve]

output_FR > ALC662 rev3 Analog:playback_AUX1 [active]
output_FL > ALC662 rev3 Analog:playback_AUX0 [active]

input_FR  < ALC662 rev3 Analog:capture_AUX1 [active]
input_FL  < ALC662 rev3 Analog:capture_AUX0 [active]
```

---

### 🔄 Como Reverter (Voltar ao Perfil Normal)
Caso deseje retornar ao perfil estéreo padrão:
```bash
pactl set-card-profile "alsa_card.pci-0000_07_00.6" output:analog-stereo+input:analog-stereo
```

---

### 🚫 O que NÃO é necessário fazer
- ❌ Trocar de ambiente gráfico (KDE para GNOME).
- ❌ Criar ou alterar arquivos `.asoundrc` / `asound.conf`.
- ❌ Executar o DaVinci Resolve como `root` / `sudo`.
- ❌ Trocar o servidor de áudio (PipeWire para PulseAudio/JACK).
- ❌ Modificar parâmetros manuais do ALSA.

---

### ⚡ Resumo Rápido (PT)
```bash
# 1. Descobrir a identificação da placa
pactl list cards short

# 2. Verificar perfis suportados
pactl list cards

# 3. Ativar o perfil Pro Audio
pactl set-card-profile "NOME_DA_SUA_PLACA" pro-audio

# 4. Conferir se Sinks e Sources foram criados
wpctl status

# 5. Iniciar o Resolve como usuário normal
/opt/resolve/bin/resolve

# Bônus: Converter áudio AAC para PCM/WAV via FFmpeg
ffmpeg -i entrada.mp4 -c:v copy -c:a pcm_s16le Saida.mov
```

