# dspico-guide

# 🛠️ Guia Definitivo: Compilando o DSpico no Arch Linux

Este guia detalha o passo a passo para compilar o firmware e os arquivos de sistema do projeto **DSpico** a partir do código-fonte, focado em ambientes Linux (especificamente Arch Linux) rodando os compiladores mais recentes (GCC 14+).

Devido a atualizações no `pico-sdk` (v2.2.0) e ao gerenciamento de memória mais estrito dos compiladores modernos, a compilação padrão pode falhar com o erro `SCRATCH_Y overflow`. Este guia utiliza uma branch que corrige a alocação dos espaçadores de memória no SDK.

## 📦 Pré-requisitos

Certifique-se de ter as ferramentas básicas de compilação, o .NET 9.0 (para o encriptador) e o ecossistema BlocksDS instalados.

No **Arch Linux**, adicione o repositório do BlocksDS no seu `/etc/pacman.conf`:
```ini
[blocksds]
Server = [https://blocksds.skylyrac.net/packages/rolling/linux/$arch/](https://blocksds.skylyrac.net/packages/rolling/linux/$arch/)
SigLevel = Never
```

Em seguida, instale as dependências:
```bash
sudo pacman -Sy arm-none-eabi-gcc arm-none-eabi-newlib cmake make git dotnet-sdk blocksds-default
```

Configure a variável de ambiente para a ferramenta de patch DLDI:
```bash
export DLDITOOL=/opt/wonderful/thirdparty/blocksds/core/tools/dlditool/dlditool
```

## 🚀 Passo 1: Compilar o DLDI e o Bootloader

```bash
# 1. Compilar o DSpico DLDI
git clone [https://github.com/LNH-team/dspico-dldi.git](https://github.com/LNH-team/dspico-dldi.git)
cd dspico-dldi
make
cd ..

# 2. Compilar o Bootloader
git clone [https://github.com/LNH-team/dspico-bootloader.git](https://github.com/LNH-team/dspico-bootloader.git)
cd dspico-bootloader
git submodule update --init
make

# 3. Aplicar o patch DLDI no Bootloader gerado
$DLDITOOL ../dspico-dldi/DSpico.dldi BOOTLOADER.nds
cd ..
```

## 🔑 Passo 2: Extrair a BIOS e Criptografar (O `default.nds`)

O firmware do DSpico exige que o bootloader seja criptografado com as chaves oficiais da Nintendo. 

1. Use o homebrew **dsibiosdumper** no seu console para extrair a BIOS para o cartão SD.
2. Renomeie os arquivos gerados exatamente desta forma:
   - `bios7.bin` ➔ `biosnds7.rom`
   - `bios7i.bin` ➔ `biosdsi7.rom`

Compile o encriptador e gere o arquivo:
```bash
# Clonar e compilar o DSRomEncryptor
git clone [https://github.com/LNH-team/DSRomEncryptor.git](https://github.com/LNH-team/DSRomEncryptor.git)
cd DSRomEncryptor
dotnet build

# IMPORTANTE: Copie os arquivos renomeados (biosnds7.rom e biosdsi7.rom) 
# para a pasta bin/Debug/net9.0/ dentro do projeto DSRomEncryptor.

# Rodar a encriptação para gerar o default.nds
./bin/Debug/net9.0/DSRomEncryptor ../dspico-bootloader/BOOTLOADER.nds default.nds

# Mover o arquivo pronto para a raiz da área de trabalho
cp default.nds ../
cd ..
```

## 🧠 Passo 3: Compilar o Firmware do DSpico

Para evitar o estouro de memória no GCC 14 (`SCRATCH_Y overflow`), utilizaremos a branch que corrige os espaçadores do Pico SDK 2.2.0.

```bash
# Clonar o repositório com as correções (branch sdk-2.X)
git clone -b sdk-2.X [https://github.com/edo9300/dspico-firmware.git](https://github.com/edo9300/dspico-firmware.git)
cd dspico-firmware

# Injetar o bootloader encriptado na pasta roms/
cp ../default.nds roms/

# Executar o script de compilação
chmod +x compile.sh
./compile.sh
```
🎉 O seu arquivo **`DSpico.uf2`** estará pronto dentro da pasta `build/`.

## 💾 Passo 4: Preparar o Cartão MicroSD

Compile a interface (Launcher) e o carregador (Loader):

```bash
# Compilar o Pico Loader
cd ..
git clone [https://github.com/LNH-team/pico-loader.git](https://github.com/LNH-team/pico-loader.git)
cd pico-loader
git submodule update --init
make
cd ..

# Compilar o Pico Launcher
git clone [https://github.com/LNH-team/pico-launcher.git](https://github.com/LNH-team/pico-launcher.git)
cd pico-launcher
git submodule update --init
make
cd ..
```

### Estrutura Final do Cartão SD (Formato FAT32)
Organize os arquivos compilados **exatamente** nesta estrutura na raiz do MicroSD:

```text
raiz_do_sd/
├── _pico/
│   ├── themes/               <-- Copie a pasta inteira do repositório pico-launcher
│   ├── aplist.bin            <-- Pegue da pasta data/ do pico-loader
│   ├── savelist.bin          <-- Pegue da pasta data/ do pico-loader
│   ├── picoLoader7.bin       <-- Gerado no pico-loader
│   └── picoLoader9.bin       <-- Gerado como picoLoader9_DSPICO.bin (RENOMEIE!)
├── _picoboot.nds             <-- É o arquivo LAUNCHER.nds renomeado
└── Jogos/                    <-- Coloque suas ROMs aqui (.nds)
```

## ⚡ Passo 5: Gravando no Cartucho (Flashing)

1. Insira o adaptador DSpico na porta USB (se já tiver um firmware gravado, segure o botão **BOOTSEL** ao conectar).
2. Ele será reconhecido no PC como um Pendrive (ex: `RPI-RP2`).
3. Copie o arquivo `DSpico.uf2` gerado no Passo 3 e cole dentro dessa unidade.
4. O cartucho ejetará sozinho. Basta inserir o MicroSD, colocar no console e jogar!
