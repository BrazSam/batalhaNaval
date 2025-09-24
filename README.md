# Batalha Naval em Kotlin

Esse é um jogo de batalha naval feito em Kotlin. O campo é uma matriz 10x10 onde ficam escondidos porta-aviões, rebocadores e um cruzador. O objetivo é acertar os alvos e somar pontos antes de acabar o número de tentativas.

---

## Como funciona o jogo
- O campo é gerado de forma aleatória a cada partida.
- O jogador tem **15 tentativas** para encontrar os navios.
- Cada jogada pede uma **linha** e uma **coluna** (de 0 até 9).
- Se a posição já foi escolhida, não perde tentativa.
- O jogo mostra os acertos, erros e se tem inimigos próximos até 3 casas de distância.
- No final aparece a pontuação e a opção de jogar de novo.

---

## Tipos de navios e pontos
- ✈ Porta-aviões → 10 unidades → vale **5 pontos cada**
- 🚢 Rebocador → 2 unidades → vale **10 pontos cada**
- 🤞 Cruzador → 1 unidade → vale **15 pontos**

---

## Regras
1. São no máximo **15 jogadas por partida**.
2. Cada vez que acerta um navio, ele é marcado com 🔥.
3. Cada tentativa feita é marcada com ❌.
4. O jogador pode jogar quantas vezes quiser, escolhendo a opção de reiniciar no final.

---

## Estrutura do código
- `main` → onde o jogo roda e controla tentativas, pontos e reinício.
- `GerarCampo` → cria a matriz com os navios em posições aleatórias.
- `gerarMatriz` → cria a matriz do jogador, onde ficam os tiros.
- `imprimirMatriz` → mostra a matriz no console.
- `verificar` → avisa se existe inimigo próximo até 3 casas de distância.
- `limparConsole` → simula a limpeza da tela.
- `gerarNumAleatorio` → sorteia números para posicionar os navios.

---

## Como jogar
1. Abra o projeto no **IntelliJ IDEA** ou outro ambiente que rode Kotlin.
2. Rode o programa.
3. O jogo vai pedir linha e coluna da jogada (números de 0 a 9).
4. Continue jogando até acabar as tentativas ou destruir todos os navios.
5. No final veja sua pontuação e escolha se quer jogar de novo.

---

## Tecnologias usadas
- Kotlin
- IntelliJ IDEA

---

## Autores
- Thiago Kovalski  
- Samuel Braz
