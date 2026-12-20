# 01 — Configuração do laboratório

## Objetivo

Montar um ambiente isolado para estudar autenticação e segurança sem expor sistemas externos.

## Topologia prevista

- Kali Linux: estação de auditoria.
- Metasploitable 2: máquina vulnerável para serviços de laboratório.
- DVWA: aplicação web vulnerável, hospedada localmente em uma VM apropriada.
- VirtualBox: hipervisor e rede isolada.

## Configuração de rede

1. No VirtualBox, abra **Ferramentas > Rede** e crie uma rede Host-only, ou configure uma rede Interna dedicada.
2. Conecte as VMs do laboratório somente à rede escolhida.
3. Não utilize modo Bridge.
4. Para este exercício, não configure redirecionamento de portas para a internet.
5. Anote os endereços IPv4 privados atribuídos às VMs.

No Kali, consulte as interfaces e endereços:

```bash
ip -br address
ip route
```

Na máquina de laboratório, consulte o endereço IP com o comando apropriado ao sistema convidado.

## Verificação

Confirme que as máquinas conseguem comunicar-se dentro da rede isolada. Não faça varreduras em redes públicas ou corporativas.

## Evidências a adicionar

- Captura da configuração de rede Host-only/Interna no VirtualBox.
- Captura mostrando as VMs em execução.
- Captura do endereço IP da interface de laboratório no Kali.

Salve as imagens em `images/` e remova informações pessoais ou de redes não relacionadas ao exercício.

## Registro

- Versão do VirtualBox:
- Versão do Kali:
- Sistema vulnerável:
- Tipo de rede:
- IP do Kali na rede isolada:
- IP do alvo de laboratório:
- Observações:
