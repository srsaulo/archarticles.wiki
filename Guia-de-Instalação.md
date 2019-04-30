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

