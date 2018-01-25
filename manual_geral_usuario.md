# Manual de Usuário do DroidRepair

## Índice Analítico

1. Introdução
2. Definições, Acrônimos e Abreviações
3. Preparações Iniciais
4. Explicação e Detalhamento da Execução
5. Ferramentas Permitidas

## 1. Introdução

DroidRepair é um plugin desenvolvido com o objetivo de facilitar a execução de diversas ferramentas de reparo automatizado, através de uma interface gráfica. A priori, é destinado a arquivos provenientes de projetos desenvolvidos na IDE Android Studio, porém, também deverá ser permitido utiliza-lo em outra IDE da família **JetBrains**.

## 2. Definições, Acrônimos e Abreviações

* **IDE** **(*Integrated Development Environment*)**: Software que reúne diversas funcionalidades e ferramentas de apoio ao desenvolvimento de software, que visa o aumento de produtividade dos desenvolvedores. Ex.: Intellij, Netbeans, Eclipse, Delphi, Visual Studio, Xcode, etc.

* **Angelix**: Ferramenta de Reparo Automatizado de Código baseado em semântica, que realiza reparo em arquivos na linguagem C.

* **Astor4Android**: Ferramenta que tem como objetivo realizar reparos em código Java de projetos android, a partir da ferramenta *Astor*. É inserido o projeto inteiro como parâmetro desta ferramenta.

* **Diff**: Utilitário que compara dois ou mais códigos, e obviamente, suas mudanças e diferenças.

## 3. Preparações Iniciais

Antes de executar qualquer uma das ferramentas suportadas, é necessário ler todos os procedimentos prévios a serem realizados na máquina, específicos de cada ferramenta e localizados na wiki deste projeto.

### 3.1 Instalação do plugin

No repositório, há o *.jar* do DroidRepair. Para instalá-lo, basta ir na IDE em **File > Settings > Plugin**, clicar em **Install plugin from disk...** e selecionar o *.jar* mencionado.

## 4. Explicação e Detalhamento da Execução

  1. Deverá ser feito o download do **.jar** desde projeto (atualmente na versão 2.1), localizado na seção *release* da página principal do repositório.

  2. Instalado o plugin, deverá aparecer uma opção na *Toolbar* escrito **Repair**.

  3. Acessando a única opção dessa pilha, haverá uma janela com as opções de ferramentas de reparo para ser selecionada.

  4. A partir desse ponto, o comportamento do plugin será de acordo com a implementação específica de cada ferramenta de reparo.

## Ferramentas Permitidas

* [*Angelix*](https://github.com/mechtaev/angelix)

* [*Astor4Android*](https://github.com/kayquesousa/astor4android)
