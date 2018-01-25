# Manual de procedimentos prévios e execução: Angelix

## Índice Analítico

- [1. Introdução](#1-introdu%C3%A7%C3%A3o)
- [2. Preparativos Iniciais](#2-preparativos-iniciais)
- [3. Explicação e Detalhamento da Execução](#3-explica%C3%A7%C3%A3o-e-detalhamento-da-execu%C3%A7%C3%A3o)

## 1. Introdução

Angelix é uma ferramenta de reparo automatizado de código orientado a teste semântico, focado no reparo de arquivos com extensão **.c**. Download e artigos relacionados ao detalhamento técnico desta ferramenta se encontra no site oficial do projeto: [**Angelix**](http://angelix.io/).

## 2. Preparativos Iniciais

Para a execução do Angelix, é necessário a clonagem prévia do repositório do [angelix](https://github.com/mechtaev/angelix).

**ATENÇÃO:** o Angelix poderá rodar em outras distribuições 64 bits, porém, os scripts de instalação foram testados somente do **UBUNTU 14.04**. Caso queira instalar em um sistema diferente, talvez seja necessário modificar o arquivo **Makefile** e ativar scripts.

Após isso, é necessário instalar as dependências:

```bash
sudo apt-get install git wget xz-utils build-essential time

sudo apt-get install curl dejagnu subversion bison flex bc libcap-dev

sudo apt-get install cmake libncurses5-dev libboost-all-dev
```

Para definir o ambiente Angelix:

`. activate`

E finalmente, para download e build dos módulos necessários, execute:

`make default`

**OBS:** Todas as informações desta seção foram baseadas na documentação presente no repositório do Angelix.

## 3. Explicação e Detalhamento da Execução

- Ao ser selecionado a ferramenta de reparo *Angelix* ao executar DroidRepair, deverá aparecer uma janela para selecionar o arquivo **.c** a ser reparado.

- Após isso, aparecerá uma janela de input para inserir o restante dos argumentos para o Angelix.

- Após um tempo de execução da ferramenta de reparo, aparecerá uma janela de seleção de arquivos, para selecionar o arquivo *idea.sh* (Para IDE Intellij) ou *studio.sh* (Para IDE Android Studio).

- E por fim, aparecerá a janela de diff fornecida pela propria IDE comparando o código gerado pelo *Angelix* e o arquivo original defeituoso.