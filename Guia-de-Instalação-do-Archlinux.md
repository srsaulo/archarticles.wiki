# Guia de Instalação
Esse documento é um guia para instalação do Arch Linux com a imagem oficial inicializado por um Live System. Arch Linux executa em qualquer máquina compatível com arquitetura x86-64 com no minimo 512 MB de RAM. Uma instalação básica apenas com o grupo `base` necessita de menos de 800 MB de espaço no disco rígido. Como o processo de instalação precisa encontrar pacotes no repositório remoto, nós assumimos que haja uma conexão com a internet ativa.

**Conteúdo**

- [1. Antes de instalar](#antes-de-instalar)
- [2. Instalação](#instalação)

## Antes de instalar

A mídia de instalação e a assinatura **[GnuPG](https://wiki.archlinux.org/index.php/GnuPG)** pode ser adquiridas na página de **[download](https://wiki.archlinux.org/index.php/GnuPG)** oficial. 

**Verifique a assinatura**

Recomendamos verificar a assinatura antes de usar, especialmente quando o download é feito em mirror HTTP, onde os downloads são geralmente propensos a interceptações para servir como imagens maliciosas. Em um sistema com GnuPG instalado, baixe a assinatura PGP para o diretório contendo a ISO de instalação, e faça a verificação com:

```bash
$ gpg --keyserver-options auto-key-retrieve --verify archlinux-version-x86_64.iso.sig
```

**Inicie no ambiente do Live System(Live CD)**

O ambiente pode ser inicializado com uma unidade USB, através do disco óptico, pela rede com **[PXE](https://wiki.archlinux.org/index.php/PXE)** e etc.

**Defina o layout do teclado**

O keymap padrão do console é o US. Você pode listar os layouts disponíveis com:

```bash
# ls /usr/share/kbd/keymaps/**/*.map.gz
```

Para modificar o layout, acrescente o nome do arquivo ao `loadkeys` omitindo a extensão do arquivo. Por exemplo, para definir o layout de teclado da Alemanha:

```bash
# loadkeys de-latin1
```

Fontes do console estão localizadas em `/usr/share/kbd/consolefonts/` e podem ser definidas com `setfont`.

**Verifique o modo de inicialização**

Se o modo UEFI estiver habilitado na sua placa mãe, a ISO inicializará via **[systemd-boot](https://wiki.archlinux.org/index.php/Systemd-boot)**. Para verificar a lista de diretórios **[efivars](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface#UEFI_variables)**:

```bash
# ls /sys/firmware/efi/efivars
```

Se o diretório não existir, o sistema foi inicializado ou no modo legacy ou no modo CSM. Verifique o manual da sua placa mãe para obter detalhes sobre o modo de inicialização.

**Verifique a conexão com a internet**

Para verificar a disponibilidade de conexão com internet:

```bash
# ping -c 3 archlinux.org
```

**Atualize o relógio do sistema**

Utilize `timedatectl` para garantir a precisão do relógio do sistema:

```bash
# timedatectl set-ntp true
```

Para verificar o status do serviço, utilize o comando `timedatectl status`.

**Particione o disco**

Quando reconhecido pelo Live CD, os discos são assinalados com **[block device](https://en.wikipedia.org/wiki/Device_file#Naming_conventions)** como `/dev/sda` ou `/dev/nvm0n1`. Para identificar esses dispositivos, utilize **[lsblk](https://wiki.archlinux.org/index.php/Device_file#lsblk)** ou fdisk.

```bash
# fdisk -l
```

Resultados terminados com `rom`, `loop` ou `airoot` podem ser ignorados.

As seguintes partições são necessárias para um dispositivo escolhido:
- Uma partição para o diretório raiz `/`
- Se o **[modo UEFI](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface)** estiver habilitado, uma partição para **[EFI System](https://wiki.archlinux.org/index.php/EFI_system_partition)**

Se você quer criar alguma pilha para block devices para **[LVM](https://wiki.archlinux.org/index.php/LVM)**, **[System encryption](https://wiki.archlinux.org/index.php/LVM)** ou **[RAID](https://wiki.archlinux.org/index.php/RAID)** faça agora.

**Exemplo de particionamento**

|Legacy com MBR||||
|:-:|:----------------------------:|:------------------:|:--------------------:|
|Ponto de Montagem|Partição|Tipo de Partição|Tamanho sugerido|
|`/mnt`|`/dev/sdX1`|Linux|Espaço restante do dispositivo|
|`swap`|`/dev/sdX2`|Linux swap|Maior que 512 MiB|

|UEFI com GPT||||
|:-:|:----------------------------:|:------------------:|:--------------------:|
|Ponto de Montagem|Partição|Tipo de Partição|Tamanho sugerido|
|`/mnt/boot` ou `/mnt/efi`|`/dev/sdX1`|EFI System|256-512 MiB|
|`/mnt`|`/dev/sdX2`|Linux|Espaço restante do dispositivo|
|`swap`|`/dev/sdX3`|Linux swap|Maior que 512 MiB|

**Formate as partições**

Uma vez que foram criadas as partições, cada uma precisa ser formatada com o sistema de arquivos adequado. Por exemplo, se a partição raiz está em `/dev/sdX1` e o sistema de arquivos for `ext4` execute:

```bash
# mkfs.ext4 /dev/sdX1
```

Se você criou a partição para a memoria SWAP, inicialize agora com `mkswap`:
```bash
# mkswap /dev/sdX2
# swapon /dev/sdX2
```

**Monte o sistema de arquivos**

Monte o sistema de arquivos da partição raiz em `/mnt`, por exemplo:
```bash
# mount /dev/sdX1 /mnt
```

Crie qualquer ponto de montagem(como `/mnt/efi`) e monte suas partições correspondentes.

## Instalação

**Selecione o espelho de rede**

Pacotes podem ser instalados através de servidores espelhos, dos quais são definidos em `/etc/pacman.d/mirrorlist`. No Live CD, todos os espelhos estão habilitados e são escolhidos por status e velocidade no momento em que a imagem de instalação foi criada.

Os espelhos colocados na parte de cima da lista tem prioridade na hora de realizar o download dos pacotes. Você pode querer editar esse arquivo de acordo com o seu desejo movendo o espelho da sua região geográfica para o topo da lista "Ou utilizando qualquer critério da sua preferência".

Esse arquivo será copiado para o novo sistema pelo pacstrap, então confira se está certo da sua decisão.

