# Trabalho Final Mininet - C115

## Questão 1

![](images/question_1.png)

### A) Criando a topologia

`mn --topo tree,depth=3,fanout=5 --mac --link tc,bw=30`

##### Destrinchando o comando:

1. ⠀`--topo tree,depth=3,fanout=5`: cria uma topologia em árvore com 3 níveis e 5 ramos por switch
2. `--mac`: define endereços MAC automáticos e padronizados.
3. `--link tc,bw=30`: define a largura de banda dos links como 30 Mbps.

### B) Verificação das interfaces e informações de rede

Após iniciar o Mininet, foram executados os seguintes comandos para analisar a configuração da rede:

- `nodes` – exibe todos os hosts e switches criados;
- `net` – mostra as conexões e portas que interligam os nós;
- `dump` – apresenta informações detalhadas sobre interfaces, endereços IP e MAC de cada dispositivo.

Esses comandos permitem inspecionar a estrutura completa da topologia e verificar como os elementos estão conectados e configurados.

### C) Desenho da Topologia

![](images/topology_1.png)

A figura acima representa uma **versão simplificada da topologia em árvore** utilizada na Questão 1.O diagrama mostra o **switch raiz (s1)** no topo, conectado a **três switches intermediários (s2, s4 e s6)**.Cada um desses switches possui **dois switches filhos (como s7, s8, s9...)**, que por sua vez estão ligados a **hosts (h1, h2, h4, h5, h7, h9)** na base da estrutura.
Essa ilustração foi **reduzida propositalmente** para facilitar a visualização e o entendimento do padrão hierárquico da rede. Na topologia completa (com depth=3 e fanout=5), o número de nós é muito maior (31 switches e 125 hosts), o que tornaria o diagrama integral pouco legível.
Portanto, a figura mantém o mesmo modelo de ramificação da topologia real, servindo como **representação conceitual** do funcionamento e da organização da rede.

### D) Testes de ping e tcpdump

Comando `pingall`:
![](images/pingall_1.png)

Comandos `tcpdump -i h1-eth0` e `ping -c 10.0.0.1`:
![](images/tcpdump_1.png)

### E) Servidor TCP com testes de iperf para banda de 30 Mbps e 40 Mbps

Comandos `ipef -s -o 5555` e `iperf -c 10.0.0.1 p- 5555 -t 20 -i 1`

Print da taxa 30 Mbps:
![](images/tcp_1.png)

Print da taxa em 40 Mbps:
![](images/tcp_2.png)

## Questão 2)

![](images/question_2.png)

### A) Criando a topologia com o python

Com o script dentro do container:

![](images/docker_2.png)

Foi utilizado o comando: `sudo python3 -i /mnt/topo.py`

### B) Inspecionando as informações

Após iniciar a topologia, foram utilizados os comandos `nodes`, `net` e `dump` para inspecionar a estrutura da rede e confirmar as conexões entre os hosts e switches.

```bash
mininet> nodes
available nodes are:
h1 h2 h3 h4 h5 s1 s2 s3

mininet> net
h1 h1-eth0:s1-eth1
h2 h2-eth0:s1-eth2
h3 h3-eth0:s2-eth1
h4 h4-eth0:s3-eth1
h5 h5-eth0:s3-eth2
s1 lo:  s1-eth1:h1-eth0 s1-eth2:h2-eth0 s1-eth3:s2-eth2
s2 lo:  s2-eth1:h3-eth0 s2-eth2:s1-eth3 s2-eth3:s3-eth3
s3 lo:  s3-eth1:h4-eth0 s3-eth2:h5-eth0 s3-eth3:s2-eth3

mininet> dump
<Host h1: h1-eth0:10.0.0.1 pid=90>
<Host h2: h2-eth0:10.0.0.2 pid=92>
<Host h3: h3-eth0:10.0.0.3 pid=94>
<Host h4: h4-eth0:10.0.0.4 pid=96>
<Host h5: h5-eth0:10.0.0.5 pid=98>
<OVSSwitch s1: lo:127.0.0.1,s1-eth1:None,s1-eth2:None,s1-eth3:None pid=103>
<OVSSwitch s2: lo:127.0.0.1,s2-eth1:None,s2-eth2:None,s2-eth3:None pid=106>
<OVSSwitch s3: lo:127.0.0.1,s3-eth1:None,s3-eth2:None,s3-eth3:None pid=109>
```

### c) Desenho ilustrativo da topologia

A figura abaixo representa a topologia configurada na simulação, indicando todos os hosts, switches e seus respectivos endereços IP.

![](images/topology_2.png)

Os switches s1–s3 estão interligados em série, e os hosts h1–h5 estão conectados conforme descrito no item (b).  
Cada link possui largura de banda de 30 Mbps, conforme definido no script Python.

### D) Testando a conectividade

O comando `pingall` foi utilizado para verificar a comunicação entre todos os hosts da topologia.

```bash
mininet> pingall
*** Ping: testing ping reachability
h1 -> h2 h3 h4 h5
h2 -> h1 h3 h4 h5
h3 -> h1 h2 h4 h5
h4 -> h1 h2 h3 h5
h5 -> h1 h2 h3 h4
*** Results: 0% dropped (20/20 received)
```

### E) Criação e teste de regras para comunicação

Foram desativadas as regras default e inspecionado as informações do host 1 e do host 4:
![](images/rules_2.png)

Em seguida, foram aplicadas as regras e realizado os testes:

Em seguida, foram criadas regras específicas para permitir apenas a comunicação entre os hosts h1 e h4:

```bash
ovs-ofctl add-flow s1 dl_src=00:00:00:00:00:01,actions=normal
ovs-ofctl add-flow s3 dl_dst=00:00:00:00:00:04,actions=normal
ovs-ofctl add-flow s2 actions=normal
```

```bash
h1 ping -c 3 h4   # sucesso
h2 ping -c 3 h3   # falha
```

**Conclusão:**
A configuração final permite **somente** o tráfego entre `h1` e `h4`, mantendo os outros hosts isolados.
