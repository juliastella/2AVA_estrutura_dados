# 2ª VA - Estrutura de Dados (UFRPE)

Este repositório contém o código-fonte do projeto desenvolvido para a 2ª Verificação de Aprendizagem da cadeira de Estrutura de Dados da Universidade Federal Rural de Pernambuco (UFRPE).

## 👩‍💻 Autora

* **Júlia Estela Silva de Paula**

## 🎯 Objetivo do Projeto

O desafio consistia em desenvolver um sistema de cadastro de alunos na linguagem C, utilizando **listas ligadas** como estrutura de dados principal. O programa deveria ser capaz de armazenar, manipular e organizar as informações dos alunos de forma dinâmica.

## 🛠️ A Solução

O programa `aulos.c` implementa um sistema completo de gerenciamento de alunos. A estrutura de dados principal é uma lista simplesmente ligada, onde cada nó (`struct NO` apelidado de `Aluno`) armazena:

* Matrícula (inteiro)
* Nome (string)
* Nota final (float)
* Um ponteiro (`proximo`) para o nó seguinte.

O código foi desenvolvido seguindo os requisitos de modularidade, com funções separadas for cada operação, tratamento de casos de lista vazia e um menu interativo para o usuário.

### Funcionalidades Implementadas

O sistema apresenta um menu interativo com as seguintes 7 operações:

1.  **Inserir aluno no INÍCIO** da lista.
2.  **Inserir aluno no FINAL** da lista.
3.  **Remover aluno** (busca por matrícula).
4.  **Buscar aluno** (busca por matrícula e exibe seus dados).
5.  **Exibir lista completa** de alunos cadastrados.
6.  **Calcular e exibir a média** das notas da turma.
7.  **Ordenar a lista** (por Nome ou por Nota, à escolha do usuário).

## 💻 Como Baixar e Executar

Para executar o projeto, você precisará de um compilador C (como o **GCC**).

### No Linux (Sistemas baseados em Debian/Ubuntu)

1.  **Instale o compilador (se necessário):**
    ```bash
    sudo apt update
    sudo apt install build-essential
    ```

2.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/juliastella/2AVA_estrutura_dados.git](https://github.com/juliastella/2AVA_estrutura_dados.git)
    cd 2AVA_estrutura_dados
    ```

3.  **Compile o código-fonte:**
    ```bash
    gcc aulos.c -o aulos
    ```

4.  **Execute o programa:**
    ```bash
    ./aulos
    ```

### No Windows

1.  **Instale um compilador:**
    * Recomenda-se instalar o **MinGW-w64** (um porte do GCC para Windows).
    * Durante a instalação, certifique-se de adicionar o compilador ao `PATH` do sistema para que você possa usar o comando `gcc` no terminal.

2.  **Clone o repositório:**
    * Você pode usar o Git Bash (instalado com o Git para Windows) ou baixar o arquivo ZIP.
    * Abra o `cmd` ou `PowerShell` no diretório do projeto.

3.  **Compile o código-fonte:**
    ```bash
    gcc aulos.c -o aulos.exe
    ```

4.  **Execute o programa:**
    ```bash
    ./aulos.exe
    ```
    (ou apenas `aulos` no cmd)

## 🎥 Vídeo Explicativo

Um vídeo demonstrando o sistema em funcionamento e explicando as principais partes do código-fonte está disponível no link abaixo:

[**▶️ Assistir ao Vídeo Explicativo (Google Drive)**](https://drive.google.com/file/d/1Ss2Ey6kOTB6nJuy2L-tG7Nv6lE8i1c4y/view?usp=sharing)
