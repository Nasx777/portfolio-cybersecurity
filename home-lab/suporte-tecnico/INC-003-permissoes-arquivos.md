# INC-003 — Diagnóstico e correção de permissões de arquivos no Linux

**Categoria:** Suporte técnico  
**Sistema operacional:** Debian GNU/Linux 13 (Trixie)  
**Ambiente:** Máquina virtual Linux  
**Data:** 06/12/2026  
**Status:** Concluído

## 1. Objetivo

Simular um problema de acesso a arquivos no Linux, investigar as permissões configuradas e aplicar uma correção para permitir que um usuário autorizado consiga ler um relatório sem receber permissão de escrita.

## 2. Cenário

Foi criado um cenário fictício no qual um funcionário precisava acessar um relatório interno, mas recebia uma mensagem de acesso negado.

Para reproduzir o problema, foram criados:

- Um grupo chamado `equipe-relatorios`.
- Um usuário chamado `funcionario`.
- Uma pasta isolada para o laboratório.
- Um arquivo fictício chamado `relatorio.txt`.

O arquivo foi inicialmente criado com proprietário e grupo `root`, utilizando permissões restritivas.

## 3. Investigação

Foram utilizados os seguintes comandos:

```bash
whoami
hostname
id
cat /etc/os-release
```

Esses comandos permitiram identificar o usuário atual, o hostname, os grupos e a versão do sistema operacional.

Para investigar o arquivo, foram utilizados:

```bash
ls -l /tmp/inc003-lab
id funcionario
stat /tmp/inc003-lab/relatorio.txt
```

A análise identificou que o arquivo possuía as seguintes permissões:

```text
-rw------- 1 root root relatorio.txt
```

O usuário `funcionario` pertencia ao grupo `equipe-relatorios`, mas o arquivo estava associado ao grupo `root`.

Além disso, as permissões configuradas impediam que outros usuários e grupos acessassem o conteúdo.

A tentativa de leitura confirmou o problema:

```bash
sudo -u funcionario cat /tmp/inc003-lab/relatorio.txt
```

Resultado:

```text
Permissão negada
```

## 4. Causa identificada

O problema estava relacionado à configuração incorreta do grupo proprietário e às permissões do arquivo.

O funcionário pertencia ao grupo destinado ao acesso aos relatórios, mas o arquivo não estava associado a esse grupo.

As permissões `600` permitiam leitura e escrita somente ao proprietário.

## 5. Solução aplicada

Primeiramente, o grupo proprietário foi alterado:

```bash
sudo chown root:equipe-relatorios /tmp/inc003-lab/relatorio.txt
```

Em seguida, foram configuradas as permissões:

```bash
sudo chmod 640 /tmp/inc003-lab/relatorio.txt
```

A configuração `640` estabelece:

- Proprietário (`root`): leitura e escrita.
- Grupo (`equipe-relatorios`): somente leitura.
- Outros usuários: sem permissões.

## 6. Validação

Após a correção, foram realizadas novas verificações:

```bash
ls -l /tmp/inc003-lab
```

Resultado:

```text
-rw-r----- 1 root equipe-relatorios 54 relatorio.txt
```

A leitura pelo funcionário foi testada novamente:

```bash
sudo -u funcionario cat /tmp/inc003-lab/relatorio.txt
```

Resultado:

```text
Relatorio interno - Dados ficticios para laboratorio.
```

Também foram verificadas as permissões de leitura e escrita:

```bash
sudo -u funcionario test -r /tmp/inc003-lab/relatorio.txt
```

Resultado: leitura permitida.

```bash
sudo -u funcionario test -w /tmp/inc003-lab/relatorio.txt
```

Resultado: escrita negada.

## 7. Ferramentas e comandos utilizados

- `whoami`: identificação do usuário atual.
- `hostname`: identificação do nome da máquina.
- `id`: consulta de usuários e grupos.
- `groupadd`: criação de grupos.
- `useradd`: criação de usuários.
- `usermod`: gerenciamento de grupos de usuários.
- `ls -l`: visualização de permissões.
- `stat`: consulta de informações detalhadas dos arquivos.
- `chmod`: alteração de permissões.
- `chown`: alteração de proprietário e grupo.
- `sudo -u`: execução de comandos como outro usuário.

## 8. Resultado e aprendizados

O problema foi resolvido com sucesso. O funcionário passou a conseguir ler o relatório, mas continuou sem permissão para modificá-lo.

Durante o laboratório, foram praticados conceitos de propriedade de arquivos, gerenciamento de usuários e grupos, permissões Linux e princípio do menor privilégio.

O exercício também demonstrou a importância de investigar a configuração de acesso antes de realizar alterações no sistema.

## 9. Conclusão

O laboratório permitiu simular uma situação comum de suporte técnico em ambientes Linux, realizar a investigação do problema e aplicar uma correção controlada.

A solução foi validada por meio de testes de leitura e escrita, confirmando que o acesso necessário foi concedido sem liberar permissões adicionais.
