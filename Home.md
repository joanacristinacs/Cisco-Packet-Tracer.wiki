
<div align="center">

<img src="https://camo.githubusercontent.com/6f3e5614c18d8e0c537a6e50a2d9e04eb7141fa8e49a894d79bd32cd2a7c5589/68747470733a2f2f6e6f746963696173636f6e637572736f732e636f6d2e62722f77702d636f6e74656e742f75706c6f6164732f323031382f30392f69666d612e6a7067" width="300">

| Instituição | Instituto Federal de Educação, Ciência e Tecnologia do Maranhão |
|:---:|:---:|
| Curso | Ciência da Computação |
| Disciplina | Redes de Computadores I |
| Turma | BCC-VI |
| Professor | [Paulo Henrique S. Barbosa](https://github.com/agenteph) |
| Aluno(a) | Joana Cristina Carvalho Silva |

</div>

# INTRODUÇÃO
Este repositório destaca o projeto de simulação de rede desenvolvido como componente da disciplina de Redes de Computadores I, pertencente ao curso de Ciência da Computação no Instituto Federal do Maranhão. Sob a orientação do professor Paulo Henrique S. Barbosa, o propósito fundamental deste projeto é proporcionar uma abordagem prática na configuração e administração de uma infraestrutura de rede. A utilização da ferramenta Cisco Packet Tracer oferece uma plataforma robusta para aplicação e consolidação dos conhecimentos adquiridos durante o curso, permitindo uma imersão eficaz nos conceitos fundamentais de Redes de Computadores I.

# 1° Parte
Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede!

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

### Notas importantes que devem ser tomadas:
* Quais os equipamentos necessários?
* Qual o tipo de cabo que deve ser usado para este tipo de rede?
* Qual sistema operacional as máquinas utilizarão?
* Qual a configuração de rede que cada máquina deve possuir?

### Instruções
1. A rede deverá ter endereços LAN das três classes: 
* Rede 1 – 10 computadores, Classe A; 
* Rede 2 – 10 computadores, Classe B; 
* Rede 3 – 5 computadores, Classe C.
2. Interligar cada rede com 2 HUB's e 3 Switch's;
3. Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado).
4. Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

## Requisitos da Rede
* 25 PCs Windows com uma placa de rede para conexão Gigabit Ethernet; 
* 3 Switches com no mínimo 10 portas para conexão Gigabit Ethernet;
* 3 Hubs com no mínimo 4 portas para conexão Gigabit Ethernet;
* 1 Roteador com no mínimo três placas de rede para conexão Gigabit Ethernet e uma placa para conexão fibra óptica.

Os dispositivos na rede foram selecionados.
![Captura de tela 2023-12-10 201254](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/b53a44f8-0ee0-4c34-afe9-c818f1149ec6)

## Configuração dos Dispositivos
O sistema operacional: Windows 10 
O tipo dos cabos foi cabos Ethernet Cat6 Straight-Through. 
A estrutura da rede foi concebida seguindo o paradigma do modelo estrela, em que os switches desempenharam o papel centralizador em cada conjunto de classes.
Os dispositivos foram meticulosamente organizados e conectados por meio de cabos diretos, promovendo uma arquitetura eficiente para a comunicação e interação entre os elementos da rede.

![Captura de tela 2023-12-10 202556](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/578e1495-17b6-446b-9f13-4792e46399d2)

Rede 1 (Classe A): foram configurados para a rede 10.0.0.1/8, com os IPs de 10.0.0.1 a 10.0.0.10:
![Captura de tela 2023-12-10 203622](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/439ec13b-c6f0-40c5-b1c7-59af093a5b2a)
 
Rede 2 (Classe B): foram configurados para a rede 172.16.0.1/16, com os IPs de 172.16.0.1 a 172.16.0.10:
![Captura de tela 2023-12-10 203946](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/d5a1bb7b-d4c5-4d4e-b5fd-1cea4770cf9e)

Rede 3 (Classe C): foram configurados para a rede 192.168.0.1/24, com os IPs de 192.168.0.1 a 192.168.0.5:
![Captura de tela 2023-12-10 204213](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/c57b1779-e9a1-400c-94e3-9cfc1f98f48e)

Para estabelecer a interconexão entre as três redes, empregamos um roteador, designado para atuar como gateway central. Cada rede é vinculada ao roteador por meio de portas específicas, seguindo a configuração detalhada a seguir:

* Roteador para a rede de classe A:
![Captura de tela 2023-12-10 205441](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/f6a1a800-ae10-44b4-bb05-77a426caeb9f)

* Roteador para a rede de classe B:
![Captura de tela 2023-12-10 205451](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/309f7764-e523-482e-b0e6-fc9b88209df9)

* Roteador para a rede de classe C:
![Captura de tela 2023-12-10 205511](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/56b4afe5-683c-43ed-bf6e-5b48e346c80b)

## TESTES
Empregamos o conhecido comando ping para avaliar a conectividade entre os computadores da rede, bem como para verificar o modo de simulação do Packet Tracer.

A execução desses testes envolveu o uso da máquina com o endereço IP 10.0.0.3 para interagir com os computadores nas redes de classe A, B e C. Os resultados dessas verificações são apresentados a seguir: 
* CLASSE - A

![Captura de tela 2023-12-10 211649](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/782c2d3d-877f-4255-bc84-088acbdbd0ee)
![Captura de tela 2023-12-10 211706](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/1023ec55-3227-40c0-be08-eb812d66b228)
![Captura de tela 2023-12-10 214052](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/14071fe8-e81d-4a0c-9fc7-8899d57daab2)

* CLASSE - B

![Captura de tela 2023-12-10 214312](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/6f6c7b4d-830f-48a2-801c-cfb5608c4fc9)
![Captura de tela 2023-12-10 215015](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/492cea06-d5c8-4794-8b1f-3504d4fe9bce)
![Captura de tela 2023-12-10 215354](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/464e98aa-50f4-4c73-8996-37994644c7dd)

* CLASSE - C 

![Captura de tela 2023-12-10 221438](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/c9571cf4-e96a-44e8-a62b-43cdaad0a22a)
![Captura de tela 2023-12-10 221559](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/b6b3f385-e717-4161-8b22-6f945968d813)

## Modo simulação do Packet Tracer:

https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/177c940b-ebd7-4fd3-a3a7-1a1253ab1f45

## Descrição dos resultados
A análise dos testes de ping revelou a solidez e eficácia da rede, embora tenha sido observada uma leve perda de dados devido ao congestionamento da rede. 

O tempo médio de resposta permaneceu baixo, indicando uma comunicação rápida e estável entre os dispositivos.

O desempenho, de maneira geral, demonstrou consistência, confirmando em todos os testes que a configuração da topologia de rede está correta, assim como a implementação adequada dos endereços IP e das configurações de roteamento.


# 2° Parte
Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem FILIAIS! E NOVAMENTE o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

### Instruções
1. Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.
2. Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks). 
3. Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.
4. Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).
5. Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.

## Requisitos da Rede
* 15 PCs Windows com uma placa de rede para conexão.
* 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
* 2 Switch com no mínimo 8 portas para conexão Gigabit Ethernet.
* 2 Access Point com uma porta para conexão Gigabit Ethernet.
* 1 Roteador com no mínimo quatro placas de rede para conexão Gigabit Ethernet e uma placa para conexão fibra óptica.

Os dispositivos na rede foram selecionados:
![Captura de tela 2023-12-11 145636](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/f06279e0-3416-4921-bfd2-6225ce96fa30)

## Configuração dos Dispositivos
O sistema operacional: Windows 10 
O tipo dos cabos foi cabos Ethernet Cat6 Straight-Through. 
A configuração da rede foi projetada com base na estrutura estrela, na qual os switches e os roteadores sem fio atuaram como elementos centrais para cada conjunto de classes. Os computadores foram arranjados e conectados por meio de cabos diretos, enquanto os laptops utilizaram a tecnologia Wi-Fi, conforme determinado pelo responsável da empresa EHNOIS.

![image](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/da4403e8-bad4-4fe9-a2e4-c1c9e04e76b0)

PC'S (Classe A): foram configurados para a rede 20.0.0.1/8, com os IPs de 20.0.0.2 a 20.0.0.17:

![Captura de tela 2023-12-11 152859](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/da4a875b-484b-4e47-a328-e6c3838b18e3)

PC'S (Classe B): foram configurados para a rede SALA I - 172.16.0.25/20 e SALA II - 172.16.0.21/24, com os IPs de 172.16.0.20 a 172.16.0.24:

![Captura de tela 2023-12-11 153728](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/89a39238-a222-438f-9b87-cfd0eaf478db)

![Captura de tela 2023-12-11 153748](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/07b4a2b3-7e35-45f7-b02e-5b1b4e3fb6d4)

* Configurando a rede wi-fi
![Captura de tela 2023-12-11 153856](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/7ece09ea-9548-4c42-93ea-5fcfaaf5ddcf)

![Captura de tela 2023-12-11 153905](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/98b47007-23bb-442a-aa24-081a59589af9)

![Captura de tela 2023-12-11 153934](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/a3c6ec5e-8e31-4228-8ff9-87846e28e01b)

Para estabelecer a interconexão entre as três redes, empregou-se um roteador designado para funcionar como gateway. Cada rede está vinculada a uma porta específica no roteador.

A integração da filial com o ambiente externo foi estabelecida por meio da configuração do endereço IP, realizada entre a filial e o provedor de serviços de internet.

A conexão da matriz com o ambiente externo foi estabelecida por meio da configuração do endereço IP, realizada entre a matriz e o provedor de serviços de internet.

Para viabilizar a comunicação entre a matriz e a filial, é necessário incluir as rotas nos roteadores da matriz, da filial e do provedor.

![Captura de tela 2023-12-11 161318](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/ed6c22cb-a3a5-4828-850e-923828e328a9)

![Captura de tela 2023-12-11 161343](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/d547fbb5-670c-4100-84e1-9aacbe87cd17)

## TESTES

Similarmente à fase inicial deste projeto, empregou-se o comando 'ping' para avaliar a conectividade entre os computadores, assim como o modo de simulação do Packet Tracer. A máquina com o endereço IP 20.0.0.3 - do Prédio 2 foi utilizada para verificar a conexão com as máquinas na rede da filial e com um computador no edifício principal. 

Os resultados desses testes estão apresentados a seguir:
* PC'S (classe A)

![Captura de tela 2023-12-11 170437](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/fde61ebf-aeac-46ec-b018-cb20e1eb5f2d)
![Captura de tela 2023-12-11 170501](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/6c128fa8-8e19-4c11-8871-0329a5d22c81)
![Captura de tela 2023-12-11 170522](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/7f93f026-6367-4cb1-b64b-f0e21e248279)
![Captura de tela 2023-12-11 170539](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/497748e4-6e0a-4029-b45c-271e1e8329ef)
![Captura de tela 2023-12-11 170552](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/7c9e520f-36bd-4d54-8387-8f7cfc6a5ee3)

* LAPTOPS (classe B)

![Captura de tela 2023-12-11 170610](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/22d9214f-ef77-4ae6-9f19-1b2eb1300a4c)
![Captura de tela 2023-12-11 170659](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/e7c24818-61f0-4ab3-91d7-a69d6ae1e9fa)

## Modo simulação do Packet Tracer:

https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/66dba051-ad38-4025-920a-e94b31f799a3

https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/ce6b684f-5b4f-4a65-878b-e837ceb2c1ac

https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/92bf8898-859f-4612-a374-6980ca6aeafe

## Descrição dos resultados
A avaliação dos resultados dos testes de ping no segundo prédio revelou a eficácia da rede, embora tenha sido notada uma incidência de perda de dados.

O tempo médio de resposta permaneceu baixo, indicando uma comunicação estável entre os dispositivos. 

O desempenho, de forma geral, mostrou consistência, confirmando em todas as análises que a configuração da topologia de rede está correta, assim como a implementação adequada dos endereços IP.

# Conclusão final
O projeto de redes no Packet Tracer revelou um desempenho geral satisfatório na configuração das duas redes. Observou-se uma eficácia notável, com pouca perda de dados e tempos de resposta consistentemente rápidos. No entanto, alguns desafios surgiram durante a implementação.

Enfrentei dificuldades ao tentar estabelecer a conexão dos notebooks do novo prédio com os demais hosts da rede, indicando áreas que podem demandar ajustes adicionais para otimização. Além disso, a estabilidade da conexão entre os dois prédios foi impactada por problemas na configuração dos endereços IP da matriz.

Apesar desses obstáculos, a experiência prática proporcionada por este projeto foi Inigualável. A resolução dos desafios encontrados permitiu um aprendizado significativo, proporcionando insights valiosos sobre a complexidade das redes e a importância da configuração precisa. Este projeto não apenas consolidou meu conhecimento teórico, mas também contribuiu para o desenvolvimento de habilidades práticas essenciais na administração de redes.

## PROJETO FINAL:

![Captura de tela 2023-12-11 182637](https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/c3d5c16c-54b7-45d1-9444-b13558f52e39)

https://github.com/joanacristinacs/Cisco-Packet-Tracer/assets/114433945/89737a6d-cf35-4287-8ac0-8873f44b2c7a

link para download do Packet Tracer: https://www.packettracernetwork.com/download/download-packet-tracer.html