# MC851 - Projeto em Computação I - 2º Semestre 2026 - UNICAMP

Utilizamos o projeto do OBS Studio para entender melhor como é um projeto grande, e nesse caso é um Software de Código Aberto.
O objetivo era deixar a gravação óbvia na janela principal. Antes, isso aparecia só no botão vermelho e no cronômetro da barra de status,
ao observar outros softwares como Microsoft Teams, que ao compartilhar a sua tela, ele adiciona uma borda amarela, que é um feedback visual interessante,
o qual o OBS não tinha.

### Vídeo de Apresentação - Fase 1
[![YouTube](https://img.shields.io/badge/YouTube-black?style=for-the-badge&logo=YouTube&logoColor=red)](https://youtu.be/8REf1VSmW-U)

### Vídeo de Apresentação - Fase 2
[![YouTube](https://img.shields.io/badge/YouTube-black?style=for-the-badge&logo=YouTube&logoColor=red)](https://youtu.be/te81NPHxX70)

### Vídeo de Apresentação - Fase 3(FINAL)
[![YouTube](https://img.shields.io/badge/YouTube-black?style=for-the-badge&logo=YouTube&logoColor=red)](https://youtu.be/ZVWZidnm9EE)


## O que foi modificado
Em UpdateTitleBar():
- Se recordingStarted está ligado, o título começa com “Gravando” (TitleBar.Recording).
- Se recordingPaused está ligado, começa com “Pausado”.

As duas strings foram adicionadas em en-US.ini e pt-BR.ini. UpdateTitleBar() passou a ser chamada em RecordingStart, na pausa, na retomada e em RecordingStop.

A borda é um ```QWidget``` filho da janela, ```RecordingBorderOverlay```, criado em ```OBSBasic.cpp```. Ele só pinta uma faixa vermelha de ```4 px``` nas quatro bordas, deixa o mouse passar e fica por cima dos widgets Qt. 
```UpdateRecordingBorder()``` mostra essa faixa enquanto ```recordingStarted``` é verdadeiro, inclusive na pausa. ```resizeEvent``` e a mudança de maximizar/restaurar reposicionam a faixa. Parar a gravação esconde a faixa e devolve o título antigo.
<br><br>

## Sugestão para quem for usar o OBS

Compile e abra a partir da pasta do projeto, com o OBS fechado:

```bash
cmake --build "obs-studio/build_macos" --target obs-studio --config Debug
open "obs-studio/build_macos/frontend/Debug/OBS.app"
```

Se abrir e fechar, os logs ajudam a encontrar o problema: `~/Library/Application Support/obs-studio/logs`.

O código modificado do OBS Studio está na pasta [`obs-studio`](obs-studio/). O README original do OBS fica em [`obs-studio/README.rst`](obs-studio/README.rst).
<br><br>

## Antes de iniciar uma Gravação

O estado inicial do OBS Studio é o padrão, nenhuma adição foi feita nesse estado.

<img src="img/1-initial-state.png" alt="exemplo funcionamento do programa no estado inicial" width="80%" />
<br>

## Ao iniciar uma Gravação

O título da janela passa a começar com "Gravando". A borda vermelha foi feita com um widget Qt por cima da janela (RecordingBorderOverlay), faixa de 4 px, sem interceptar o mouse. Ela aparece enquanto a gravação está ativa, inclusive na pausa, e some quando a gravação para. Acompanha redimensionar e maximizar. O preview e o arquivo gravado não foram alterados: a mudança é só na janela.

<img src="img/2-recording-state.png" alt="exemplo funcionamento do programa gravando" width="80%" />
<br>

## Gravação Pausada

O título passa a começar com "Pausado". A borda continua ativa, _essa é uma melhoria que poderíamos ter aplicado, que era em estado de pausa a cor ser diferente, pois mantendo a mesma cor, podemos confundir e achar que ainda está gravando._

<img src="img/3-paused-state.png" alt="exemplo funcionamento do programa pausado" width="80%" />
<br>

## Gravação Encerrada

No estado de gravação encerrada, retornamos ao estado inicial.

<img src="img/4-final-state.png" alt="exemplo funcionamento do programa no estado final" width="80%" />
<br>
