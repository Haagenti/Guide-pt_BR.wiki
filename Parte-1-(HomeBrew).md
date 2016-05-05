O HomeBrew Launcher possui várias portas de entrada (maneiras de iniciá-lo). A maneira mais comum é o browserhax, que inicia o HomeBrew Launcher usando nada além do browser do próprio 3DS. Depois, pode-se instalar o menuhax, que permite que você segure um botão enquanto o console liga para iniciar o HomeBrew Launcher antes que o resto do sistema inicie.

Se o console está entre as versões 9.0.0 e 9.8.0, você pode seguir este guia, mas você não precisa realizar o passo de mudar a data e a hora no começo.

Se você está entre as versões 9.9.0 e 10.5.0, você deve seguir o guia passo por passo.

Se você está entre as versões 10.6.0 e 10.7.0, você pode seguir as instruções para: 
+ [Ninjhax](http://smealum.github.io/ninjhax2/) (link em inglês), que necessita do jogo Cubic Ninja
+ [oot3dhax](https://github.com/yellows8/oot3dhax) (link em inglês), que necessita do jogo Ocarina of Time 3D e o Powersaves para editar os saves de jogos em cartucho ou acesso a outro 3DS que já possui o HomeBrew Launcher
+ [~~supermysterychunkhax~~](https://smd.salthax.org/) ~~(link em inglês), que necessita do jogo Pokémon Super Mystery Dungeone o Powersaves para editar os saves de jogos em cartucho ou acesso a outro 3DS que já possui o HomeBrew Launcher~~ **o supermysterychunkhax é, até o momento, [incompatível com o processo de downgrade](http://gbatemp.net/threads/supermysterychunkhax-savegame-exploit-for-super-mystery-dungeon.423926/page-9#post-6303617) (link em inglês)**    

As vulnerabilidades que habilitavam o browserhax e o menuhax foram corrigidas no firmware 10.6.0 e não funcionarão em sistemas com firmwares posteriores.

Se a versão de firmware for inferior à 9.0.0, você pode seguir as instruções para atualizar o sistema para a versão 9.2.0-20 [aqui](https://github.com/Haagenti/Guide-pt_BR/wiki/Atualização-para-a-versão-9.2.0). O browserhax não é suportado em versões inferiores à 9.0.0.

Se você está nas versões 10.6.0/10.7.0 e está utilizando um jogo para acessar os hacks, você deverá iniciar o HomeBrew Launcher por meio do jogo em vez do menuhax. Após realizar o downgrade para a versão 9.2.0, você não precisará mais do jogo para seguir o resto deste guia.

#### Do que você precisa

+ Do [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) HomeBrew
+ Uma conexão de Internet configurada e funcionando no 3DS

#### Instruções

1. Extraia o conteúdo da pasta `starter` contida no arquivo `starter.zip` para a raiz do cartão SD e coloque-o no 3DS
2. Abra o menu de temas do 3DS, mude o tema para qualquer outro, depois volte ao original. Isso inicializará os dados de tema
3. Abra as configurações do console
4. Mude a data para `1 de Janeiro de 2000`
5. Mude a hora para `00:00`
6. Abra o browser e depois abra as configurações do browser o mais rápido que puder
7. Role a tela até o final e clique em Initialize Savedata (o botão também pode se chamar Clear All Save Data) o mais rápido que puder
8. Navegue até `http://yls8.mtheall.com/3dsbrowserhax_auto.php` no 3DS (se for exibido um botão deslizante, faça zoom máximo nele e clique na ponta direita do mesmo; isso pode precisar de algumas tentativas)
9. O console deverá carregar o HomeBrew Browser
10. Abra o aplicativo menuhax_manager
11. Aperte A para instalar. Ele poderá exibir alguns erros, mas está tudo certo desde que a mensagem "Success" apareça no final
12. Volte para o menu principal do menuhax_manager, e então selecione "Configure/check haxx trigger..."
13. Aperte A para continuar, e então selecione "Type1"
14. Segure para baixo no D-Pad e então clique na tela de toque; este é o botão recomendado para iniciar o menuhax neste guia porque ele não interfere com nenhuma outra função das ferramentas que utilizaremos
15. retorne para o menu principal do menuhax_manager e aperte B depois Start para retornar ao HomeBrew Launcher
16. Aperte Start para reiniciar o sistema
17. Agora você pode segurar para baixo no D-Pad enquanto o console liga para iniciar o HomeBrew Launcher
