# Projetos Embarcados com 8051

Quatro práticas para o microcontrolador Intel 8051, em Assembly e C: de um LED piscando ao jogo do dinossauro em um display gráfico de 128x64.

Feitas na disciplina de Projetos de Sistemas Embarcados da UFSCar, com o professor Emerson Pedrino.

<!-- TODO: foto da placa rodando o Rex -->

## Práticas

| Prática | Linguagem | O que faz |
| --- | --- | --- |
| [1. Blinker](Pratica1_Teste) | Assembly | Pisca um LED com atraso por laços aninhados |
| [2. Cofre com senha](Pratica2_LCD) | Assembly | Lê um teclado matricial, mostra no LCD e valida a senha |
| [3. Cofre em C](Pratica3_LCD_C) | C | Reescrita da prática 2, com debounce pelo Timer 0 |
| [4. Jogos](Pratica4_Rex-Stock) | C | Rex no LCD 16x2, Rex no display gráfico e um jogo de corrida em desenvolvimento |

## Destaques

- **LCD em 4 bits sem biblioteca pronta:** cada byte vai ao display em duas metades, com o pulso de clock controlado no código.
- **Rex em 128x64:** a tela é montada linha a linha em um buffer de 16 bytes, porque não cabe inteira na RAM do 8051.
- **Obstáculos aleatórios:** gerador xorshift de 8 bits, escrito para o projeto.

## Como rodar

- **Simulação:** [EdSim51](https://edsim51.com/) para as práticas com LED, teclado e LCD. Proteus para o display gráfico.
- **Compilação em C:** Keil uVision com o compilador C51. Cada pasta traz o projeto `.uvproj`.
- **Placa:** gravador via Arduino usado na disciplina.

Cada prática tem um README com pinos e rotinas.
