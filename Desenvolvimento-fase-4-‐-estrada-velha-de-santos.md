## Responsáveis pelo Desenvolvimento
- João Lucas
- Gabriele Batista

## Acesso
- [Link de acesso ao drive onde está a cena](https://drive.google.com/file/d/1dVsULdpGABhrebNafGciOg2dNqYRKcli/view?usp=sharing)

## Vídeo de Demonstração da Cena

- [Link para o vídeo de demonstração](https://youtu.be/c_wptR0w7cA)

## Desenvolvimento

Para iniciar o desenvolvimento, selecionamos e organizamos os assets que iriam compor o cenário. Esses assets foram adicionados à cena e editados para garantir que ela não ficasse muito pesada e atingisse a estética desejada. Implementamos scripts específicos para o comportamento de um carro e de uma águia:

1. **Script de Comportamento do Carro**:
    - Desenvolvemos um script que controla a movimentação do carro.
    - Adicionamos uma área de colisão para o carro: se ele se afastar desta área, mesmo que caia no buraco, o jogador perderá a fase.

2. **Script de Comportamento do Águia**:
    - Criamos um script para que o pássaro siga uma trajetória definida por waypoints ao longo da estrada.
    - Fizemos o águia lançar ovos na estrada durante a perseguição a cada 3 segundos, para dificultar a jogabilidade, se o carro encosta nestes ovos, perderá a fase.  
    - O pássaro possui uma área de colisão e, caso o carro saia desta área, o jogador será direcionado para uma cena de derrota, indicando que falhou na perseguição.

3. **Canvas**:
Utilizamos o UI Canvas para criar as telas de derrota e vitória, que são exibidas ao final de cada cena, adicionando botões como Tente Novamente ou Prosseguir para a Próxima fase caso o jogador passe a fase e uma Imagem do famoso Ayrton Cena como condição de vitória.

4. **Partículas**:
Foi configurado os parâmetros de um componente de partículas para simular um leve efeito de chuva na cena e que não pesasse muito o projeto, ficou perfeito e muito imersivo para o jogador sem atrapalhar qualquer jogabilidade.

5. **Iluminação**:
Além disso utilizamos o componente de iluminação Fog com uma boa intensidade para simular uma neblina em toda cena desenvolvida, atrapalhando a visibilidade do usuário de enxergar os obstáculos, deixando a cena mais competitiva.

6. **Modelagem**:

Para a modelagem do carro de corrida McLaren MP4/8A, foi usado o conceito artístico (concept art) e o software de modelagem **Blender**.

![Print do Blender](URL_DO_PRINT)

## Prints da Cena

![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img1.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img2.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img3.png)
![](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img4.png)