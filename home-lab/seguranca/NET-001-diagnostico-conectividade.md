# NET-001 — Diagnóstico de conectividade e roteamento IPv4 no Linux

**Categoria:** Redes  
**Sistema operacional:** Debian GNU/Linux 13 (Trixie)  
**Ambiente:** Máquina virtual Debian  
**Interface analisada:** enp1s0  
**Data:** 06/12/2026  
**Status:** Concluído

## 1. Objetivo

Realizar um diagnóstico de conectividade de rede em um ambiente Linux, identificando interfaces, endereçamento IP, rotas, gateway, resolução DNS e comunicação com destinos externos.

O objetivo foi compreender como esses componentes trabalham em conjunto e praticar comandos utilizados na administração e solução de problemas de redes.

## 2. Ambiente utilizado

- Sistema operacional: Debian GNU/Linux 13.
- Ambiente virtualizado.
- Interface de rede: enp1s0.
- Gerenciador de conexão: NetworkManager.

Os endereços IP, endereços MAC e demais identificadores da rede foram omitidos por motivos de privacidade.

## 3. Identificação da interface de rede

Inicialmente, foram utilizados os comandos:

```bash
ip -br link
ip -br addr
```

A análise identificou a interface `enp1s0` em estado UP, indicando que estava operacional.

Também foi possível consultar os endereços associados à interface e identificar a presença de endereçamento IPv4 e IPv6.

## 4. Análise de endereçamento e roteamento

Foram executados:

```bash
ip route
ip route get 1.1.1.1
```

A análise permitiu identificar:

- A existência de uma rota padrão.
- O gateway utilizado para alcançar destinos externos.
- A interface responsável pelo encaminhamento.
- O endereço de origem utilizado na comunicação.

A configuração apresentava uma rota padrão associada à interface `enp1s0`.

## 5. Testes de conectividade

Foram realizados testes utilizando o comando `ping`.

### 5.1. Teste de loopback

```bash
ping -c 4 127.0.0.1
```

**Resultado:** 4 pacotes transmitidos, 4 recebidos e nenhuma perda.

O teste confirmou a comunicação com a própria pilha de rede da máquina.

### 5.2. Teste de conectividade externa

```bash
ping -c 4 1.1.1.1
```

**Resultado:** 4 pacotes transmitidos, 4 recebidos e nenhuma perda.

O teste confirmou a comunicação com um endereço externo utilizando IPv4.

### 5.3. Teste de comunicação com o gateway

Foi realizado um teste de conectividade com o gateway identificado na tabela de rotas.

**Resultado:** nenhuma perda de pacotes durante o teste inicial.

### 5.4. Testes adicionais

Também foram realizados testes com maior quantidade de pacotes para verificar a estabilidade da comunicação.

Uma perda momentânea foi observada em uma das primeiras verificações com um destino externo. Nos testes posteriores, essa perda não se repetiu.

## 6. Diagnóstico de resolução DNS

Foram utilizados os comandos:

```bash
cat /etc/resolv.conf
getent hosts debian.org
getent ahostsv4 debian.org
getent ahostsv6 debian.org
```

Foi identificado que a configuração DNS era gerenciada pelo NetworkManager.

Os testes retornaram endereços associados ao domínio `debian.org`, tanto para IPv4 quanto para IPv6.

Isso demonstrou que a resolução de nomes estava funcionando durante os testes.

Também foi executado:

```bash
ping -4 -c 4 debian.org
```

A primeira tentativa apresentou perda de um pacote. Em verificações posteriores, a perda não voltou a ocorrer.

## 7. Análise do caminho de rede

Foi utilizada a ferramenta `tracepath`:

```bash
tracepath -4 1.1.1.1
```

A ferramenta identificou alguns saltos intermediários, incluindo o primeiro salto associado ao ambiente Fedora e um gateway.

Durante o teste, foi observado:

- MTU inicial de 1500 bytes.
- Identificação posterior de PMTU de 1492 bytes.
- Respostas de alguns roteadores intermediários.
- Ausência de respostas em saltos posteriores.

A ferramenta terminou com a mensagem `Too many hops`.

Não foi possível confirmar o percurso completo até o destino por meio dessa execução. A ausência de resposta em alguns saltos não comprova, isoladamente, uma falha de conectividade.

## 8. Análise das estatísticas da interface

Foi utilizado:

```bash
ip -s link show enp1s0
```

O comando permitiu consultar estatísticas de transmissão e recepção da interface.

Foram observados:

- Nenhum erro de recepção no momento da consulta inicial.
- Nenhum erro de transmissão no momento da consulta inicial.
- Aumento do contador de pacotes descartados na recepção (RX dropped).

Em uma verificação realizada sem executar testes adicionais durante aproximadamente 30 segundos, o contador aumentou de 5.214 para 5.253, representando 39 novos descartes registrados.

A causa desses descartes não foi determinada neste laboratório.

Não foi possível estabelecer uma relação entre esse contador e uma falha de conectividade percebida nos testes.

Por isso, o resultado foi registrado como uma observação que pode ser investigada em uma análise posterior.

## 9. Verificação do NetworkManager

Foram utilizados:

```bash
nmcli device status
nmcli connection show --active
```

Os resultados identificaram a interface `enp1s0` conectada e a conexão `Wired connection 1` ativa.

Isso confirmou que o NetworkManager reconhecia a conexão de rede como operacional.

## 10. Ferramentas e comandos utilizados

| Comando | Finalidade |
|---|---|
| `ip -br link` | Identificação das interfaces de rede. |
| `ip -br addr` | Consulta de endereços IP. |
| `ip route` | Consulta da tabela de roteamento. |
| `ip route get` | Identificação da rota utilizada para um destino. |
| `ping` | Testes de conectividade. |
| `getent` | Verificação da resolução de nomes. |
| `tracepath` | Análise do caminho de rede e da PMTU. |
| `ip -s link` | Consulta das estatísticas da interface. |
| `nmcli` | Consulta do estado das conexões de rede. |

## 11. Resultado e aprendizados

Os testes realizados demonstraram que a interface estava ativa, a conexão era reconhecida pelo NetworkManager, havia uma rota padrão configurada e a máquina conseguia se comunicar com o gateway e destinos externos.

A resolução DNS também funcionou para consultas IPv4 e IPv6.

Durante a investigação, foi observada uma perda momentânea de pacotes e um aumento no contador de descartes RX da interface. A causa desses descartes não foi determinada e não houve alteração na configuração de rede.

O laboratório permitiu praticar conceitos de endereçamento IPv4, interfaces de rede, gateway, roteamento, DNS, conectividade e análise de estatísticas de interface.

## 12. Conclusão

O diagnóstico demonstrou que os principais componentes de conectividade da máquina estavam funcionando durante os testes realizados.

Não foi identificada uma falha persistente de comunicação que exigisse alteração na configuração da rede.

Também foi possível observar indicadores que mereceriam investigação complementar, especialmente o aumento dos pacotes descartados na recepção.

A atividade proporcionou experiência prática na utilização de ferramentas Linux para diagnóstico e análise de redes.
