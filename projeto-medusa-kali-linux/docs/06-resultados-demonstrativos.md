# 06 — Modelo de resultados e análise

> **Nota de integridade:** os cenários, valores e trechos de saída abaixo são exemplos didáticos para demonstrar como apresentar resultados. Não representam uma execução real nem comprovam que um serviço foi comprometido. Ao concluir o laboratório, substitua-os por evidências e observações próprias.

## 1. FTP — exemplo de interpretação

**Cenário didático:** serviço FTP de uma VM vulnerável isolada, com uma conta de laboratório e senha fraca intencionalmente configurada.

| Item | Exemplo ilustrativo |
|---|---|
| Serviço | FTP |
| Ambiente | VM vulnerável local |
| Condição avaliada | Política de senha fraca |
| Resultado didático | Uma credencial de laboratório poderia ser adivinhada se não houver controles adequados |
| Risco | Acesso não autorizado e exposição de arquivos |
| Mitigação | Desabilitar FTP quando desnecessário; preferir SFTP/FTPS; senhas fortes; restrição de origem e monitoramento |

**Exemplo de registro (não é log real):**

```text
[EXEMPLO DIDÁTICO]
Serviço avaliado: FTP
Alvo: <IP-DA-VM-DE-LABORATORIO>
Conta: usuario_teste
Observação: cenário configurado para demonstrar o risco de senha fraca.
Resultado de autenticação: preencher após execução real.
```

## 2. DVWA — exemplo de interpretação

**Cenário didático:** formulário de login em ambiente DVWA local. A avaliação observa se o sistema limita tentativas e se registra falhas.

| Controle | Exemplo de observação a verificar |
|---|---|
| Mensagem de erro | Verificar se revela se o usuário existe |
| Limite de tentativas | Verificar se há limitação ou atraso |
| Registro de eventos | Verificar se falhas são registradas |
| Proteções de requisição | Verificar tokens e gestão de sessão |

**Conclusão didática:** um formulário sem limitação de tentativas, monitoramento ou proteção adequada pode facilitar tentativas automatizadas. Confirme esses pontos na instância usada no laboratório antes de descrevê-los como achados.

## 3. SMB — exemplo de interpretação

**Cenário didático:** estudo do risco de testar uma senha comum em várias contas de laboratório.

| Item | Exemplo ilustrativo |
|---|---|
| Serviço | SMB |
| Técnica estudada | Password spraying |
| Risco | Comprometimento de múltiplas contas que compartilham senha fraca |
| Indicador defensivo | Falhas distribuídas entre diferentes usuários e origem comum |
| Mitigação | MFA, bloqueio de senhas comuns, segmentação e análise agregada de logs |

**Exemplo de evento (não é log real):**

```text
[EXEMPLO DIDÁTICO]
Origem: <IP-DA-VM-KALI>
Serviço: SMB
Evento: sequência de falhas de autenticação em contas de teste
Ação defensiva recomendada: correlacionar falhas por origem, usuário e intervalo de tempo.
```

## 4. Matriz consolidada de risco

| Cenário | Risco potencial | Prioridade sugerida | Controle |
|---|---|---|---|
| FTP com senha fraca | Acesso indevido | Alta | Remover FTP inseguro e reforçar autenticação |
| DVWA sem limitação | Tentativas automatizadas | Alta | Rate limiting, atraso e monitoramento |
| SMB com contas reutilizando senha | Comprometimento de várias contas | Alta | MFA, senhas únicas e detecção de spraying |

As prioridades acima são uma avaliação didática genérica, não uma classificação derivada de medições do laboratório.

## 5. Como transformar o modelo em relatório de execução

Para cada cenário:
1. Registre data, versão da ferramenta e configuração do laboratório.
2. Identifique o endereço privado da VM alvo.
3. Faça o teste somente dentro do escopo autorizado.
4. Guarde a saída original e uma captura de tela.
5. Descreva o que ocorreu, inclusive quando não houver sucesso.
6. Atualize as tabelas deste documento com fatos observados.

Não publique senhas, cookies, tokens, dados pessoais ou informações de redes externas.
