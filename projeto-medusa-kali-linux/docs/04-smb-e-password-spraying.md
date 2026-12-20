# 04 — SMB e conceito de password spraying

## Objetivo

Compreender enumeração de usuários e password spraying no contexto de autenticação SMB.

## Conceitos

- **Força bruta:** tenta várias senhas contra uma conta ou conjunto de contas.
- **Password spraying:** testa uma ou poucas senhas comuns contra várias contas.
- **Enumeração:** identifica nomes de contas válidas e pode facilitar ataques direcionados.

## Escopo

Estude o serviço somente em uma VM que você controla, em rede isolada. Não enumere usuários de domínios, empresas ou redes externas.

## Roteiro de análise

1. Identifique se SMB está habilitado no alvo de laboratório.
2. Registre versão e configuração observadas.
3. Avalie quais informações de contas são expostas por configurações permissivas.
4. Estude os indicadores defensivos e os registros de autenticação.
5. Não tente acessar dados que não sejam necessários ao exercício.

## Registro

- Serviço e versão:
- Informações expostas:
- Controles observados:
- Evidência:
- Limitações:

## Mitigações

MFA, bloqueio de senhas comuns, monitoramento agregado de falhas, desativação de SMBv1 quando desnecessário, firewall, segmentação e princípio do menor privilégio.

Veja [`06-resultados-demonstrativos.md`](06-resultados-demonstrativos.md) para exemplos didáticos, não resultados de execução real.
