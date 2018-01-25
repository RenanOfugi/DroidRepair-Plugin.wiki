# Manual de procedimentos prévios e execução: Astor4Android

## Índice Analítico

- [1. Introdução](#1-introdu%C3%A7%C3%A3o)
- [2. Preparativos Iniciais](#2-preparativos-iniciais)
- [3. Explicação e Detalhamento da Execução](#3-explica%C3%A7%C3%A3o-e-detalhamento-da-execu%C3%A7%C3%A3o)
- [4. Teste](#4-teste)

## 1. Introdução

Astor4Android é uma ferramenta de reparo automatizado criado por [kayque Sousa](https://github.com/kayquesousa) baseado na ferramenta **astor**, para atuar em códigos **java** em projetos Android. Ao contrário de outras ferramentas que tem o arquivo específico submetido ao reparo, todo o projeto Android é submetido ao reparo nesta ferramenta. Tem como uma das características, a possibilidade de escolher o tipo de reparo fornecido pelo **astor** (jGenProg, JKali, JMutRepair) ou uma engine customizada.

## 2. Preparativos Iniciais

Para a execução do Astor4Android, é necessário possuir a pasta **Android** na home do usuário. Geralmente esta pasta é gerada quando é realizado a instalação do Android Studio.

Após isso, é necessário possuir um AVD instalado na máquina. Para criar um AVD headless para testes de instrumentação, siga os passos seguintes:

1. Abra o terminal e vá para a pasta *Android/Sdk/tools/bin*.

2. Veja a lista de *system images* com: `./sdkmanager --list --verbose | grep "system-image"`

3. Copie o *system image* de sua preferência. Ex.: "system-images;android-26;google_apis;x86_64".

4. Faça o download do *system image* com: `./sdkmanager "system-images;android-26;google_apis;x86_64"`

5. E por fim, crie o AVD, lembrando que **AVDNAME** é um nome dado ao avd de escolha do usuário.

```none
./avdmanager create avd --force -n 'AVDNAME' -k 'system-images;android-26;google_apis;x86_64'
```

**OBS:** Todas as informações desta seção foram baseadas na documentação presente no repositório do AstorWorker.

## 3. Explicação e Detalhamento da Execução

- Ao ser selecionado a ferramenta de reparo *Astor4Android* pela primeira vez, ao executar DroidRepair, será necessário inserir dados básicos para gerar o arquivo de configuração desta ferramenta. Nas próximas execuções, não sera necessário inserir tais informações.

- Após isso, será gerado uma pasta específica do plugin (**droidrepair**) e será exigido a clonagem dos dois repositórios básicos para execução dentro desta pasta gerada pelo plugin.

  - [AstorWorker](https://github.com/kayquesousa/astorworker)

  - [Astor4Android](https://github.com/kayquesousa/astor4android)

- Executando o plugin novamente, será pedido a senha da máquina para poder executar o AVD, e este necessita de elevação de privilégios.

- Após o AVD estiver executando em background (perceba analisando a mudança de memória RAM da máquina), o plugin pedirá para selecionar o projeto que será submetido ao reparo. Perceba que não se trata de um arquivo específico de reparo, o usuário deverá selecionar a pasta do projeto Android.

- O último passo será inserir os parâmetros necessários para os testes de instrumentação. São alguns dos métodos das classes de testes do projeto, separados por ponto-e-vírgula.

- Será gerado um arquivo de log a medida que o reparo está sendo executado, localizado na pasta **droidrepair** criada pelo plugin.

- Para finalizar o AVD, o usuário deverá inserir no terminal o seguinte comando:

```none
sudo printf 'auth %s\nkill\n' $(sudo cat ~/.emulator_console_auth_token) | netcat localhost 5554
```

## 4. Teste

Para fins de teste, o autor de Astor4android possui um projeto Android inserido no repositório em **Examples/** chamado **Simple-Calculator**. Utilize-o como repositório para testar o plugin. Para testes de instrumentação, utilize `com.simplemobiletools.calculator.MainActivityTest#rootTest:com.simplemobiletools.calculator.MainActivityTest#complexTest` (Sujeito a mudanças)