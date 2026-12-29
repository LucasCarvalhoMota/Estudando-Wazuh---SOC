# Estudando-Wazuh---SOC

Esse laboratório tem como objetivo estudar como o Wazuh funciona e como identificar e entender os alertas gerados por ele. Minha intenção é evoluir esse cenário futuramente, implementando um SOAR e também um DFIR para tratamento de incidentes.

Olá,

Nesse lab simples, o intuito era começar a brincar com o Wazuh. O Wazuh é um SIEM e um HIDS open-source que possibilita através de um agente instalado no dispositivo, gerar alertas para o SOC analisar, além de oferecer Threat Intell via Mitre Attack, entre outros.

Para instalação, basta consultar a documentação oficial(A versão utilizada nesse laboratório foi a all-in-one):
https://documentation.wazuh.com/current/quickstart.html

A simulação foi realizada via VM Ware, em uma vm ubuntu server. Através da imagem abaixo, é possível visualizar como o lab foi montado:

<img width="300" height="561" alt="homelab - wazuh drawio" src="https://github.com/user-attachments/assets/b6d7db6a-be78-470a-865c-64adc2b093c4" />

foram utilizados para montagem:
1x vm para o firewall pfSense
1x vm para instalação do Wazuh
1x vm para simular um endpoint, que no caso foi um Windows 11

Para realizar os testes, coloquei as 3 máquinas virtuais em um segmento de rede separado e para facilitar meu acesso web, adiconei uma interface em Bridge para o Firewall e Wazuh.

O print abaixo mostra o usuário "hacker" sendo criado via cmd e em seguida sendo adicionado ao grupo de Administradores locais:

<img width="1031" height="714" alt="image" src="https://github.com/user-attachments/assets/8b3ab210-76a9-4d7f-9811-8061b3c1f3df" />

Já no Wazuh, em Discover, clicando no Evento, podemos ver qual usuário foi criado e por qual usuário essa ação foi tomada:

<img width="624" height="423" alt="image" src="https://github.com/user-attachments/assets/ed55f9ff-65ed-447c-bc15-050cf4166981" />

Também fiz um teste errando a senha de logon por várias vezes, simulando um ataque de força bruta. E nos eventos, é possível visualizar essas tentativas mal sucedidas:

<img width="946" height="415" alt="image" src="https://github.com/user-attachments/assets/20096f33-86c8-438f-bb6f-2be56f74dd72" />

Muito obrigado por ler até aqui!


