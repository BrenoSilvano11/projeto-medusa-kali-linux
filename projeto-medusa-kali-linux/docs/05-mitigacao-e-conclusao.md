# 05 — Mitigação e conclusão

## Matriz de riscos

| Risco | Impacto possível | Controle |
|---|---|---|
| Senhas fracas/reutilizadas | Acesso não autorizado | Senhas únicas e bloqueio de senhas comuns |
| Tentativas ilimitadas | Adivinhação automatizada | Limites e atrasos progressivos |
| Ausência de MFA | Comprometimento com senha isolada | Autenticação multifator |
| Enumeração de usuários | Ataques direcionados | Restringir informações expostas |
| Serviços expostos sem necessidade | Maior superfície de ataque | Desabilitar serviços e filtrar portas |
| Falta de monitoramento | Ataques não detectados | Logs, alertas e resposta a incidentes |
| FTP sem criptografia | Exposição de credenciais em trânsito | SFTP ou FTPS |

## Recomendações

1. Manter inventário de serviços e desabilitar os desnecessários.
2. Aplicar atualizações de segurança.
3. Exigir MFA em contas importantes.
4. Bloquear senhas comuns e reutilizadas.
5. Correlacionar falhas por conta, origem e período.
6. Aplicar menor privilégio.
7. Segmentar redes e restringir serviços a origens autorizadas.
8. Realizar auditorias periódicas com autorização formal.

## Conclusão — personalize após a atividade

O estudo de autenticação em FTP, aplicações web e SMB evidencia que a proteção de credenciais depende de várias camadas. Senhas fortes são importantes, mas devem ser acompanhadas de MFA, limitação de tentativas, segmentação, atualização dos sistemas e monitoramento. A realização de testes em laboratório isolado permite compreender fragilidades sem colocar sistemas de terceiros em risco.

Atualize a conclusão para refletir os testes e aprendizados que você realmente realizou.

## Referências

- https://www.kali.org/docs/
- https://github.com/jmk-foofus/medusa
- https://github.com/digininja/DVWA
- https://docs.rapid7.com/metasploit/metasploitable-2/
- https://www.virtualbox.org/manual/
- https://nmap.org/book/man.html
