# Auditoria de autenticação em laboratório com Kali Linux e Medusa

> **Projeto educacional de cibersegurança.** Os exemplos de resultados e saídas deste repositório são demonstrativos; substitua-os pelos registros obtidos no seu próprio laboratório antes de apresentar o trabalho como execução prática.

## Objetivo

Documentar uma avaliação controlada de autenticação com Kali Linux e Medusa, usando ambientes intencionalmente vulneráveis. O projeto aborda FTP, formulários web com DVWA e os riscos de enumeração de usuários e password spraying em SMB, além de medidas de prevenção.

## Escopo e segurança

- Ambiente previsto: máquinas virtuais locais no VirtualBox.
- Sistemas: Kali Linux, Metasploitable 2 e DVWA.
- Rede: Host-only ou rede Interna, sem exposição à internet.
- Alvos permitidos: somente VMs próprias e configuradas para o laboratório.
- Não testar contas, serviços, sites ou redes de terceiros.

## Estrutura

```text
.
├── README.md
├── docs/
│   ├── 01-configuracao-do-laboratorio.md
│   ├── 02-auditoria-ftp.md
│   ├── 03-auditoria-web-dvwa.md
│   ├── 04-smb-e-password-spraying.md
│   ├── 05-mitigacao-e-conclusao.md
│   └── 06-resultados-demonstrativos.md
├── wordlists/
│   ├── usuarios-lab.txt
│   └── senhas-lab.txt
└── images/
```

## Cenários abordados

| Cenário | Aprendizado | Documento |
|---|---|---|
| FTP | Riscos de credenciais fracas e tentativas repetidas | [Auditoria FTP](docs/02-auditoria-ftp.md) |
| Web / DVWA | Proteções de formulários e autenticação | [Auditoria Web](docs/03-auditoria-web-dvwa.md) |
| SMB | Enumeração e password spraying | [SMB](docs/04-smb-e-password-spraying.md) |
| Resultados | Modelo de análise e exemplos didáticos | [Resultados demonstrativos](docs/06-resultados-demonstrativos.md) |
| Prevenção | Controles e recomendações | [Mitigação](docs/05-mitigacao-e-conclusao.md) |

## Ferramenta

O Medusa é uma ferramenta de auditoria de autenticação. Consulte a ajuda da versão instalada antes de usar:

```bash
medusa -h
medusa -d
```

As listas de `wordlists/` são fictícias e exclusivas para o laboratório. Não use senhas pessoais ou listas provenientes de vazamentos.

## Registro de execução real

Preencha esta tabela depois de realizar os testes no seu ambiente:

| Teste | Data | Alvo do laboratório | Resultado observado | Evidência |
|---|---|---|---|---|
| FTP | A preencher | A preencher | A preencher | `images/` |
| DVWA | A preencher | A preencher | A preencher | `images/` |
| SMB | A preencher | A preencher | A preencher | `images/` |

## Recomendações principais

- Senhas longas, únicas e bloqueio de senhas comuns.
- MFA sempre que disponível.
- Limitação de tentativas e atrasos progressivos.
- Monitoramento de falhas por usuário, origem e período.
- Desabilitar contas padrão e serviços desnecessários.
- Restringir SMB e FTP por firewall e segmentação.
- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Manter sistemas e aplicações atualizados.

## Referências

- [Kali Linux — documentação](https://www.kali.org/docs/)
- [Medusa — projeto](https://github.com/jmk-foofus/medusa)
- [DVWA — projeto](https://github.com/digininja/DVWA)
- [Metasploitable 2 — Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [VirtualBox — manual](https://www.virtualbox.org/manual/)
- [Nmap — manual](https://nmap.org/book/man.html)

## Sobre

Projeto de estudos em Cibersegurança, com foco em auditoria de autenticação, documentação técnica e mitigação.

**Autor:** [Seu nome]  
**Curso:** [Nome do curso]  
**Plataforma:** DIO  
**Data:** [Mês/ano]
