<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="O título A Última foto escrito à mão na página creme de um álbum de capa lilás, com a frase: um escape room que esconde mais do que respostas. À esquerda, a polaroid do ícone do jogo, presa com fita rosa, com o rosto da moça riscado de preto. À direita, uma foto cinza trancada com um cadeado.">
</p>

<p align="center">
  <b>Um escape room 3D em primeira pessoa, ambientado em um aniversário brasileiro dos anos 2000.</b><br>
  <sub>Jogo em Godot 4.5 · GDScript · macOS, Windows e Linux · Apple Developer Academy, 2025</sub>
</p>

<p align="center">
  <b>Baixe a demo:</b>
  <a href="https://github.com/marlonribasoficial/a-ultima-foto-demo/releases/download/demo/aultimafoto-demo-macOS.dmg">macOS</a> ·
  <a href="https://github.com/marlonribasoficial/a-ultima-foto-demo/releases/download/demo/aultimafoto-demo-windows.zip">Windows</a> ·
  <a href="https://github.com/marlonribasoficial/a-ultima-foto-demo/releases/download/demo/aultimafoto-demo-linux.zip">Linux</a><br>
  <sub>cerca de 600 MB cada · ou visite o <a href="https://marlonribasoficial.github.io/a-ultima-foto-demo/">site do jogo</a></sub>
</p>

<p align="center">
  <a href="#sobre">o jogo</a> ·
  <a href="#fotos">as fotos</a> ·
  <a href="#como-jogar">como jogar</a> ·
  <a href="#meu-papel">o meu papel</a> ·
  <a href="#arquitetura">a arquitetura</a> ·
  <a href="#contato">contato</a>
</p>

<a id="sobre"></a>
<img src=".github/assets/div-01.svg" width="100%" alt="Divisor da seção 01">

## Sobre

Você acorda no seu quarto e encontra uma caixa que não lembrava de ter guardado. Ao lado dela, um álbum de fotos.

**A Última Foto** é um escape room 3D em primeira pessoa. O álbum leva você para uma casa preparada para uma festa de aniversário dos anos 2000. Para avançar, é preciso explorar cada canto, juntar objetos e resolver puzzles 2D que fazem parte do cenário.

Resolver o puzzle destrava uma foto do álbum. Nem tudo é o que parece, e algumas lembranças é melhor deixar guardadas.

<a id="fotos"></a>
<img src=".github/assets/div-02.svg" width="100%" alt="Divisor da seção 02">

## As fotos

<p align="center">
  <img src=".github/assets/foto-1.svg" width="49%" alt="Foto de álbum com a legenda a capa do álbum. A tela inicial: um álbum de capa lilás aberto sobre uma mesa de madeira, com o título A Última foto escrito à mão e os botões Iniciar jogo e Como jogar">
  <img src=".github/assets/foto-2.svg" width="49%" alt="Foto de álbum com a legenda o quarto. Uma caixa de papelão caída no chão de madeira, com um álbum rosa ao lado, e a fala: Eu... não lembrava dessa caixa">
</p>
<p align="center">
  <img src=".github/assets/foto-3.svg" width="49%" alt="Foto de álbum com a legenda a festa. A sala da casa iluminada de roxo, com sofá, estante e um cavalinho de brinquedo; ao fundo, as mesas da festa. À direita, o inventário">
  <img src=".github/assets/foto-4.svg" width="49%" alt="Foto de álbum com a legenda parabéns. O puzzle da mesa: uma parede de balões com as letras PAR e EN, faltando as do meio. No inventário, as letras S, A e B">
</p>

**A capa do álbum.** O menu é o próprio álbum: o título escrito à mão de um lado, as opções do outro.

**O quarto.** A introdução começa com o despertar. As mensagens guiam você pelo quarto: ligar a caixa de som, abrir o guarda-roupa, de onde cai uma caixa, e abrir o álbum.

**A festa.** Na casa, a exploração é livre. Os objetos que você pega vão para o inventário, na lateral da tela.

**Parabéns.** Na mesa do bolo, faltam letras na palavra da parede. É só arrastá-las do inventário para o lugar certo.

<a id="como-jogar"></a>
<img src=".github/assets/div-03.svg" width="100%" alt="Divisor da seção 03">

## Como jogar

<p align="center">
  <img src=".github/assets/controles.svg" width="80%" alt="Controles. W, A, S e D: movimentar. Barra de espaço: pular. E: pegar objetos. Esc: destravar o mouse. K: renascer.">
</p>

O mouse controla a câmera e arrasta os itens do inventário até os puzzles.

> **Abrindo no macOS:** o app não é assinado, então o sistema avisa que não pode verificá-lo. Na primeira vez, clique com o botão direito no app, escolha **Abrir** e confirme em **Abrir** de novo.

<a id="meu-papel"></a>
<img src=".github/assets/div-04.svg" width="100%" alt="Divisor da seção 04">

## O meu papel

Fui um dos seis integrantes do time. Montei os cenários e fiz a introdução do jogo, do despertar no quarto até a transição para a casa.

<p align="center">
  <img src=".github/assets/papel.svg" width="100%" alt="Quatro cartões. Cenários: a casa e o quarto, com luzes, tomadas, interruptores e texturas. Introdução: o despertar, o piscar de olhos e a caixa que cai. Interações: o álbum, a caixa de som e o guarda-roupa do quarto. Diálogos: as falas, as animações e a transição para a casa. Embaixo, uma faixa: e ajustes na mesa do puzzle do parabéns e nas letras.">
</p>

<!-- TODO: confirmar se a lista abaixo está completa. Ela foi montada a partir dos seus commits no repositório do jogo. -->

| | O que eu fiz |
|---|---|
| **Cenários** | Montagem da casa e do quarto da introdução, com luzes, tomadas, interruptores e texturas. |
| **Introdução** | Animações de acordar e de piscar, a caixa que cai e o som ambiente. |
| **Interações** | O álbum, a caixa de som e o guarda-roupa do quarto. |
| **Diálogos** | As falas da introdução, com animações, e a transição para a casa. |
| **Puzzle do parabéns** | Ajustes na mesa e nas letras. |

<a id="arquitetura"></a>
<img src=".github/assets/div-05.svg" width="100%" alt="Divisor da seção 05">

## Arquitetura

As cenas do jogo e o caminho do puzzle do parabéns:

<p align="center">
  <img src=".github/assets/arquitetura.svg" width="100%" alt="Arquitetura de A Última Foto. Fluxo de cenas: carregamento, tela inicial, intro, quarto e casa. O puzzle do parabéns: coletável, que vai para o inventário; inventário, de onde o item é arrastado para o puzzle; mesa, onde cada letra encaixa no seu espaço, S, A ou B; memória, liberada pelas três letras; e tela final, que volta à tela inicial. Embaixo, os dois autoloads: Global, com o inventário, as letras e o estado do puzzle, e Loader, que faz a troca de cenas.">
</p>

Quatro decisões técnicas:

1. **Carregamento em segundo plano:** as cenas pesadas carregam com `ResourceLoader` em thread, enquanto a tela de carregamento acompanha o progresso.
2. **Estado em um só lugar:** o autoload `Global` guarda a referência do inventário, as letras já colocadas e se o puzzle foi concluído.
3. **Inventário desacoplado:** o inventário não conhece o puzzle. Ele emite o sinal `item_dropped_outside`, e a mesa decide o que fazer com o item.
4. **Encaixe por área:** a letra encaixa quando pelo menos 32% dela está dentro do espaço certo. Fora disso, toca o som de erro.

<img src=".github/assets/div-06.svg" width="100%" alt="Divisor da seção 06">

## Em números

<!-- TODO: confirmar a duração do challenge. As 8 semanas vêm das datas dos commits, de 17 de outubro a 11 de dezembro de 2025. -->

| 8 semanas | 6 pessoas | 3 plataformas |
|:---:|:---:|:---:|
| <sub>de outubro a dezembro de 2025</sub> | <sub>desenvolvimento e design</sub> | <sub>macOS, Windows e Linux</sub> |

Sexto challenge da **Apple Developer Academy**.

### Equipe

[**Ana Macedo**](https://www.linkedin.com/in/ana-macedo-73a822303/) · [**Gabriella Tomoda**](https://www.linkedin.com/in/gabriella-tomoda/) · [**Isabel Cristina**](https://www.linkedin.com/in/isabel-cristina-marras-salles-03b7011b0/) · [**Isabella Brum**](https://www.linkedin.com/in/isabella-brum/) · [**Julia Reis**](https://www.linkedin.com/in/juliaoliveirareis/)

<details>
<summary><b>Stack completa</b></summary>
<br>

| Camada | Tecnologia |
|---|---|
| Engine | Godot 4.5 · renderizador Forward+ |
| Linguagem | GDScript |
| Cenas 3D | Modelos `.glb` importados no Godot |
| Interface | Puzzles e inventário em 2D, sobre a cena 3D |
| Fontes | Homemade Apple · Nunito Sans |
| Distribuição | GitHub Releases · site em GitHub Pages |

</details>

<details>
<summary><b>Créditos de assets e sons</b></summary>
<br>

Modelos 3D sob licença Creative Commons Attribution:

- [book pile (no memes) low poly small](https://skfb.ly/oCG6p), de Renee B ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [Orange Soda](https://skfb.ly/ouJGA), de Emily ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [Gorilla Tag Balloon Heart](https://skfb.ly/oQNCH), de KPMisParrot ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [Window](https://skfb.ly/opLn8), de Walter.Zanini ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [MESA DE CENTRO CAE FERNANDO MENDES AGAVE CASA](https://skfb.ly/oLxsP), de Grupo Oca ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [Time Hotel 5.25 Painters Tape](https://poly.pizza/m/dLlslRdbHfs), de S. Paul Michael, via Poly Pizza ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))
- [Camera](https://poly.pizza/m/f5xOh6J0EuB), de Dario Demi, via Poly Pizza ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))
- [Brigadeiro Lowpoly](https://skfb.ly/o6QpM), de marcohjs676 ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))

Sons:

- [Page_Turn_28.wav](https://freesound.org/s/20262/), de Koops ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))
- [Book_Close_05.wav](https://freesound.org/s/20232/), de Koops ([CC BY 4.0](http://creativecommons.org/licenses/by/4.0/))

</details>

<a id="contato"></a>
<img src=".github/assets/div-07.svg" width="100%" alt="Divisor da seção 07">

## Contato

Quer conversar sobre A Última Foto, sobre Godot ou sobre um projeto seu? Me encontre aqui:

<p>
  <a href="https://github.com/marlonribasoficial"><b>GitHub</b></a> ·
  <a href="https://www.linkedin.com/in/marlon-ribas/"><b>LinkedIn</b></a>
</p>
