# azure-vm
Este repositório foi criado como parte do desafio de laboratório do curso da DIO sobre Microsoft Azure, que tem como objetivo mostrar um passo a passo de como criar uma máquina virtual no Azure.

Nesse documento você vai encontrar:
- Criação da Máquina virtual no site da Azure;
- Configuração de parâmetros básicos(SO, rede, credenciais);
- Acessar a Máquina virtual usando Windows ou Linux;
- Boas práticas de gerenciamento;
- Encerramento da Máquina virtual;

Primeiro passo:
Criar uma conta no portal da Azure com o email microsoft;

Segundo passo:
Com a conta criada dirija-se a parte esquerda do portal onde terá um ícone que levará para um menu que vai mostrar todos os recursos disponíveis e escolha Máquinas virtuais;
Tendo escolhido Máquinas virtuais, escolha a opção de criar;
Clicando nessa opção aparecerá quatro opções mas como o desafio é só criar uma máquina virtual, escolha a primeira opção;

Terceiro passo:
Nesse passo falaremos sobre a configuração básica da Máquina virtual.
Escolhendo a primeira opção te levará para a próxima página onde terá várias abas de configuração;
na primeira aba que é a aba básico terá que escolher uma assinatura dentre as disponíveis que vai atender sua necessidade; 
depois escolha um nome para sua vm de preferencia com hifen separando se for nome composto como por exemplo "teste-azure-vm"; 
selecione a região mais próxima para não ter problemas com conexão e afins, opções de disponibilidade escolha a que mais vai atender sua necessidade;
Escolha o tipo de segurança com que se sinta mais confortável pois tem várias opções indo da mais básica até a confidencial;
Imagem escolha o Sistema operacional que deseja ter como base para sua Máquina virtual seja ele linux ou windows;
Arquitetura de VM escolha a que mais lhe agrade sendo que tem duas opções somente x64 que tem mais compatibilidade com os softwares e a Arm64 é melhor em preço-desempenho e não precisa de compilação cruzada;
Tamanho da VM: Escolha de acordo com a carga de trabalho para que não leve a problemas no futuro, A Azure oferece muitos tamnahos então escolha o que preferir. (OBS: Tenha em mente que ela cobra por hora levando em consideração o tamanho e o sistema operacional!!!);
Crie uma Conta de Administrador: Escolha entre SSH ou senha;

Quarto passo:
Configuração de Rede.
Configure a rede virtual, a Azure sugere uma;
Definir o IP da Máquina virtual;
Escolher as regras de porta de entrada, SSH é para Linux e RDP é para windows;

Quinto passo: 
Na parte inferior da página clique em "Revisar + criar";
Verifique as configurações;
Clique em criar e aguarde a implementação;

Sexto passo:
Acesso a VM.
No Linux use um cliente SSH e digite o seguinte comando: ssh usuario@ip-publico;
No Windows use o aplicativo Conexão de Área de Trabalho Remota(RDP) e digite o IP e suas credenciais;

Sétimo passo:
Encerrando a Máquina Virtual.
No portal do Azure na parte de Máquina virtual vai aparecer em uma das abas as máquinas virtuais existentes clique em parar;
OBS: sempre pare a máquina virtual quando não estiver usando para que não tenha custos extras!!!.
