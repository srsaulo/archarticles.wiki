# Guia de Instalação
Esse documento é um guia para instalação do Arch Linux com a imagem de instalação oficial inicializado por um Live System. Arch Linux executa em qualquer máquina compatível com arquitetura x86-64 com no minimo 512 MB de RAM. Uma instalação básica apenas com o grupo `base` necessita de menos de 800 MB de espaço no disco rígido. Como o processo de instalação precisa encontrar pacotes no repositório remoto, nós assumimos que haja uma conexão com a internet ativa.

**Conteúdo**

- [1. Antes de instalar](#antes-de-instalar)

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

Para modificar o layout, acrescente o nome do arquivo ao `loadkeys` omitindo o arquivo da extensão. Por exemplo, para definir o layout de teclado da Alemanha:

```bash
# loadkeys de-latin1
```

Fontes do console estão localizadas em `/usr/share/kbd/consolefonts/` e podem ser definidas com `setfont`.

**Verifique o modo de inicialização**

Se o modo UEFI estiver habilitado na sua placa mãe, a ISO inicializará via **[systemd-boot](https://wiki.archlinux.org/index.php/Systemd-boot)**. Para verificar a lista de diretórios **[efivars](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface#UEFI_variables)**:

```bash
# ls /sys/firmware/efi/efivars
```

Se o diretório não existir, o sistema pode ser inicializado no modo legacy ou no modo CSM. Verifique o manual da sua placa mãe para obter detalhes sobre o modo de inicialização.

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