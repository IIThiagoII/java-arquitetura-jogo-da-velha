#  Evolução de Arquitetura: Jogo da Velha em Java

Este repositório documenta a minha evolução técnica e amadurecimento como desenvolvedor backend Java. Em vez de construir apenas um projeto estático, utilizei o clássico Jogo da Velha como um laboratório de engenharia de software para aplicar, na prática, a transição entre paradigmas de programação, refatoração e blindagem de código.

O projeto está dividido em três etapas cronológicas de desenvolvimento:

---

##  Estrutura do Repositório

### 1. `01-jogo-da-velha-estruturado`
Nesta primeira fase, o foco foi a pura **Lógica de Programação e Algoritmos**. 
* Construção da matriz $3 \times 3$ utilizando arrays bidimensionais nativos do Java (`char[][]`).
* Manipulação de loops de repetição para controle do fluxo de turnos.
* Desenvolvimento de lógica matemática e condicional para validação de vitória (linhas, colunas e diagonais) e cenários de empate ("velha").

### 2. `02-jogo-da-velha-OO`
Fase focada na quebra do paradigma estruturado para a **Programação Orientada a Objetos (POO)** de forma rígida, visando manutenibilidade e alta coesão.
* **Separação de Responsabilidades (Camadas):** Código desacoplado em pacotes estruturados (`entities`, `services`, `application`).
* **Abstração e Entidades:** Transformação de elementos do jogo em objetos reais (Taboleiro, Jogador, Partida).
* **Encapsulamento Estrito:** Atributos privados controlados por métodos modificadores específicos, garantindo que o estado do tabuleiro não sofra mutações inconsistentes fora das regras de negócio.

### 3. `03-jogo-da-velha-try-catch`
Implementação de **Programação Defensiva** e robustez de software através do ecossistema de exceções do Java.
* Criação de exceções personalizadas herdadas de `RuntimeException`.
* Tratamento de erros em tempo de execução com blocos `try-catch` para blindar a aplicação contra entradas inválidas do usuário (letras no lugar de números, posições fora do limite da matriz ou tentativas de sobreposição de jogadas).
* Garantia de estabilidade do sistema, impedindo que a aplicação quebre de forma abrupta para o usuário final.

---

##  Tecnologias e Conceitos Aplicados
* **Linguagem:** Java (Java SE)
* **IDE:** IntelliJ IDEA
* **Paradigmas:** Estruturado e Orientação a Objetos (OO)
* **Controle de Erros:** Programação Defensiva (Try-Catch / Custom Exceptions)
* **Versionamento:** Git e GitHub

---

##  Como Executar
Cada subpasta deste repositório contém um projeto Java independente completo. Para rodar qualquer uma das versões:
1. Clone este repositório: `git clone https://github.com/SEU_USUARIO/jogo-da-velha-evolucao-java.git`
2. Abra a pasta da versão desejada na sua IDE de preferência (recomendado IntelliJ IDEA).
3. Execute a classe principal (`Program.java` ou `Main.java` localizada no pacote application).

---
Desenvolvido por **Thiago de Morais Costa** como parte do meu portfólio de estudos e transição de carreira para Desenvolvimento Java Backend. Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/iithiagoii).