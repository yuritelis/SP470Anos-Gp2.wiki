## RESPONSÁVEIS PELO DESENVOLVIMENTO
Robert Caio Gomes Mota e Yuri Telis Garcia
## Acesso
 - Link de acesso para o Drive onde esta os arquivos brutos da cena: [Minhocão](https://drive.google.com/drive/folders/1G9SrHi6rRct1ppWSqH7ehQQU9RoSv7uN?usp=sharing)
## DESENVOLVIMENTO
Para o início do desenvolvimento, foram separados os assets que iriam compor o cenário e eles foram adicionados à cena e editados, de modo que a cena não ficasse tão pesada e da forma que nós gostaríamos que ficasse. Em seguida, foi adicionado os scripts de movimentação (o qual foi adicionado à câmera) e um script de tempo (o qual define quando o lobo-guará irá capturar o personagem e está ligado à imagem do lobo no canto superior esquerdo da tela, mostrando o quão perto o inimigo está do personagem). <br>
No canvas, foi criado os botões de reiniciar a fase e o de fechar a aplicação com uma imagem do cachorro caramelo (o protagonista) de fundo, e em seguida, foi adicionados os scripts dos botões. Foram adicionados também três tipos de iluminação, Directional Light (a luz ambiente), Spot Light (as luzes dos postes) e Point Light (as luzes nas estruturas que estão caídas pelo viaduto), e foram adicionados scripts na Directional Light para rotação e na Spot Light para destruir. <br>
Por fim, pelo Blender, foi modelado os lobos-guará que estão espalhados pela cena e foi adicionado o script de colisão neles.

## PRINTS DA CENA
![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/98e9747b-a835-4cde-9a0b-0db5047d13b1)

![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/32150093-ee14-495e-83b2-879d2f901ed1)

![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/7257b11e-e473-4b89-9b0d-4d7cc11b28be)

![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/b0676950-dda9-4615-83bc-c53f33c9b9fa)

![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/6212f283-f1af-4210-857e-111c298731d3)

## CENA
![Minhocão](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/391b1331-b0a4-43fc-84df-e5c3eba49b0a)

![Minhocão](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/ee260de5-fbc3-4bd0-b691-3d5dd2bdfddd)

![Minhocão](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/0d738015-597f-45c1-9239-a0f99de1e7d0)

![Minhocão](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/2c447de4-475d-4d4b-8c4a-e3052fca97f2)

![Minhocão](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/03263dee-6ac5-44c6-b0c1-0f55911ffff9)

## ASSETS
### Prédios caindo<br>
![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/5af7f79b-75a1-4dad-bc30-0177243771ac)

### Estrutas (rua, ponte, postes, barreiras)<br>
![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/1702671f-a6dc-4d15-a463-fec52b958a9a)

## Modelos 3D originais

### Lobo Guará
![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/d154491d-576e-43c4-bac2-371c64197551)

### Lobo Guará olhos vermelhos
![image](https://github.com/yuritelis/SP470Anos-Gp2/assets/127865166/9f934267-8c41-482e-8ad6-60bea163c6a0)


## Scripts

### TrocarF - Script usado na troca de Cenas no Menu
- Link do Script: [Script Menu](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/Scripts/ScriptsMinhocao/trocarF.cs)

### Tempo - Script para contagem de tempo do jogo, quando acaba o jogador perde
- Link do Script: [Script Tempo](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/Scripts/ScriptsMinhocao/tempo.cs)

### Iluminção - Script que manipula as iluminações do cenário, desde destrui-las e mover elas
- Link do Script: [Script Iluminação](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/Scripts/ScriptsMinhocao/tempo.cs)

### Buraco - Script que elimina o jogador
- Link do Script: [Script Eliminação](https://github.com/yuritelis/SP470Anos-Gp2/blob/main/Scripts/ScriptsMinhocao/buracos.cs)

