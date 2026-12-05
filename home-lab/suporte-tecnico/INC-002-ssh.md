# INC-002 — Diagnóstico e recuperação do serviço SSH no Debian Linux

## Sobre o laboratório

Neste segundo laboratório, trabalhei com administração de serviços no Debian Linux, utilizando o SSH como objeto de estudo.

A proposta foi simular uma situação em que um servidor deixa de aceitar conexões remotas porque o serviço SSH foi interrompido.

Durante a atividade, verifiquei o funcionamento normal do serviço, interrompi sua execução propositalmente, analisei os registros do sistema e realizei os procedimentos para recuperar o acesso.

Esse laboratório dá continuidade ao anterior, no qual trabalhei com diagnóstico de conectividade e resolução DNS.

## 1. Ambiente utilizado

- Sistema operacional: Debian Linux.
- Virtualização: KVM/QEMU.
- Gerenciador de máquinas virtuais: Virt-Manager.
- Usuário: labuser.
- Serviço analisado: OpenSSH Server.
- Ferramentas: systemctl, ss, journalctl e SSH.

Todas as atividades foram realizadas dentro de uma máquina virtual, utilizando o console do Virt-Manager para administrar o sistema.

## 2. Entendendo o problema

O SSH é um protocolo utilizado para acessar e administrar computadores e servidores remotamente por meio de uma conexão segura.

Em ambientes de trabalho, ele é bastante utilizado para administrar servidores Linux sem precisar acessar fisicamente a máquina.

O cenário escolhido foi o seguinte:

Um usuário tenta acessar um servidor Linux por SSH, mas não consegue estabelecer uma conexão.

A suspeita é que o serviço responsável por receber essas conexões esteja parado.

O objetivo foi reproduzir essa situação e entender como identificar e resolver o problema.

## 3. Verificação inicial

Antes de provocar qualquer falha, comecei verificando se o serviço SSH estava funcionando normalmente.

### 3.1. Verificação do serviço

Comando utilizado:

```bash
systemctl status ssh --no-pager
```

O resultado apresentou:

```text
Active: active (running)
```

Isso indicou que o serviço estava ativo e em execução.

Também foi possível identificar o processo principal do servidor SSH, chamado `sshd`.

### 3.2. Verificação da porta 22

Comando utilizado:

```bash
sudo ss -tlnp | grep ':22'
```

O resultado mostrou que o processo `sshd` estava escutando na porta TCP 22, tanto em IPv4 quanto em IPv6.

Essa verificação foi importante para confirmar que o servidor estava preparado para receber conexões SSH.

### 3.3. Verificação da inicialização automática

Comando utilizado:

```bash
systemctl is-enabled ssh
```

Resultado:

```text
enabled
```

Isso significa que o serviço estava habilitado para iniciar automaticamente durante a inicialização do sistema.

### 3.4. Teste de conexão

Antes de iniciar a simulação, também testei uma conexão SSH local:

```bash
ssh -o StrictHostKeyChecking=accept-new labuser@127.0.0.1
```

A conexão foi estabelecida e consegui autenticar utilizando o usuário `labuser`.

Depois, utilizei:

```bash
whoami
```

Para confirmar que estava conectado com o usuário correto.

Com isso, verifiquei que o acesso SSH estava funcionando normalmente antes da simulação.

## 4. Simulando a falha

Depois de verificar o funcionamento normal do SSH, comecei a simulação.

Utilizei o seguinte comando para interromper o serviço:

```bash
sudo systemctl stop ssh
```

Esse comando solicita ao systemd que pare o serviço SSH.

Após executar a instrução, o servidor deixou de aceitar novas conexões.

A partir desse momento, comecei a investigar o comportamento do sistema.

## 5. Diagnóstico do problema

Depois de interromper o serviço, realizei novamente os testes anteriores.

### 5.1. Verificação do estado do serviço

Comando:

```bash
systemctl is-active ssh
```

Resultado:

```text
inactive
```

Isso confirmou que o serviço não estava mais em execução.

### 5.2. Verificação da porta 22

Comando:

```bash
sudo ss -tlnp | grep ':22'
```

Dessa vez, nenhum resultado foi apresentado.

Isso indicou que não existia nenhum processo escutando na porta 22 naquele momento.

### 5.3. Nova tentativa de conexão

Comando:

```bash
ssh -o ConnectTimeout=3 labuser@127.0.0.1
```

Resultado:

```text
ssh: connect to host 127.0.0.1 port 22: Connection refused
```

A mensagem demonstrou que a conexão estava sendo recusada porque não havia um serviço SSH disponível para recebê-la na porta 22.

Comparando os resultados anteriores e posteriores à simulação, consegui identificar que a interrupção do serviço foi responsável pela falha.

## 6. Análise dos registros do sistema

Depois de identificar o problema, consultei os registros do SSH utilizando:

```bash
sudo journalctl -u ssh -n 50 --no-pager -o cat
```

Entre as mensagens encontradas, algumas chamaram minha atenção:

```text
Stopping ssh.service - OpenBSD Secure Shell server...
ssh.service: Deactivated successfully.
Stopped ssh.service - OpenBSD Secure Shell server.
```

Essas mensagens mostram que o serviço recebeu uma solicitação de parada e foi encerrado.

Também encontrei:

```text
Received signal 15; terminating.
```

Esse registro indica que o processo recebeu o sinal SIGTERM, utilizado para solicitar seu encerramento.

Depois da recuperação, os registros passaram a apresentar mensagens como:

```text
Starting ssh.service - OpenBSD Secure Shell server...
Server listening on 0.0.0.0 port 22.
Server listening on :: port 22.
Started ssh.service - OpenBSD Secure Shell server.
```

Essas mensagens indicaram que o servidor voltou a iniciar e passou a escutar conexões em IPv4 e IPv6.

Também encontrei registros de autenticação:

```text
Accepted password for labuser from 127.0.0.1
pam_unix(sshd:session): session opened for user labuser
```

Isso confirmou que o usuário conseguiu se autenticar e abrir uma nova sessão SSH.

## 7. Recuperação do serviço

Depois de concluir a investigação, iniciei novamente o serviço utilizando:

```bash
sudo systemctl start ssh
```

Em seguida, realizei novas verificações para confirmar se o problema havia sido resolvido.

### 7.1. Verificação do estado

```bash
systemctl is-active ssh
```

Resultado:

```text
active
```

O serviço voltou a funcionar normalmente.

### 7.2. Verificação da inicialização automática

```bash
systemctl is-enabled ssh
```

Resultado:

```text
enabled
```

O serviço continuou habilitado para iniciar automaticamente com o sistema.

### 7.3. Verificação da porta

```bash
sudo ss -tlnp | grep ':22'
```

O resultado confirmou que o processo `sshd` voltou a escutar na porta TCP 22, em IPv4 e IPv6.

### 7.4. Teste final de conexão

Por último, realizei novamente uma conexão SSH local:

```bash
ssh labuser@127.0.0.1
```

A autenticação foi realizada com sucesso.

Depois de entrar, executei:

```bash
whoami
```

O resultado foi:

```text
labuser
```

Com esse teste, confirmei que o serviço estava funcionando novamente e permitindo novas conexões.

## 8. O que aprendi

Durante essa atividade, consegui praticar conceitos relacionados à administração de serviços no Linux.

Os principais aprendizados foram:

- Verificar o estado de serviços utilizando systemctl.
- Identificar processos que estão escutando em portas de rede.
- Entender a importância da porta TCP 22 para o SSH.
- Consultar registros do sistema utilizando journalctl.
- Interromper e iniciar serviços no Debian.
- Identificar mensagens relacionadas ao encerramento de processos.
- Testar conexões SSH e verificar a autenticação de usuários.
- Diferenciar um serviço ativo de um serviço habilitado para iniciar com o sistema.

Também pude entender melhor como o systemd gerencia os serviços do Linux e como os registros do sistema ajudam a investigar problemas.

## 9. Conclusão

Neste laboratório, consegui reproduzir uma situação em que um servidor Linux deixa de aceitar conexões SSH devido à interrupção do serviço responsável por esse acesso.

Através dos testes, identifiquei que o serviço estava inativo, que a porta 22 não possuía nenhum processo escutando e que as tentativas de conexão retornavam a mensagem `Connection refused`.

Após analisar os registros do sistema, consegui confirmar a interrupção do serviço e entender como o encerramento aconteceu.

A solução foi iniciar novamente o SSH e realizar novos testes para verificar se o acesso havia sido restabelecido.

Foi um exercício interessante para entender melhor a administração de serviços no Linux e a importância do SSH no gerenciamento de servidores.

---

**Projeto:** Home Lab — Suporte Técnico, Redes e Cybersecurity  
**Laboratório:** INC-002  
**Sistema:** Debian Linux  
**Status:** Concluído — serviço SSH recuperado e conexão validada.
