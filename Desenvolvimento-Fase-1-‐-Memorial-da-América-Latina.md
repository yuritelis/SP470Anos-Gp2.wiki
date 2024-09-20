## AUTORES
Yuri Telis Garcia e Gabriele Batista Sousa

## DIVISÃO DE TAREFAS
- Responsável pelas modelagens e música de fundo da fase: Gabriele.
- Responsável pelo desenvolvimento da cena (montagem de cena, procura de assets e programação) e toda a documentação: Yuri.

## DESENVOLVIMENTO
Para o desenvolvimento da cena, foram modelados a escultura da Mão do Oscar Niemeyer, o bem-te-vi, o Pacu, a placa com a escrita "Memorial" e os prédios da Biblioteca Latino-Americana e o Salão de Atos Tiradentes, no entanto, foi reutilizada a modelagem do lobo guará usada na fase do Minhocão. Foram colocados na cena, foi adicionado uma Hinge Joint na Mão a ligando com um GameObject e, via script, foi feita um AddForce para que essa porta abra quando o jogador pegar todos os livros e bater na placa para causar um tumulto.

Para pegar os livros, foi usado um script com Raycast que, quando o livro fosse destruído, ele iria adicionar 1 no contador do HUD e, para a decoração da biblioteca, foram escolhidos dois assets (um com estantes e o outro apenas com livros). Aos lobo guará foi adicionado um script de colisão que muda a cena para uma tela de game over.

Para a OST da fase, foi usado o Bandlab e importado para o Unity sendo colocada em um GameObject vazio, depois fazendo um script que reconhece a música e toca a música, e em seguida foi permitido o loop da música.

Para o tumulto, foi feito no script da placa um raycast que quando a placa for acertada, um som de metal será ativado (adicionado e ativo via código) e uma perseguição vai começar, mostrando no HUD quando tempo o jogador tem para finalizar o jogo e conseguir fugir. Por fim, para terminar o jogo, o usuário precisa concluir todas as missões e ir de encontro com Pácu, que assim que o colisor foi ativado, a fase irá terminar e seguir para a próxima.

## PRINTS
### CENA
![image](https://github.com/user-attachments/assets/6b42de61-d9fb-4343-bf37-70c326ef3d36)

![image](https://github.com/user-attachments/assets/61251e3d-e351-434c-b73b-8113bd72a0aa)

![image](https://github.com/user-attachments/assets/0f58c2d2-9f7f-44a3-a87c-8e563f1e5840)

![image](https://github.com/user-attachments/assets/e2ba8979-3d2d-4a83-a93c-d6c2dcd0449e)

![image](https://github.com/user-attachments/assets/8f6675cd-1e56-43e8-b591-d3e8fa2d3974)

![image](https://github.com/user-attachments/assets/fb53f816-13f0-4692-ad8d-f57a43dbb6f9)

![image](https://github.com/user-attachments/assets/3cba1ab3-a1bb-48a8-9d77-2cc558f146d3)

### MODELAGENS
#### Biblioteca Latino-Americana
![Biblioteca Latino-americana](https://github.com/user-attachments/assets/16599404-5909-4133-ab89-15faf9b0ae41)

#### Salão de Atos Tiradentes
![Salão de Atos Tiradentes](https://github.com/user-attachments/assets/439f2eda-ac2e-4015-a6dc-1989002b68fd)

#### Mão do Memorial da América Latina
![Mão do Memorial](https://github.com/user-attachments/assets/987d7b64-a5fd-476f-8958-7048033e5dcd)

#### Placa
![Placa](https://github.com/user-attachments/assets/ba063a7f-3fb2-4ea2-8829-c6c97b7ee53e)

#### DJ BTV
![DJ Btv](https://github.com/user-attachments/assets/fecf54b6-ec94-4a7e-9f75-a401b0587448)

#### Velho Pácu
![Pacu](https://github.com/user-attachments/assets/361666f4-0804-45ba-a2f0-f359d6611e3a)

## LINKS
### CENA
<a href="https://drive.google.com/drive/folders/1sSBcw_qa-BgEQPndnjQmZGHmf5k3BcZ1?usp=drive_link"> Cena do Memorial </a>

### GRAVAÇÃO DA TELA
<a href="https://drive.google.com/file/d/1cmkzdT-PGFw8cgUw8wmqyAFeuQ-2Lohh/view?usp=drive_link"> Gravação da tela do Memorial </a>

### ASSETS
<a href="https://assetstore.unity.com/packages/3d/props/furniture/alchemy-lab-props-41758"> Estantes </a><br>
![image](https://github.com/user-attachments/assets/56582332-3e12-41f2-95b0-4c12d3c61a67)

<a href="https://assetstore.unity.com/packages/3d/props/interior/qa-books-115415"> Livros </a><br>
![image](https://github.com/user-attachments/assets/e5497ae0-7486-454c-b986-2b5fc1df8a0c)

<a href="https://assetstore.unity.com/packages/3d/environments/urban/russian-buildings-pack-113375"> Prédios </a><br>
![image](https://github.com/user-attachments/assets/f335e4e1-6929-4314-a588-3f7760bae02d)

<a href="https://assetstore.unity.com/packages/3d/chainlink-fences-73107"> Cercas </a><br>
![image](https://github.com/user-attachments/assets/1386bf72-3773-4605-bae9-49eb7c14fea6)

<a href="https://assetstore.unity.com/packages/2d/textures-materials/manhole-4454"> Bueiro </a><br>
![image](https://github.com/user-attachments/assets/492b0cdf-01dc-4dad-8b5a-952a95a540fa)