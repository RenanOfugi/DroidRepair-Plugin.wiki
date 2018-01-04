# Manual de Usuário do DroidRepair

## Índice Analítico

1. Introdução
2. Definições, Acrônimos e Abreviações
3. Preparações Iniciais
4. Explicação e Detalhamento da Execução
5. Ferramentas Permitidas

## 1. Introdução

DroidRepair é um plugin desenvolvido com o objetivo de facilitar a execução de diversas ferramentas de reparo automatizado, através de uma interface gráfica. A priori, é destinado a arquivos provenientes de projetos desenvolvidos na IDE Android Studio, porém, também deverá ser permitido utiliza-lo em outra IDE da família IDEA: Intellij.

## 2. Definições, Acrônimos e Abreviações

  * **IDE** **(*Integrated Development Environment*)**: Software que reúne diversas funcionalidades e ferramentas de apoio ao desenvolvimento de software, que visa o aumento de produtividade dos desenvolvedores. Ex.: Intellij, Netbeans, Eclipse, Delphi, Visual Studio, Xcode, etc.

  * **Angelix**: Ferramenta de Reparo Automatizado de Código baseado em semântica, que realiza reparo em arquivos na linguagem C

  * **Diff**: Utilitário que compara dois ou mais códigos, e obviamente, suas mudanças e diferenças.

## 3. Preparações Iniciais

Antes de rodar o plugin na IDE desejada, todas as ferramentas de reparo que desejar ser executado, deverá estar previamente instalada na máquina. (Link das ferramentas na seção 5).

### 3.1 Instalação do plugin

No repositório, há o *.jar* do DroidRepair. Para instalá-lo, basta ir na IDE em **File > Settings > Plugin**, clicar em **Install plugin from disk...** e selecionar o *.jar* mencionado.

## 4. Explicação e Detalhamento da Execução

  1. Instalação do Plugin deverá ser baixada a partir dos repositórios de plugin, através da IDE escolhida.

  2. Instalado o plugin, deverá aparecer uma opção na *Toolbar* escrito **Repair**

  3. Acessando a única opção dessa pilha, deverá aparecer uma janela para selecionar o arquivo desejado para ser realizado o reparo.

  4. Após isso, aparecerá uma janela em que é necessário escolher qual tipo de ferramenta de reparo irá ser executado.

  5. A partir desse ponto, o comportamento do plugin será de acordo com a implementação específica de cada ferramenta de reparo.

     5.1. No caso do *Angelix*, deverá aparecer uma janela de input, em que é necessário inserir o restante dos argumentos necessários para executar a ferramenta.

     5.2. Após um tempo de execução da ferramenta de reparo, aparecerá uma janela de seleção de arquivos, para selecionar o arquivo *idea.sh* ou *studio.sh*.

     5.3. E por fim, aparecerá a janela de diff fornecida pela propria IDE comparando o código gerado pelo *Angelix* e o arquivo original defeituoso.

## Ferramentas Permitidas

 * [*Angelix*](https://github.com/mechtaev/angelix)

## Para Desenvolvedores

Caso queria contribuir no desenvolvimento e inserção de mais ferramentas suportadas por esse plugin, é necessário alguns procedimentos antecipados.
