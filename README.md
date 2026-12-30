# Estudando-Wazuh---SOC

## Objetivo

Esse laboratório simples tem como objetivo estudar como o Wazuh funciona e como identificar e entender os alertas gerados por ele. Minha intenção é evoluir esse cenário futuramente, implementando um SOAR e também um DFIR para tratamento de incidentes.

O Wazuh é um SIEM (Security Information Event Management) open-source que oferece recursos que vão além de um SIEM comum, atuando como um HIDS (Host-based Intrusion Detection System). Com isso, além da correlação de eventos, ele monitora cada dispositivo através de um agente instalado no equipmanto. O Wazuh possui 3 motores principais:

1. **w.indexer** -> É o motor analítico para pesquisa. Indexa e armazena os alertas gerados
2. **w.server** -> Analisa os dados recebidos dos agentes e os processa usando Threat Intell.
3. **w.dashboard** -> Esse é o menu para visualização de relatórios, como compliance, integridade de arquivos críticos, etc.

Para instalação, basta consultar a documentação oficial (A versão utilizada nesse laboratório foi a all-in-one):
https://documentation.wazuh.com/current/quickstart.html

## Simulação

A simulação foi realizada via VMware, em uma vm ubuntu server. Através da imagem abaixo, é possível visualizar como o lab foi montado:

<img width="300" height="561" alt="homelab - wazuh drawio" src="https://github.com/user-attachments/assets/b6d7db6a-be78-470a-865c-64adc2b093c4" />

foram utilizados para montagem:
1x vm para o firewall pfSense
1x vm para instalação do Wazuh
1x vm para simular um endpoint, que no caso foi um Windows 11

Para realizar os testes, coloquei as 3 máquinas virtuais em um segmento de rede separado e para facilitar meu acesso web, adicionei uma interface em Bridge para o Firewall e Wazuh.

## Testes Realizados

O print abaixo mostra o usuário "hacker" sendo criado via cmd e em seguida sendo adicionado ao grupo de Administradores locais:

<img width="1031" height="714" alt="image" src="https://github.com/user-attachments/assets/8b3ab210-76a9-4d7f-9811-8061b3c1f3df" />

Já no Wazuh, em Discover, clicando no Evento, podemos ver qual usuário foi criado e por qual usuário essa ação foi tomada:

<img width="624" height="423" alt="image" src="https://github.com/user-attachments/assets/ed55f9ff-65ed-447c-bc15-050cf4166981" />

Também fiz um teste errando a senha de logon por várias vezes, simulando um ataque de força bruta. E nos eventos, é possível visualizar essas tentativas mal sucedidas:

<img width="946" height="415" alt="image" src="https://github.com/user-attachments/assets/20096f33-86c8-438f-bb6f-2be56f74dd72" />

Muito obrigado por ler até aqui!


