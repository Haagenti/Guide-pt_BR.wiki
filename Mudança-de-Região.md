Esta é uma seção adicional para mudar a região da SysNAND com o arm9loaderhax e um firmware modificado já instalados. Isso é feito instalando CIAs que injetam um arquivo SecureInfo_A para a região que você quer trocar. Este guia presume que você já possui um firmware modificado instalado na SysNAND. Caso contrário, você deve seguir [este](https://github.com/Haagenti/Guide-pt_BR/wiki/Part-5-%28arm9loaderhax-%26-Cakes%29#installing-fbi-into-sysnand) guia primeiro.

**Você DEVE já ter completado a Parte 5 e instalado o arm9loaderhax. Caso contrário, o 3DS FICARÁ INUTILIZÁVEL.**

**Você DEVE ter backups funcionais da SysNAND após a instalação do arm9loaderhax (como `sysNAND-A9LHAX.bin`) caso algo de errado aconteça.**

Este método de troca de regiões não suporta o acesso à eShop, mas o guia será atualizado assim que se saiba de algum que permita.

Fique avisado de que a troca de regiões é experimental e pode quebrar várias coisas no sistema.

A troca de regiões é praticamente desnecessária, já que o Luma3DS agora suporta a instalação de jogos de qualquer região.

#### Do que você precisa

* [SecureInfo_A.zip](https://mega.nz/#!4wdwlZpY!yPFb8D7lAFR-dz7yVYg0HeFfak1kge7KB0BvoWe0CHw) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDMlNVa3VJT2N1UFk/view?usp=sharing))
* A última versão do [sysUpdater](https://github.com/profi200/sysUpdater/releases)
* A última versão do [downgrade_check](https://github.com/svanheulen/downgrade_check/releases)
* O arquivo zip com o firmware 9.2.0 referente ao aparelho e à região para qual você deseja trocar:    
**Perceba que os pacotes para o New 3DS 9.2.0 não são os mesmos utilizados durante a Parte 2**
 +    [New 3DS 9.2.0 (Troca de Região) - EUR](https://mega.nz/#!Rg8XlZaR!-q7Xe_GHyt2MEWrLzKc3rxY2fE47QMFk-VN_3PE5i4w) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDSDdEY1d1Zkg3eDg/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Troca de Região) - JAP](https://mega.nz/#!x0c3CKBA!zJCScD9i_pVyu3s35N8ap4nLLC6M0GmDyz_VdNunGms) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDTHlWNmlKaFRBM2s/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Troca de Região) - USA](https://mega.nz/#!1oc0XASa!kAeUYyKEKFwdnE31c2hNHjvavSkE5HThDNLpMqXHH4o) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDUURZUmc2d0VSVW8/view?usp=sharing))    
 ~
 +    [3DS Original ou 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [3DS Original ou 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [3DS Original ou 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instruções

1. Copie e sobrescreva a pasta `3ds` do arquivo zip do downgrade_check para a raiz do cartão SD
2. Copie o arquivo `sysUpdater.cia` do arquivo zip do sysUpdater para a raiz do cartão SD
3. Copie o arquivo `SecureInfo_A` da pasta referente à região para qual você quer mudar do arquivo zip `SecureInfo_A.zip` para a raiz do cartão SD
4. Delete quaisquer pastas `updates` do cartão SD, caso existam
5. Copie a pasta `updates` do arquivo zip do firmware 9.2.0 para a raiz do cartão SD
6. Ejete o cartão SD e insira-o no 3DS
7. Use o FBI para instalar o arquivo `sysUpdater.cia`
8. Retorne ao menu inicial e abra o sysUpdater
9. Pressione Y para realizar o downgrade para a região a qual você deseja trocar
10. Se você receber um erro antes da instalação, segure o botão power para desligar o 3DS e tente novamente (podem ser necessárias várias tentativas)
11. Se o aplicativo travar na mensagem "Rebooting in 10 seconds" por mais de 10 segundos, é seguro desligar o 3DS segurando o botão power
12. Inicie o Decrypt9 por meio do arm9loaderhax segurando, ao ligar o console, o botão X caso você tenha instalado o CakesFW ou L+R caso tenha instalado o Luma3DS (caso contrário, você será levado a uma tela preta)
13. Selecione a opção "SysNAND Options" e depois "File Dump..."
14. Selecione "Dump SecureInfo_A" e escolha o arquivo `sysSecureInfo_A`, de modo que você possua um backup do arquivo SecureInfo_A original
15. Volte para "SysNAND Options" e selecione "File Inject..."
16. Selecione "Inject SecureInfo_A" e depois `SecureInfo_A` 
17. Pressione Select no menu principal para ejetar o cartão SD
18. Coloque o cartão SD em seu computador, renomeie o arquivo `sysSecureInfo_A` para `SecureInfo_A-BACKUP` e copie-o para uma pasta segura em seu computador caso você necessite no futuro
19. Delete o arquivo `SecureInfo_A-BACKUP` da raiz do cartão SD
20. Reinsira o cartão SD no 3DS e aperte Start para reiniciar
21. Inicie o HomeBrew Launcher e abra o aplicativo Dowgrade Check
22. Pressione A para checar os títulos instalados
23. Quaisquer títulos sobressalentes podem ser deletados utilizando o FBI, já que são sobras da região antiga (isto é opcional)
24. Quaisquer títulos faltantes podem ser baixados em formato CIA utilizando o [3DNUS](https://github.com/zoltx23/3DNUS/releases) e instalados com o FBI
25. Atualize a SysNAND com firmware modificado para a última versão