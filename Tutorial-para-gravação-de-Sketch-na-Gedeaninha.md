Para utilização da placa, é só seguir os seguintes passos:

1 – Instalação da IDE Arduino em seu computador 
2 – Após a instalação, é necessário a instalação de um pacote de placas para reconhecimento da Gedeaninha. Acesse Arquivo => Preferências. Ao abrir a janela, cole o seguinte endereço no retângulo branco:

[https://raw.githubusercontent.com/watterott/Arduino-Boards/master/package_watterott_index.json](https://raw.githubusercontent.com/watterott/Arduino-Boards/master/package_watterott_index.json)

![Preferencias](https://github.com/gedeanekenshima/Gedeaninha/blob/master/Captura%20de%20tela%202018-02-21%2021.29.24.png)

Caso já tenha instalado outras placas por este método, separe os links por vírgulas. Clique em OK.
Após isto, vá em Ferramentas =>Placas => Gerenciador de placas.
 
![Instalação](https://github.com/gedeanekenshima/Gedeaninha/blob/master/Captura%20de%20tela%202018-02-21%2021.35.32.png)

Escolha a opção Watterout AVR Boards e clique em Instalar. Quando terminar, aparecerá a palavra INSTALLED em letras verdes no título, conforme a figura. Clique em OK.

![AVRBoards](https://github.com/gedeanekenshima/Gedeaninha/blob/master/Captura%20de%20tela%202018-02-21%2021.36.26.png)

Agora selecione a placa em Ferramentas => Placa => Attiny841 (8 MHz). Vamos gravar o Blink como exemplo.
Quando conectar a placa ao computador, não será reconhecido nenhuma porta USB. Esta placa não possui Serial, portanto não é possível realizar leituras via Monitor Serial.

![Attiny841](https://github.com/gedeanekenshima/Gedeaninha/blob/master/Captura%20de%20tela%202018-02-21%2021.40.15.png)

Ao clicar em Upload (botão com seta para direita), aguarde a compilação do código e ao aparecer a mensagem CARREGANDO aperte o botão Reset (botão próximo à ‘boca’) e aguarde. Sem este procedimento, acontecerá um erro de gravação.

![Carregado](https://github.com/gedeanekenshima/Gedeaninha/blob/master/Captura%20de%20tela%202018-02-21%2021.51.13.png)
 
E pronto! Agora você consegue pensar e criar diversos projetos utilizando esta placa, sem a necessidade de conversores externos. A placa está em campanha de arrecadação coletiva e você poderá contribuir para adquirir a sua, além de outras recompensas. Acesse [Catarse.me/gedeaninha](https://catarse.me/gedeaninha)

