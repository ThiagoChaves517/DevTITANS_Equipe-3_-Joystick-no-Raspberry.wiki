Página de referência do **Equipe Raspberry** quanto à configuração de hardware e passo-a-passo necessário para a correta compilação do Glodroid para Raspberry. Documenta os achados pela equipe entre os dias 31/08 e 08/09.

### Configurações de Hardware Necessárias para a Raspberry Pi Receber o AOSP

- **Modelo**:<br/>
        - <ins>Mínimo</ins>: Raspberry Pi 4 Model B. / <ins>Desejável</ins>: Raspberry Pi 5 Model B.<br/>
- **Memória**:<br/>
        - <ins>Mínimo</ins>: 4 GB RAM. / <ins>Desejável</ins>: 16 GB RAM.<br/>
- **Armazenamento**:<br/>
        - <ins>Mínimo</ins>: Micro SD Card 32 GB. / <ins>Desejável</ins>: Micro SD Card 128 GB.<br/>
- **Carregador**: [Raspberry Pi 15W USB-C Power Supply](https://www.raspberrypi.com/products/type-c-power-supply/).<br/>
- **Capa**: [Raspberry Pi 4 Case](https://www.raspberrypi.com/products/raspberry-pi-4-case/).<br/>
- **Ventilação**: [Raspberry Pi 4 Case Fan](https://www.raspberrypi.com/products/raspberry-pi-4-case-fan/).<br/>
- **Periféricos**:<br/>
        - <ins>Câmera</ins>: [Raspberry Pi Global Shutter Camera](https://www.raspberrypi.com/products/raspberry-pi-global-shutter-camera/) (para possível funcionalidade extra com o braço mecânico + visão computacional. Um conector CSI para ligar à Raspberry Pi é necessário).<br/>
        - <ins>Sensor de Distância</ins>: A se definir (para possível funcionalidade extra com o braço mecânico).<br/>
        - <ins>Display</ins>: [Raspberry Pi Touch Display 2](https://www.raspberrypi.com/products/touch-display-2/) (para possível funcionalidade extra com braço mecânico ou com um jogo de emulador).

### Passo-a-Passo para Compilar o AOSP do Glodroid

> **⚠️ Aviso de Hardware e Espaço:** A compilação do AOSP é um processo pesado. Recomenda-se ter pelo menos **16 GB de RAM** e cerca de **150 a 200 GB de espaço livre em disco** (já otimizado). Compilar o Android sem espaço suficiente fará com que o processo falhe silenciosamente no final.

---

*Nota: É crucial usar pacotes de sistema em vez de instalar módulos Python via `pip`. O sistema de compilação do AOSP (Soong), no Glodroid, isola o ambiente e ignorará bibliotecas instaladas via `pip` pelo usuário, causando erros na geração dos gráficos e da câmera.*

Abra o terminal e execute os seguintes comandos:

- Instale as dependências e ferramentas do sistema

```bash
# Atualize a lista de pacotes disponíveis
sudo apt-get update

# Pacotes base do AOSP e ferramentas de build
sudo apt-get install -y git-core gnupg flex bison build-essential zip curl zlib1g-dev \
gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev \
lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig swig libssl-dev \
device-tree-compiler mtools gettext libncurses5 libgmp-dev libmpc-dev cpio rsync \
dosfstools kmod gdisk lz4 cmake libglib2.0-dev git-lfs libgnutls28-dev pkg-config \
ninja-build wget

# Módulos Python e Meson obrigatórios nativos (Substitui o PIP)
sudo apt-get install -y python-is-python3 python3-dev python3-mako python3-jinja2 \
python3-ply python3-yaml python3-pyelftools meson

# Ferramentas extras exigidas pelo Kernel moderno do Linux e U-Boot
sudo apt-get install -y libelf-dev dwarves zstd u-boot-tools
```

- Configure o git.

```bash
git config --global user.name [Seu Nome]
git config --global user.email [Seu E-Mail]
```


- Instale o repo (para poder baixar o repositório do Glodroid)

```bash
mkdir bin; cd bin
wget https://storage.googleapis.com/git-repo-downloads/repo
chmod 755 repo
export PATH=$PATH:~/bin/
echo "export PATH=$PATH:~/bin/" >> ~/.bashrc
```

- Configure o ambiente para evitar falhas do Kernel

> **Correção crítica para Ubuntu/Debian/Mint**: O sistema operacional hospedeiro frequentemente tenta interceptar o comando de instalação do kernel e gravá-lo no /boot do seu PC, o que quebra o build do AOSP. Os comandos abaixo criam um script customizado exigido pelo GloDroid.

```bash
# Faz o backup do script original do sistema
sudo mv /sbin/installkernel /sbin/installkernel.bak

# Cria o script customizado para o AOSP
sudo tee /sbin/installkernel > /dev/null << 'EOF'
#!/bin/bash
VERSION=$1
IMAGE=$2
MAP=$3
DIR=$4

# Cria o diretório alvo solicitado pelo AOSP
mkdir -p "$DIR"

# Copia os arquivos usando a nomenclatura exata que o GloDroid espera
cp "$IMAGE" "$DIR/vmlinux-$VERSION"
cp "$MAP" "$DIR/System.map-$VERSION"
cp ".config" "$DIR/config-$VERSION" 2>/dev/null || true

exit 0
EOF

# Dá permissão de execução ao script
sudo chmod +x /sbin/installkernel
```

- Baixe o repositório do código-fonte do Glodroid.

```bash
cd ~
git clone https://github.com/GloDroidCommunity/raspberry-pi.git
mv raspberry-pi aosp-raspberry
cd aosp-raspberry
```

- Instale e compile o Glodroid.

```bash
# Edita o script unfold_aosp.sh para incluir o parâmetro --depth=1
sed -i 's/repo init -u/repo init --depth=1 -u/g' unfold_aosp.sh

./unfold_aosp.sh && ./build.sh
```

## Resultado Esperado

Se o processo for concluído com sucesso, você encontrará o arquivo da imagem final gerada na seguinte pasta:

```bash
~/aosp-raspberry/aosptree/out/target/product/gd_rpi4/sdcard.img
```

### Responsável
- **Thiago Chaves**
