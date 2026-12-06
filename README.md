# ❌ Tic-Tac-Toe (Jogo da Velha) em C++ (`main.cpp`)

![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Terminal](https://img.shields.io/badge/Interface-CLI%20%2F%20Terminal-4D4D4D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Um clássico Jogo da Velha (Tic-Tac-Toe) interativo para dois jogadores, desenvolvido inteiramente em **C++** para rodar no terminal. O programa gerencia turnos alternados, valida entradas, atualiza o tabuleiro dinamicamente após cada jogada, verifica condições de vitória ou empate e oferece a opção de reiniciar a partida ao final.

---

## 🎯 Qual problema resolve?
Excelente para iniciantes e estudantes de programação que desejam praticar lógica de programação, estruturas condicionais, manipulação de vetores/matrizes em C++, controle de fluxo e gerenciamento de estados de um jogo em tempo real utilizando a linha de comando.

---

## 🚀 Funcionalidades

* **Exibição Dinâmica do Tabuleiro:** Mostra o estado atualizado do jogo no terminal após cada jogada, utilizando números de 1 a 9 para guiar as posições iniciais.
* **Alternância de Turnos:** Gerencia a vez dos Jogadores 1 (`X`) e 2 (`O`) de forma alternada.
* **Validação de Jogadas:** Verifica se a posição escolhida está livre e dentro do intervalo válido, solicitando uma nova entrada caso o espaço já esteja ocupado ou seja inválido.
* **Detecção de Vitória e Empate:** Analisa automaticamente linhas, colunas e diagonais para declarar o vencedor ou identificar um empate.
* **Reinício de Partida:** Pergunta ao término de cada jogo se os jogadores desejam iniciar uma nova rodada (`S/N`).

---

## 📂 Estrutura de Arquivos

* `main.cpp` — Arquivo principal contendo toda a lógica do programa, incluindo o loop do jogo, funções de exibição do tabuleiro, validação de jogadas, verificação de fim de jogo e reinício.

---

## 🛠️ Como Usar

### Pré-requisitos
* Um compilador de C++ compatível (como `g++` ou `clang++`).

### Passo a passo

1. Crie ou baixe o arquivo `main.cpp` contendo o código do projeto.
2. Abra o terminal na pasta onde o arquivo está salvo e compile o programa:
   ```bash
   g++ -std=c++11 main.cpp -o jogo_da_velha
