## Responsáveis pelo Desenvolvimento
- João Lucas
- Gabriele Batista

## Acesso
- [Link de acesso ao drive onde está a cena](https://drive.google.com/file/d/1dVsULdpGABhrebNafGciOg2dNqYRKcli/view?usp=sharing)

## Vídeo de Demonstração da Cena

- [Link para o vídeo de demonstração](https://youtu.be/c_wptR0w7cA)

## Desenvolvimento

Para iniciar o desenvolvimento, selecionamos e organizamos os assets que iriam compor o cenário. Esses assets foram adicionados à cena e editados para garantir que ela não ficasse muito pesada e atingisse a estética desejada. Implementamos scripts específicos para o comportamento de um carro e de um pássaro:

Comportamento do Carro:

Para iniciar o desenvolvimento, selecionamos e organizamos os assets que iriam compor o cenário. Esses assets foram adicionados à cena e editados para garantir que ela não ficasse muito pesada e atingisse a estética desejada. Implementamos scripts específicos para o comportamento de um carro e de um pássaro:

1. **Comportamento do Carro**:
    - Desenvolvemos um script que controla a movimentação do carro.
    - Adicionamos uma área de colisão para o carro: se ele se afastar desta área, mesmo que caia no buraco, o jogador perderá a fase.

2. **Comportamento do Pássaro**:
    - Criamos um script para que o pássaro siga uma trajetória definida por waypoints ao longo da estrada.
    - O pássaro possui uma área de colisão e, caso o carro saia desta área, o jogador será direcionado para uma cena de derrota, indicando que falhou na perseguição.

Além disso, utilizamos o UI Canvas para criar as telas de derrota e vitória, que são exibidas ao final de cada cena.

No canvas, criamos botões para reiniciar a fase e fechar a aplicação, utilizando uma imagem do cachorro caramelo (o protagonista) como fundo. Em seguida, adicionamos os scripts necessários para o funcionamento desses botões. Também implementamos três tipos de iluminação: Directional Light (para a luz ambiente), Spot Light (para as luzes dos postes) e Point Light (para as luzes nas estruturas caídas pelo viaduto). Scripts foram adicionados à Directional Light para rotação e à Spot Light para destruição.

Para a modelagem do carro de corrida McLaren MP4/8A, foi usado o conceito artístico (concept art) e o software de modelagem **Blender**.

![Print do Blender](URL_DO_PRINT)

## Prints da Cena

![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img1.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img2.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img3.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img4.png)