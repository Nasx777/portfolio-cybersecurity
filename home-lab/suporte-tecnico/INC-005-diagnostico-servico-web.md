# INC-005 — Diagnóstico e recuperação de serviço web no Linux

**Categoria:** Suporte técnico  
**Sistema operacional:** Debian GNU/Linux 13 (Trixie)  
**Serviço analisado:** Nginx  
**Ambiente:** Máquina virtual Linux  
**Data:** 09/12/2026  
**Status:** Concluído

## 1. Objetivo

Simular uma situação de indisponibilidade de um servidor web Linux, investigar a causa, identificar os efeitos da interrupção e realizar a recuperação do serviço.

O laboratório teve como objetivo praticar gerenciamento de serviços, análise de processos, verificação de portas de rede e consulta de logs do sistema.

## 2. Cenário

Foi preparado um ambiente Debian com o servidor web Nginx instalado e funcionando.

Inicialmente, foi verificado que o servidor respondia corretamente às solicitações HTTP locais.

Em seguida, foi realizada uma interrupção manual e controlada do serviço para simular uma indisponibilidade.

A atividade foi realizada exclusivamente na máquina virtual, sem afetar serviços externos.

## 3. Preparação e verificação inicial

Foram instalados o Nginx e o curl:

```bash
sudo apt update
sudo apt install nginx curl
```

O estado inicial do serviço foi consultado:

```bash
sudo systemctl status nginx --no-pager
```

O resultado indicou que o Nginx estava ativo e em execução.

Também foi realizado um teste HTTP local:

```bash
curl -I http://127.0.0.1
```

Resultado:

```text
HTTP/1.1 200 OK
Server: nginx
```

A resposta confirmou que o servidor estava funcionando e atendendo às solicitações.

## 4. Simulação da indisponibilidade

Para simular a interrupção do serviço, foi executado:

```bash
sudo systemctl stop nginx
```

Em seguida, o estado do serviço foi verificado:

```bash
systemctl is-active nginx
```

Resultado:

```text
inactive
```

Uma nova tentativa de acesso HTTP foi realizada:

```bash
curl -I --max-time 3 http://127.0.0.1
```

Resultado:

```text
curl: (7) Failed to connect to 127.0.0.1 port 80
```

A mensagem demonstrou que o servidor não estava aceitando conexões na porta TCP 80.

## 5. Investigação

Após reproduzir o problema, foram realizadas verificações para identificar a condição do serviço e da porta utilizada pelo servidor.

### 5.1. Estado do serviço

```bash
sudo systemctl status nginx --no-pager
```

O resultado apresentou o serviço como `inactive (dead)`.

Os registros também mostraram que o processo havia sido encerrado com sucesso.

### 5.2. Verificação da porta TCP 80

```bash
sudo ss -ltnp 'sport = :80'
```

Nenhum processo foi apresentado na consulta.

Isso confirmou que não havia um serviço escutando na porta TCP 80 naquele momento.

### 5.3. Análise dos registros

```bash
sudo journalctl -u nginx -n 20 --no-pager
```

Os registros mostraram eventos relacionados à interrupção do serviço:

- Solicitação de parada do Nginx.
- Desativação concluída com sucesso.
- Serviço interrompido.

Não foram identificados erros de configuração ou falhas espontâneas nos registros apresentados.

## 6. Causa identificada

A indisponibilidade ocorreu porque o serviço Nginx foi interrompido manualmente durante a simulação.

Com o serviço parado, nenhum processo permanecia escutando na porta TCP 80, impedindo o atendimento das solicitações HTTP.

Portanto, a causa do problema foi a interrupção controlada do serviço, e não uma falha espontânea do sistema.

## 7. Solução aplicada

Para recuperar o servidor web, foi executado:

```bash
sudo systemctl start nginx
```

O serviço foi iniciado novamente.

## 8. Validação da recuperação

Após a recuperação, foram realizadas novas verificações.

### 8.1. Estado do serviço

```bash
systemctl is-active nginx
```

Resultado: `active`.

### 8.2. Verificação da porta

```bash
sudo ss -ltnp 'sport = :80'
```

A consulta confirmou novamente a presença do Nginx escutando na porta TCP 80.

### 8.3. Teste HTTP

```bash
curl -I http://127.0.0.1
```

Resultado:

```text
HTTP/1.1 200 OK
Server: nginx
```

A resposta confirmou que o servidor voltou a atender às solicitações.

### 8.4. Inicialização automática

```bash
systemctl is-enabled nginx
```

Resultado: `enabled`.

Isso confirmou que o serviço estava habilitado para iniciar automaticamente durante a inicialização do sistema.

## 9. Ferramentas e comandos utilizados

| Ferramenta ou comando | Finalidade |
|---|---|
| `apt` | Instalação de pacotes. |
| `systemctl` | Gerenciamento e consulta de serviços. |
| `ss` | Verificação de portas e sockets em escuta. |
| `journalctl` | Consulta dos registros do serviço. |
| `curl` | Teste de comunicação HTTP. |
| `nginx` | Servidor web utilizado no laboratório. |

## 10. Resultado e aprendizados

O laboratório foi concluído com sucesso.

Foi possível simular a indisponibilidade de um serviço web, investigar sua condição utilizando ferramentas do Linux e identificar a ausência de um processo escutando na porta TCP 80.

A recuperação foi realizada por meio do gerenciamento do serviço com systemd e validada com novas verificações de estado, porta e resposta HTTP.

Durante a atividade, foram praticados conceitos de administração de serviços Linux, diagnóstico de falhas, análise de logs, portas de rede e recuperação de serviços.

## 11. Conclusão

A atividade demonstrou um procedimento básico de atendimento a um incidente de indisponibilidade de serviço web em ambiente Linux.

A investigação permitiu identificar a causa da interrupção, aplicar a recuperação adequada e confirmar o retorno do funcionamento do servidor.

O exercício também reforçou a importância de utilizar diferentes ferramentas de diagnóstico para validar um serviço, em vez de depender apenas de uma única verificação.
