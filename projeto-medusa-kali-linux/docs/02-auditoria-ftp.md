# 02 — Auditoria controlada de autenticação FTP

## Objetivo

Estudar os riscos de credenciais fracas em FTP e como tentativas repetidas podem ser detectadas.

## Preparação

Use somente um serviço FTP ativo em uma VM de laboratório que você controla. No Kali, consulte:

```bash
medusa -h
medusa -d
```

Confirme na documentação da versão instalada se o módulo FTP está disponível e quais parâmetros ele aceita. As listas fictícias estão em `wordlists/`.

## Procedimento

Faça uma avaliação de baixa intensidade, limitada ao IP privado da VM de laboratório. Revise cuidadosamente alvo, módulo, usuário e lista de senhas antes de executar. Não use credenciais reais ou listas vazadas.

Observe disponibilidade do serviço, resposta a autenticação inválida, registros de falhas e eventual limitação de tentativas.

## Registro

- Data:
- IP privado da VM:
- Versão do Medusa:
- Serviço/porta:
- Resultado observado:
- Evidência:
- Limitações:

## Análise

Uma senha fraca combinada com ausência de limitação de tentativas pode facilitar acesso indevido. Recomenda-se desabilitar FTP quando não necessário, preferir SFTP/FTPS, restringir origens e monitorar falhas.

Consulte [`06-resultados-demonstrativos.md`](06-resultados-demonstrativos.md) para um modelo didático de apresentação; os exemplos não são resultados de execução real.
