# INC-004 — Diagnóstico de uso de armazenamento no Linux

**Categoria:** Suporte técnico  
**Sistema operacional:** Debian GNU/Linux 13 (Trixie)  
**Ambiente:** Máquina virtual Linux  
**Data:** 07/12/2026  
**Status:** Concluído

## 1. Objetivo

Investigar o uso de armazenamento em um sistema Linux, identificar arquivos que ocupam espaço e realizar uma limpeza controlada para recuperar espaço disponível.

## 2. Cenário

Foi simulado um chamado de suporte técnico relacionado ao consumo de armazenamento de uma máquina Linux.

O objetivo foi praticar procedimentos de diagnóstico, identificação de arquivos grandes e recuperação de espaço.

A simulação foi realizada em uma pasta isolada, sem comprometer arquivos pessoais ou configurações do sistema.

## 3. Análise inicial

Foram utilizados os seguintes comandos:

```bash
df -h / /tmp
df -i / /tmp
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Os resultados mostraram:

- Partição principal `/` com aproximadamente 24 GB.
- Aproximadamente 4,2 GB utilizados.
- Cerca de 18 GB disponíveis.
- Utilização inicial de 19%.
- Utilização de inodes em aproximadamente 8%.

Também foi identificado que `/tmp` estava montado como `tmpfs`, utilizando memória em vez da partição principal de armazenamento.

## 4. Simulação de consumo de armazenamento

Foi criada uma pasta exclusiva para o laboratório:

```bash
mkdir -p ~/inc004-lab
```

Em seguida, foi criado um arquivo de teste de 64 MB:

```bash
fallocate -l 64M ~/inc004-lab/arquivo-grande-teste.bin
```

Para verificar o tamanho do arquivo, foi utilizado:

```bash
ls -lh ~/inc004-lab/
```

O comando apresentou um tamanho de 64 MB.

Depois, foi utilizado:

```bash
du -sh ~/inc004-lab/
```

O resultado apresentou aproximadamente 65 MB de espaço ocupado.

A utilização da partição principal passou de 19% para 20%.

## 5. Investigação dos arquivos

Para identificar os arquivos e seus respectivos tamanhos, foram utilizados:

```bash
du -ah ~/inc004-lab | sort -h
```

Também foi realizada uma busca por arquivos maiores que 10 MB:

```bash
find ~/inc004-lab -type f -size +10M -ls
```

A investigação identificou o arquivo de teste criado anteriormente, permitindo localizar o responsável pelo consumo adicional de armazenamento.

## 6. Solução aplicada

Após identificar o arquivo, foi realizada uma remoção controlada:

```bash
rm -i ~/inc004-lab/arquivo-grande-teste.bin
```

A opção `-i` solicita confirmação antes da exclusão.

A remoção foi realizada somente no arquivo fictício utilizado na simulação.

## 7. Validação

Após a limpeza, foram executados novamente:

```bash
du -sh ~/inc004-lab/
df -h /
ls -lh ~/inc004-lab/
```

Os resultados confirmaram que o arquivo havia sido removido e que a utilização da partição principal retornou de 20% para 19%.

O espaço ocupado pelo arquivo de teste foi liberado.

## 8. Ferramentas e comandos utilizados

| Comando | Finalidade |
|---|---|
| `df -h` | Consultar espaço utilizado e disponível. |
| `df -i` | Consultar utilização de inodes. |
| `lsblk` | Identificar dispositivos e partições. |
| `mkdir` | Criar diretórios. |
| `fallocate` | Criar arquivo de teste. |
| `ls -lh` | Consultar tamanho de arquivos. |
| `du -sh` | Analisar espaço ocupado por diretórios. |
| `du -ah` | Listar consumo de arquivos e diretórios. |
| `sort -h` | Ordenar resultados por tamanho. |
| `find` | Localizar arquivos por tamanho. |
| `rm -i` | Remover arquivos com confirmação. |

## 9. Resultado e aprendizados

O laboratório foi concluído com sucesso.

Foi possível identificar o arquivo responsável pelo consumo adicional de armazenamento, realizar sua remoção controlada e verificar a recuperação do espaço disponível.

Durante a atividade, foram praticados conceitos de armazenamento Linux, sistemas de arquivos, inodes, análise de diretórios e identificação de arquivos grandes.

Também foi possível compreender a diferença entre o tamanho lógico de um arquivo e o espaço efetivamente contabilizado pelo sistema de arquivos.

## 10. Conclusão

A atividade permitiu simular uma situação comum de suporte técnico em ambientes Linux.

O diagnóstico foi realizado utilizando ferramentas nativas do sistema, e a solução foi validada por meio de novas consultas ao armazenamento.

O laboratório demonstrou a importância de investigar o consumo de disco antes de realizar qualquer limpeza, evitando exclusões desnecessárias e alterações indevidas no sistema.
