# SEC-001 — Auditoria e configuração de firewall no Debian Linux

**Categoria:** Segurança cibernética  
**Sistema operacional:** Debian GNU/Linux 13 (Trixie)  
**Ferramenta:** UFW (Uncomplicated Firewall)  
**Ambiente:** Máquina virtual Linux  
**Data:** 07/12/2026  
**Status:** Concluído

## 1. Objetivo

Realizar uma auditoria inicial das configurações de firewall de um sistema Linux, instalar e configurar o UFW e validar o funcionamento das regras de controle de tráfego.

O objetivo foi compreender como um firewall controla conexões de entrada e saída, além de praticar a criação, autorização e remoção de regras.

## 2. Cenário

Foi utilizado um ambiente Debian virtualizado para simular a configuração de segurança de um servidor Linux.

A atividade envolveu a análise dos serviços em execução, identificação das regras existentes e configuração de uma política defensiva de firewall.

## 3. Auditoria inicial

Primeiramente, foi verificada a presença do UFW:

```bash
command -v ufw
```

O comando não retornou um caminho, indicando que a ferramenta não estava instalada.

Também foi consultado o estado do firewall:

```bash
sudo ufw status verbose
```

Inicialmente, o UFW não estava disponível no sistema.

Em seguida, foi realizada uma consulta ao conjunto de regras do nftables:

```bash
sudo nft list ruleset
```

Nenhuma regra foi apresentada na consulta inicial.

Foi utilizada a ferramenta `ss` para identificar serviços aguardando conexões:

```bash
sudo ss -tulpen
```

Durante a análise, foram identificados serviços como SSH, CUPS e Avahi.

O estado do SSH foi verificado:

```bash
sudo systemctl is-active ssh
```

Resultado: `active`.

## 4. Instalação do UFW

O UFW foi instalado utilizando o gerenciador de pacotes do Debian:

```bash
sudo apt update
sudo apt install ufw
```

Após a instalação, foi verificado o estado do firewall:

```bash
sudo ufw status verbose
```

Resultado inicial: `inactive`.

Também foram consultados os perfis de aplicação disponíveis:

```bash
sudo ufw app list
```

Foi identificado o perfil `OpenSSH`.

A configuração IPv6 foi verificada:

```bash
grep '^IPV6=' /etc/default/ufw
```

Resultado:

```text
IPV6=yes
```

Isso confirmou que o UFW estava configurado para gerenciar regras IPv6 também.

## 5. Configuração das políticas de firewall

Foi definida uma política restritiva para conexões de entrada e permissiva para conexões de saída.

### 5.1. Bloquear conexões de entrada por padrão

```bash
sudo ufw default deny incoming
```

### 5.2. Permitir conexões de saída

```bash
sudo ufw default allow outgoing
```

### 5.3. Permitir SSH

Como o serviço SSH estava ativo, foi adicionada uma regra para preservar seu acesso:

```bash
sudo ufw allow OpenSSH
```

### 5.4. Ativar o firewall

Após configurar as regras necessárias:

```bash
sudo ufw enable
```

O firewall foi ativado com sucesso.

A configuração resultante passou a utilizar bloqueio de entrada por padrão e permissão de saída, mantendo o SSH autorizado.

## 6. Teste prático de bloqueio e autorização

Para validar o comportamento do firewall, foi criado um servidor HTTP temporário utilizando o módulo `http.server` do Python.

Primeiramente, foi criada uma pasta de teste:

```bash
mkdir -p ~/sec001-web-test
```

Foi criado um arquivo HTML fictício:

```bash
echo "Cyber Analyzer - Firewall Test" > ~/sec001-web-test/index.html
```

O servidor foi iniciado na porta TCP 8080:

```bash
cd ~/sec001-web-test
python3 -m http.server 8080 --bind 0.0.0.0
```

O Fedora, utilizado como sistema hospedeiro, foi empregado para testar a comunicação com a VM Debian.

### 6.1. Primeiro teste: porta não autorizada

Foi executado no Fedora:

```bash
curl --connect-timeout 3 http://IP_DA_VM:8080
```

A conexão não foi estabelecida.

Esse resultado foi compatível com a política de bloqueio de conexões de entrada do firewall.

### 6.2. Segundo teste: autorização da porta

Foi adicionada uma regra temporária:

```bash
sudo ufw allow 8080/tcp
```

O teste foi repetido no Fedora:

```bash
curl --connect-timeout 3 http://IP_DA_VM:8080
```

Resultado:

```text
Cyber Analyzer - Firewall Test
```

A comunicação foi estabelecida após a autorização da porta.

### 6.3. Terceiro teste: remoção da regra

Após confirmar o funcionamento, a autorização temporária foi removida:

```bash
sudo ufw delete allow 8080/tcp
```

O teste de conexão foi repetido e voltou a falhar.

Isso confirmou que a remoção da regra restabeleceu o bloqueio da porta TCP 8080.

O servidor HTTP temporário também foi encerrado.

## 7. Verificação final

Foram utilizados:

```bash
sudo ufw status numbered
sudo ufw status verbose
```

A verificação final confirmou que o firewall continuava ativo, com a política de entrada restritiva, a saída permitida e a autorização SSH preservada.

A regra temporária da porta 8080 não permaneceu na configuração final.

## 8. Ferramentas e conceitos utilizados

| Ferramenta ou comando | Finalidade |
|---|---|
| `ufw` | Gerenciamento de regras de firewall. |
| `nft` | Consulta das regras do nftables. |
| `ss` | Identificação de serviços e portas em escuta. |
| `systemctl` | Verificação do estado de serviços. |
| `apt` | Instalação de pacotes. |
| `curl` | Teste de comunicação HTTP. |
| `http.server` | Criação de um servidor HTTP temporário. |
| `TCP` | Protocolo utilizado no teste da porta 8080. |

## 9. Resultado e aprendizados

O laboratório foi concluído com sucesso.

Foi possível instalar e configurar o UFW, estabelecer políticas de entrada e saída, preservar o acesso SSH e validar o comportamento das regras por meio de testes reais de comunicação entre a VM Debian e o Fedora hospedeiro.

O teste da porta TCP 8080 demonstrou que o firewall bloqueava o acesso inicialmente, permitia a conexão após a criação da regra e voltava a bloquear após sua remoção.

A atividade permitiu praticar administração de firewall, controle de portas, políticas de tráfego e princípio do menor privilégio.

## 10. Conclusão

A atividade demonstrou como configurar e validar um firewall em um ambiente Linux.

Além da configuração, foram realizados testes práticos para comprovar o comportamento das regras, evitando depender exclusivamente da visualização das configurações.

O exercício contribuiu para o desenvolvimento de conhecimentos em segurança defensiva, administração Linux e controle de tráfego de rede.
