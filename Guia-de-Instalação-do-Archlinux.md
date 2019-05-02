# Guia de Instalação
Esse documento é um guia para instalação do Arch Linux com a imagem oficial inicializado por um Live System. Arch Linux executa em qualquer máquina compatível com arquitetura x86-64 com no minimo 512 MB de RAM. Uma instalação básica apenas com o grupo `base` necessita de menos de 800 MB de espaço no disco rígido. Como o processo de instalação precisa encontrar pacotes no repositório remoto, nós assumimos que haja uma conexão com a internet ativa.

**Conteúdo**

- [1. Antes de instalar](#antes-de-instalar)
- [2. Instalação](#instalação)
- [3. Configurando o sistema](#configurando-o-sistema)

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

Esse arquivo será copiado para o novo sistema pelo pacstrap, então confira se o arquivo foi modificado corretamente.

**Instale o grupo de pacotes base**

Utilize o script **[pacstrap](https://git.archlinux.org/arch-install-scripts.git/tree/pacstrap.in)** para instalar o pacote do grupo `base`:

```bash
# pacstrap /mnt base
``` 

Esse grupo não contém todas as ferramentas de instalação do Live System, como `btrfs-progs` ou firmware wireless especifico, para instalar pacotes e outros grupos como `base-devel` adicione o nome ao pacstrap(separado por espaço) ou adicione de forma individual com o pacman após o passo do **[chroot](https://wiki.archlinux.org/index.php/Installation_guide#Chroot)**.

## Configurando o sistema

**Fstab**

Gere um arquivo **[fstab](https://wiki.archlinux.org/index.php/Fstab)**(Escolha `-U` ou `-L` para definir por **[UUID](https://wiki.archlinux.org/index.php/Persistent_block_device_naming#by-uuid)** ou label, respectivamente):

```bash
# genfstab -U /mnt >> /mnt/etc/fstab
```

Verifique o resultado no arquivo `/mnt/etc/fstab` logo após, e edite em caso de erros.

**Chroot**

**[Troque a raiz](https://wiki.archlinux.org/index.php/Chroot)** dentro do novo sistema:

```bash
# arch-chroot /mnt
```

**Zona horária**

Defina a zona horária:

```bash
# ln -sf /usr/share/zoneinfo/Regiao/Cidade /etc/localtime
```

Execute o seguinte comando `hwclock` para gerar o arquivo `/etc/adjtime`:

```bash
# hwclock --systohc
```

Esse comando assume que o relógio da placa mãe(ou do Hardware) esteja definido como UTC.

**Localização**

Desfaça o comentário dos locais necessários em `/etc/locale.gen` - exemplo de uma localização Americana não comentada `en_US.UTF-8 UTF-8` -, e gere o arquivo com:

```bash
# locale-gen 
```

Crie o arquivo `locale.conf`, e defina a variável `LANG` de acordo com a sua Localização:

```bash
# echo 'LANG=en_US.UTF-8' >> /etc/locale.conf
```

Se você definiu o seu layout de teclado padrão, faça as mudanças referentes ao console em `vconsole.conf`:

```bash
# echo 'KEYMAP=de-latin1' >> /etc/vconsole.conf
```

**Configuração de Rede**

Crie o arquivo **[hostname](https://wiki.archlinux.org/index.php/Network_configuration#Set_the_hostname)**:

```bash
# echo 'myhostname' >> /etc/hostname
```

Adicione entradas correspondentes no arquivo `/etc/hosts`:

```bash
127.0.0.1     localhost
::1           localhost
127.0.1.1     myhostname.localdomain     myhostname
```

Atenção farei um artigo complementar para esse conteúdo, isso é o bastante para novas instalações onde não ocorreram erro com a conexão de internet. Se você encontrou dificuldades fique com o artigo completo em inglês para novos ambientes instalados **[network configuration](https://wiki.archlinux.org/index.php/Network_configuration)**.

**Initramfs**

Geralmente criar um novo initramfs não é necessário, porque o **[mkinitcpio](https://wiki.archlinux.org/index.php/Mkinitcpio)** é executado durante a instalação do pacote `linux` com pacstrap. Para LVM, System encryption ou RAID, modifique `mkinitcpio` e recrie a imagem do initramfs:

```bash
# mkinitcpio -p linux
```

**Senha de usuário Root**

Defina a senha de usuário ROOT:

```bash
# passwd
```

**Boot loader**

Atenção farei um artigo complementar para esse conteúdo. Fique com o artigo completo em inglês para instalação do seu **[boot loader](https://wiki.archlinux.org/index.php/Arch_boot_process#Boot_loader)** favorito.

**Reinicie**

Saia do ambiente chroot digitando `exit` e teclando `enter` ou pressione `Ctrl + D`. 

Opcionalmente você pode desmontar todas as partições com `umount -R /mnt`: A vantagem em desmontar manualmente é que você pode encontrar partições ocupadas e encontrar o motivo com `fuser`. 

Finalmente reinicie a maquina digitando `reboot` e teclando `enter` qualquer partição que estiver ocupada será desmontada automaticamente pelo `systemd`. Lembre-se de remover a sua mídia de instalação e fazer o login no seu novo ambiente com a conta de `root`.

**Pós instalação**

Atenção farei um artigo complementar para esse conteúdo. Fique com o artigo completo **[General recommendations](https://wiki.archlinux.org/index.php/General_recommendations)** em inglês para recomendações gerais sobre o que fazer logo após a instalação.