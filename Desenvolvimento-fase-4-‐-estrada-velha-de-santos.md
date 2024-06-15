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

2. **Script de Comportamento da Águia**:
    - Criamos um script para que o pássaro siga uma trajetória definida por waypoints ao longo da estrada.
    - Fizemos a águia lançar ovos na estrada durante a perseguição a cada 3 segundos, para dificultar a jogabilidade. Se o carro encostar nestes ovos, perderá a fase.
    - A águia possui uma área de colisão e, caso o carro saia desta área, o jogador será direcionado para uma cena de derrota, indicando que falhou na perseguição.

3. **Canvas**:
    - Utilizamos o UI Canvas para criar as telas de derrota e vitória, que são exibidas ao final de cada cena, adicionando botões como Tente Novamente ou Prosseguir para a Próxima Fase caso o jogador passe a fase e uma imagem do famoso Ayrton Senna como condição de vitória.

4. **Partículas**:
    - Configuramos os parâmetros de um componente de partículas para simular um leve efeito de chuva na cena. O efeito foi ajustado para não pesar muito o projeto, proporcionando uma imersão perfeita para o jogador sem atrapalhar a jogabilidade.

5. **Iluminação**:
    - Utilizamos o componente de iluminação Fog com uma boa intensidade para simular uma neblina em toda a cena, dificultando a visibilidade do usuário e tornando a cena mais competitiva.

6. **Áudio**:
    - Na cena Principal está tocando no fundo Pelados em Santos - Mamonas Assassinas, Na cena de derrota há um efeito sonoro de batida de carro, e na cena de vitória toca o tema do Ayrton Sena campeão ai finalizar a fase.

7. **Modelagem**:
    - Para a modelagem do carro de corrida McLaren MP4/8A, utilizamos o conceito artístico (concept art) e o software de modelagem **Blender**.

![Print do Blender](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/blender.png)

## Prints da Cena

![Print 1](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img1.png)
![Print 2](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img2.png)
![Print 3](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img3.png)
![Print 4](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img4.png)
![Print 5](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/img/img_EstradaVelha/img5.png)