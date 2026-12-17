# LAB-NOC — Laboratório Prático de Suporte, Infraestrutura e NOC

Projeto prático desenvolvido para aplicar conhecimentos de **Linux, Redes de Computadores, serviços de infraestrutura e troubleshooting**, com foco em competências utilizadas em posições iniciais de **Suporte Técnico, Infraestrutura e NOC N1**.

> Este projeto representa experiência prática de laboratório e não experiência profissional em ambiente de produção.

---

## Destaques

- **4 runbooks operacionais N1** em Markdown, baseados em incidentes reproduzidos ou ocorridos no laboratório. Cada runbook registra o que foi validado e indica o que não foi;
- **8 incidentes de rede reproduzidos e resolvidos** em um cenário de provedor com PPPoE;
- **2 problemas reais do ambiente** diagnosticados com evidências e documentados com causa raiz: perda de acesso de gerência e degradação de rede causada pela CPU do hospedeiro;
- **script de monitoramento em Bash** com código de saída operacional ([LAB-NOC Health Check](https://github.com/Helderg3/lab-noc-health-check)).

| Runbook | Cenário | Base |
|---|---|---|
| [RB-01](docs/runbooks/RB-01-cliente-sem-internet-pppoe.md) | Cliente sem Internet (PPPoE) | Incidentes #01 a #06 e incidente final às cegas + comandos revalidados em 17/12/2026 |
| [RB-02](docs/runbooks/RB-02-latencia-perda-de-pacotes.md) | Latência alta e perda de pacotes | Incidente #07 reproduzido com `netem` + incidente real de CPU no hospedeiro |
| [RB-03](docs/runbooks/RB-03-sem-acesso-de-gerencia.md) | Sem acesso de gerência ao equipamento | Incidente real (gerência dependente de DHCP) + teste do SSH com ativação por socket |
| [RB-04](docs/runbooks/RB-04-servico-indisponivel-servidor-linux.md) | Serviço indisponível no servidor Linux | Duas falhas simuladas no Nginx (serviço parado e erro de configuração) |

---

## Objetivo

Construir e operar um ambiente virtual que permita:

- administrar servidores Linux;
- configurar serviços básicos de infraestrutura;
- trabalhar com TCP/IP, DHCP, DNS, NAT e firewall;
- simular conectividade de um provedor de Internet;
- implementar e diagnosticar sessões PPPoE;
- monitorar serviços e recursos;
- automatizar verificações básicas;
- reproduzir e solucionar incidentes de rede;
- documentar procedimentos e evidências técnicas.

A metodologia utilizada durante os incidentes foi:

**Observar → coletar evidências → formular hipótese → testar → identificar causa raiz → corrigir → validar → documentar.**

---

## Arquitetura do laboratório

O ambiente foi construído no **Oracle VirtualBox** utilizando quatro máquinas virtuais principais:

| Equipamento | Sistema | Função |
|---|---|---|
| `LAB-UBU-SRV01` | Ubuntu Server 26.04 LTS | Servidor de infraestrutura |
| `lab-rtr01` | MikroTik RouterOS | Roteador do provedor / PPPoE Server |
| `lab-cpe01` | OpenWRT | CPE / roteador do assinante |
| `lab-cli01` | Ubuntu Server 26.04 LTS | Cliente utilizado nos testes |

### Topologia principal

#### Topologia lógica

![Topologia lógica do LAB-NOC](diagrams/topologia-logica.png)

#### Topologia física

![Topologia física do LAB-NOC](diagrams/topologia-fisica.png)

Existe também uma rede de gerenciamento separada, permitindo administrar os equipamentos mesmo quando o caminho normal do assinante está indisponível.

---

## Cenário ISP / PPPoE

Na etapa final do projeto foi implementado um cenário simplificado de provedor:

```text
Cliente
192.168.1.x
     |
     | DHCP
     v
OpenWRT / CPE
LAN: 192.168.1.1
     |
     | PPPoE
     v
RouterOS / ISP
Peer: 172.16.200.1
     |
     | NAT
     v
Internet
```

A baseline final utiliza:

- PPPoE Server no RouterOS;
- autenticação de assinante;
- pool IPv4 para as sessões PPPoE;
- MTU PPPoE de 1492 bytes;
- NAT para saída à Internet;
- DHCP na LAN do CPE;
- DNS para os clientes;
- rede de gerenciamento independente.

Credenciais utilizadas no laboratório não são publicadas neste repositório.

---

## Serviços de infraestrutura

No servidor Linux foram implementados e validados:

- SSH;
- BIND9 / DNS;
- Kea DHCP;
- Apache;
- Nginx;
- Samba;
- NFS;
- rsyslog;
- Fail2Ban.

Também foram praticados:

- systemd;
- análise de logs;
- sockets e portas;
- permissões;
- firewall;
- hardening básico;
- scripts Bash;
- Git;
- monitoramento de recursos e serviços.

---

## Troubleshooting e incidentes

Durante o projeto foram reproduzidos incidentes controlados semelhantes aos encontrados em operações de Suporte e NOC.

| Incidente | Causa identificada |
|---|---|
| #01 | Credencial PPPoE incorreta |
| #02 | Serviço PPPoE indisponível |
| #03 | PPPoE ativo com tráfego bloqueado |
| #04 | Interface de acesso do provedor desabilitada |
| #05 | DHCP da LAN desabilitado |
| #06 | DNS incorreto no CPE |
| #07 | Latência e perda de pacotes |
| Final | Regra de firewall bloqueando LAN → WAN |

---

## Exemplo de diagnóstico

No incidente final, o sintoma inicial era:

**Cliente sem Internet.**

A investigação mostrou:

```text
Cliente possui IPv4          OK
Gateway configurado          OK
Cliente alcança CPE          OK
Cliente alcança Internet     FALHA

PPPoE do CPE                 OK
Rota default do CPE          OK
CPE alcança Internet         OK
```

As evidências delimitaram o problema para o encaminhamento entre LAN e WAN.

A análise do firewall identificou uma regra `DROP` entre `br-lan` e `pppoe-wan`.

Os contadores da regra aumentavam durante os testes, confirmando que o tráfego do assinante estava sendo descartado.

Após remover somente a regra responsável, foram validados novamente:

- conectividade IP;
- DNS;
- HTTPS;
- acesso à Internet.

---

## Roteiro de diagnóstico N1

Para incidentes de cliente sem Internet, foi adotada a sequência:

```text
CLIENTE
   ↓
LAN
   ↓
CPE
   ↓
PPPoE
   ↓
PROVEDOR
   ↓
INTERNET
   ↓
DNS
```

A pergunta central durante o troubleshooting é:

> **Até onde a comunicação funciona e em qual ponto ela começa a falhar?**

Essa abordagem direciona a investigação com base em evidências e evita alterações aleatórias no ambiente.

---

## Tecnologias e ferramentas

- Linux / Ubuntu Server
- MikroTik RouterOS
- OpenWRT
- Oracle VirtualBox
- TCP/IP e IPv4
- DHCP / Kea
- DNS / BIND9
- PPPoE
- NAT
- nftables / iptables
- SSH
- Apache / Nginx
- Samba / NFS
- rsyslog
- Fail2Ban
- systemd
- Bash
- Git
- ping
- tracepath
- dig
- resolvectl
- ss
- curl
- tc / netem

---

## Competências demonstradas

O projeto permitiu praticar:

- administração básica de Linux;
- diagnóstico de conectividade TCP/IP;
- configuração e troubleshooting de DHCP e DNS;
- configuração de NAT e firewall;
- análise de rotas e gateways;
- configuração e diagnóstico de PPPoE;
- troubleshooting de perda e latência;
- interpretação de logs;
- validação de serviços e portas;
- documentação técnica e escrita de runbooks operacionais;
- análise de causa raiz baseada em evidências;
- diagnóstico de serviços Linux com `systemctl`, `journalctl` e testes de configuração;
- automação básica com Bash;
- controle de versão com Git.

---

## Documentação

A documentação selecionada para o portfólio está organizada em:

```text
docs/
├── arquitetura/
│   ├── baseline-fase9.pdf
│   └── topologias-fase9.pdf
│
├── incidentes/
│   └── roteiro-n1-cliente-sem-internet.pdf
│
├── runbooks/
│   ├── RB-01-cliente-sem-internet-pppoe.md
│   ├── RB-02-latencia-perda-de-pacotes.md
│   ├── RB-03-sem-acesso-de-gerencia.md
│   └── RB-04-servico-indisponivel-servidor-linux.md
│
└── guias/
    └── guia-consolidado-fase9.pdf
```

### Runbooks

- [RB-01 — Cliente sem Internet (acesso PPPoE)](docs/runbooks/RB-01-cliente-sem-internet-pppoe.md): procedimento N1 passo a passo, com fluxo de diagnóstico, causas conhecidas, correção, validação e critérios de escalonamento.
- [RB-02 — Latência alta e perda de pacotes](docs/runbooks/RB-02-latencia-perda-de-pacotes.md): medição por trecho, leitura de perda/latência/jitter, localização da degradação e correção do cenário simulado com `netem`.
- [RB-03 — Sem acesso de gerência ao equipamento](docs/runbooks/RB-03-sem-acesso-de-gerencia.md): diagnóstico por camada (erro, endereçamento, rota, camada 2, serviço), baseado em um incidente real do laboratório: interface de gerência dependente de DHCP.
- [RB-04 — Serviço indisponível no servidor Linux](docs/runbooks/RB-04-servico-indisponivel-servidor-linux.md): detecção pelo [LAB-NOC Health Check](https://github.com/Helderg3/lab-noc-health-check), diferença entre parada limpa e falha, erro de configuração e `reload` × `restart`, validado com duas falhas simuladas no Nginx.

### Documentos principais

- [Baseline da Fase 9](docs/arquitetura/baseline-fase9.pdf)
- [Topologias física e lógica](docs/arquitetura/topologias-fase9.pdf)
- [Roteiro N1 — Cliente sem Internet](docs/incidentes/roteiro-n1-cliente-sem-internet.pdf)
- [Guia Consolidado da Fase 9](docs/guias/guia-consolidado-fase9.pdf)

---

## Projeto relacionado

O script de monitoramento desenvolvido durante o LAB-NOC possui repositório próprio:

[LAB-NOC Health Check](https://github.com/Helderg3/lab-noc-health-check)

---

## Status do projeto

**Fase 9 concluída e auditada. Runbooks operacionais escritos e validados em dezembro de 2026.**

O estado final da Fase 9 foi validado com:

- PPPoE operacional;
- DHCP operacional;
- DNS operacional;
- acesso à Internet;
- serviços Linux ativos;
- firewall sem regras residuais dos incidentes;
- ausência de simulação residual de perda ou latência;
- snapshots finais das quatro máquinas virtuais.

Na etapa de runbooks (dezembro de 2026), os procedimentos do RB-02, do RB-03 e do RB-04 foram executados no laboratório, e os comandos de verificação do RB-01 foram revalidados com o ambiente saudável. Os resultados estão registrados em cada documento. Nessa etapa, dois problemas reais do ambiente foram diagnosticados e corrigidos:

| Problema real | Causa raiz | Correção | Documentado em |
|---|---|---|---|
| PuTTY sem acesso ao cliente (`Connection timed out`) | Interface de gerência dependente de DHCP, sem endereço | IP fixo no netplan, validado com reboot | [RB-03](docs/runbooks/RB-03-sem-acesso-de-gerencia.md) |
| Latência de ~90 ms e 10% de perda entre VMs | CPU do hospedeiro com frequência reduzida pelo gerenciamento de energia | Remoção da limitação de frequência, confirmada com as 4 VMs ligadas | [RB-02](docs/runbooks/RB-02-latencia-perda-de-pacotes.md) |

---

## Sobre o projeto

O LAB-NOC foi desenvolvido como parte da minha preparação prática para oportunidades de entrada em **Suporte Técnico, Infraestrutura de Redes e NOC**.

O objetivo não foi reproduzir toda a complexidade de uma rede corporativa ou de um provedor real, mas construir um ambiente controlado onde fosse possível **configurar serviços, provocar falhas, diagnosticar problemas e documentar as soluções**.


