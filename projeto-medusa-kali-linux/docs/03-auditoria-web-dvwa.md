# 03 — Avaliação de autenticação Web com DVWA

## Objetivo

Estudar como formulários de login podem ser expostos a tentativas automatizadas e quais controles reduzem esse risco.

## Preparação

1. Execute DVWA apenas em ambiente local isolado.
2. Acesse a instância pelo IP privado da VM de laboratório.
3. Siga a documentação oficial do projeto para configuração.
4. Registre o nível de segurança selecionado.
5. Use exclusivamente contas fictícias criadas para a atividade.

Documentação: https://github.com/digininja/DVWA

## Metodologia

- Observe a resposta de uma tentativa manual inválida.
- Verifique se mensagens de erro revelam a existência de usuários.
- Investigue limitação de tentativas, atrasos e registro de eventos.
- Observe tokens anti-CSRF e gestão de sessão.
- Se a aula exigir automação, siga o procedimento do instrutor e limite-o à instância DVWA local.

A disponibilidade e os parâmetros de módulos HTTP variam entre ferramentas e versões. Não presuma que parâmetros de FTP funcionem em formulários web.

## Registro

- URL local:
- Nível de segurança:
- Controles identificados:
- Resposta a login inválido:
- Limitação de tentativas observada:
- Evidência:
- Conclusão:

## Mitigações

Aplicar rate limiting, atrasos progressivos, MFA quando adequado, mensagens de erro genéricas, proteção de sessão e monitoramento de eventos.

Os exemplos didáticos de resultados estão em [`06-resultados-demonstrativos.md`](06-resultados-demonstrativos.md); não os apresente como observações reais.
