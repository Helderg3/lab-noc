# RB-01 — Cliente sem Internet (acesso PPPoE)

| Campo | Valor |
|---|---|
| **ID** | RB-01 |
| **Ambiente** | LAB-NOC — Fase 9 (cenário ISP / PPPoE) |
| **Nível** | N1 — Suporte / NOC |
| **Sintoma de entrada** | Assinante relata "estou sem Internet" ou "a Internet não abre" |
| **Equipamentos envolvidos** | `lab-cli01` (assinante), `lab-cpe01` (CPE OpenWRT), `lab-rtr01` (concentrador PPPoE RouterOS) |
| **Versão** | 1.0 — dezembro/2026 |
| **Baseado em** | [Roteiro N1](../incidentes/roteiro-n1-cliente-sem-internet.pdf) e incidentes #01 a #07 + incidente final da Fase 9 |

> Este runbook foi escrito e testado em ambiente de laboratório. Os endereços e nomes são do LAB-NOC, não de uma rede de produção.

---

## 1. Objetivo

Localizar **em qual trecho da cadeia** a comunicação do assinante deixa de funcionar, comprovar a causa com evidência e restabelecer o serviço **alterando somente o que causou a falha**.

Pergunta que guia todo o atendimento:

> **Até onde a comunicação funciona e em qual ponto ela começa a falhar?**

O que este runbook **não** faz: reiniciar equipamentos "para ver se volta", trocar configurações sem evidência ou encerrar o atendimento no primeiro ping positivo.

---

## 2. Referência rápida do ambiente (baseline)

| Função | Equipamento | Interface | Endereço / estado esperado |
|---|---|---|---|
| Assinante | `lab-cli01` | `enp0s8` (SUBSCRIBER-LAN) | `192.168.1.x/24` via DHCP, default via `192.168.1.1` |
| CPE — LAN | `lab-cpe01` | `br-lan` | `192.168.1.1/24`, servidor DHCP da LAN |
| CPE — WAN | `lab-cpe01` | `eth0` → `pppoe-wan` | PPPoE up, `172.16.200.x/32`, peer `172.16.200.1` |
| Provedor | `lab-rtr01` | `ether3` (ISP-ACCESS) | PPPoE Server `LAB-ISP` ativo, interface RUNNING |
| Provedor — saída | `lab-rtr01` | `ether1` | NAT para a Internet |
| Gerência (OOB) | todos | Host-Only | `192.168.56.0/24` (CPE `.105`, RTR `.104`, CLI `.210`) |

**Indicadores saudáveis:**

| Trecho | Referência |
|---|---|
| Cliente → CPE | ~1–3 ms, 0% de perda |
| Cliente → Internet | ~17–22 ms, 0% de perda |
| MTU da sessão PPPoE | 1492 |
| DNS entregue ao CPE | `1.1.1.1` |

> **Atenção à rede de gerência:** no `lab-cli01`, a interface `enp0s3` (gerência) tem outro caminho e pode mascarar falhas de DNS. Sempre force os testes de DNS pela `enp0s8`. Para acessar CPE e roteador quando a LAN/WAN estiver quebrada, use a rede OOB.

---

## 3. Fluxo de diagnóstico

```mermaid
flowchart TD
    A([Cliente sem Internet]) --> B{Cliente tem IP 192.168.1.x<br/>e default via 192.168.1.1?}
    B -- Não --> R1[DHCP / LAN<br/>ver 5.1]
    B -- Sim --> C{ping 192.168.1.1 OK?}
    C -- Não --> R2[LAN / CPE<br/>ver 5.1]
    C -- Sim --> D{ping 1.1.1.1 OK?}
    D -- Sim --> E{Nomes resolvem<br/>pela enp0s8?}
    E -- Não --> R3[DNS<br/>ver 5.5]
    E -- Sim --> F{Lento ou instável?}
    F -- Sim --> R4[Qualidade do enlace<br/>ver 5.6]
    F -- Não --> OK([Serviço normal:<br/>validar e encerrar])
    D -- Não --> G{WAN PPPoE do CPE up<br/>com 172.16.200.x?}
    G -- Não --> H{Erro no log do CPE}
    H -- AUTH_TOPEER_FAILED --> R5[Credencial PPPoE<br/>ver 5.2]
    H -- Timeout PADO --> R6[PPPoE Server ou<br/>acesso ISP — ver 5.3]
    G -- Sim --> I{CPE alcança 1.1.1.1?}
    I -- Não --> R7[Provedor: roteamento /<br/>NAT / firewall — ver 5.4]
    I -- Sim --> R8[Encaminhamento LAN → WAN<br/>no CPE — ver 5.4]
```

---

## 4. Procedimento passo a passo

Execute na ordem. Em cada passo, **registre a saída** antes de avançar: ela é a evidência do chamado.

### Passo 1 — Verificar o equipamento do assinante

No `lab-cli01`:

```bash
ip -4 addr show enp0s8
ip route
```

| Resultado | Leitura | Próximo passo |
|---|---|---|
| IPv4 `192.168.1.x/24` e `default via 192.168.1.1 dev enp0s8` | Cliente configurado | Passo 2 |
| Sem IPv4 na `enp0s8` | Cliente não recebeu DHCP | [5.1](#51-dhcp--lan-incidente-05) |
| Tem IP, mas sem rota default | Configuração DHCP incompleta | [5.1](#51-dhcp--lan-incidente-05) |
| `Network is unreachable` em qualquer teste | Sem rota/IP | [5.1](#51-dhcp--lan-incidente-05) |

### Passo 2 — Testar cliente → CPE

```bash
ping -c 4 192.168.1.1
```

| Resultado | Leitura | Próximo passo |
|---|---|---|
| 0% de perda | LAN cliente ↔ CPE validada | Passo 3 |
| Falha | Problema na interface do cliente, LAN do CPE ou SUBSCRIBER-LAN | [5.1](#51-dhcp--lan-incidente-05) |

### Passo 3 — Testar Internet por IP (sem depender de DNS)

```bash
ping -c 4 1.1.1.1
```

| Resultado | Leitura | Próximo passo |
|---|---|---|
| Responde | Conectividade IP externa OK | Passo 6 (DNS) |
| 100% de perda | Falha depois do CPE | Passo 4 |

### Passo 4 — Verificar a WAN / sessão PPPoE do CPE

No `lab-cpe01` (pela rede OOB, se necessário):

```sh
ubus call network.interface.wan status
ip route
logread | grep -i ppp | tail -n 20
```

**Estado normal:** `"up": true`, `"proto": "pppoe"`, IPv4 `172.16.200.x`, peer `172.16.200.1` e rota default presente.

| Evidência | Suspeita principal | Ação |
|---|---|---|
| `AUTH_TOPEER_FAILED` / `CHAP bad username or password` | Credencial PPPoE | [5.2](#52-credencial-pppoe-incorreta-incidente-01) |
| `CONNECT_FAILED` / `Timeout waiting for PADO` | PPPoE Server ou interface de acesso do provedor | [5.3](#53-pppoe-não-conecta-incidentes-02-e-04) |
| WAN up com `172.16.200.x` e rota default | PPPoE OK; problema está depois da sessão ou no encaminhamento | Passo 5 e teste abaixo |

Com a WAN up, teste a saída **a partir do próprio CPE**:

```sh
ping -c 4 1.1.1.1
```

- **CPE alcança a Internet, cliente não** → o problema está no encaminhamento LAN → WAN do CPE: [5.4](#54-pppoe-ativo-mas-tráfego-bloqueado-incidente-03-e-incidente-final).
- **CPE também não alcança** → seguir para o lado do provedor (Passo 5).

### Passo 5 — Verificar o lado do provedor

No `lab-rtr01`:

```routeros
/ppp active print
/interface ethernet print
/ping 1.1.1.1 count=4
```

| Evidência | Leitura | Ação |
|---|---|---|
| Nenhuma sessão do assinante em `/ppp active` | Sessão não estabelecida | [5.2](#52-credencial-pppoe-incorreta-incidente-01) / [5.3](#53-pppoe-não-conecta-incidentes-02-e-04) |
| `ether3` com flag `X` (disabled) | Interface de acesso desabilitada | [5.3](#53-pppoe-não-conecta-incidentes-02-e-04) |
| Sessão ativa + roteador com Internet + cliente sem Internet | Encaminhamento, firewall ou NAT | [5.4](#54-pppoe-ativo-mas-tráfego-bloqueado-incidente-03-e-incidente-final) |
| Roteador sem Internet | Falha na saída do provedor (upstream) | Escalar (seção 7) |

### Passo 6 — Testar DNS (somente se a Internet por IP funciona)

No `lab-cli01`, forçando a interface do assinante:

```bash
resolvectl query -i enp0s8 www.iana.org
dig @192.168.1.1 www.iana.org
```

| Resultado | Leitura | Ação |
|---|---|---|
| Resolve | DNS OK | Passo 7 (se houver queixa de lentidão) ou validação final |
| `ping 1.1.1.1` funciona, mas nomes não resolvem | Falha de DNS | [5.5](#55-dns-incorreto-no-cpe-incidente-06) |

### Passo 7 — Se funciona, mas está lento ou instável

Meça cada trecho antes de concluir:

```bash
ping -c 20 192.168.1.1      # cliente -> CPE
ping -c 20 172.16.200.1     # cliente -> concentrador PPPoE
ping -c 20 1.1.1.1          # cliente -> Internet
tracepath -4 1.1.1.1
```

Compare com a baseline (seção 2). O trecho onde a perda ou a latência **começa** indica onde investigar: [5.6](#56-latência-e-perda-no-pppoe-incidente-07).

---

## 5. Causas conhecidas e correção

Cada causa abaixo foi reproduzida e corrigida no laboratório. Corrija **somente** a causa comprovada e siga para a validação (seção 6).

### 5.1 DHCP / LAN (Incidente #05)

- **Evidência:** cliente sem IPv4 e sem rota na `enp0s8`; `Network is unreachable`.
- **Verificar no CPE:**
  ```sh
  uci show dhcp.lan
  ```
  `dhcp.lan.ignore='1'` indica DHCP desabilitado na LAN.
- **Correção:** restaurar o DHCP da LAN e, no cliente, renovar o lease (ou reiniciar a interface `enp0s8`).
- **Confirmação:** cliente volta a receber `192.168.1.x/24` e default via `192.168.1.1`.

### 5.2 Credencial PPPoE incorreta (Incidente #01)

- **Evidência:** `AUTH_TOPEER_FAILED` / `CHAP bad username or password` no log do CPE; nenhuma sessão em `/ppp active print`.
- **Verificar:** usuário configurado no CPE (`uci get network.wan.username`) e o secret correspondente no RouterOS (`/ppp secret print`).
- **Correção:** restaurar a credencial correta no CPE e renegociar a sessão.
- **Confirmação:** sessão do assinante aparece em `/ppp active print` com IP do pool `172.16.200.10–50`.

> Nunca registre a senha do assinante no chamado.

### 5.3 PPPoE não conecta (Incidentes #02 e #04)

- **Evidência:** `CONNECT_FAILED` / `Timeout waiting for PADO` no CPE (o CPE envia PADI e ninguém responde).
- **Verificar no RouterOS:**
  ```routeros
  /interface pppoe-server server print
  /interface ethernet print
  ```
- **Causas possíveis:**
  - **#02** — PPPoE Server `LAB-ISP` desabilitado → reativar o servidor PPPoE.
  - **#04** — `ether3` (ISP-ACCESS) desabilitada → reativar a interface.
- **Confirmação:** CPE recebe PADO, sessão sobe e aparece em `/ppp active print`.

> No VirtualBox, desabilitar a `ether3` não derruba o link percebido pelo OpenWRT. Por isso o #04 foi tratado como interface **administrativamente desabilitada**, não como rompimento físico.

### 5.4 PPPoE ativo, mas tráfego bloqueado (Incidente #03 e incidente final)

- **Evidência:** sessão PPPoE ativa, roteador com Internet, cliente sem Internet.
- **Isolar onde o tráfego é descartado:**
  - CPE alcança `1.1.1.1` e o cliente não → bloqueio no **encaminhamento LAN → WAN do CPE**.
  - CPE também não alcança → verificar **firewall / NAT do RouterOS**.
- **Verificar no CPE (nftables):**
  ```sh
  nft -a list ruleset | grep -i -E 'drop|reject'
  ```
  Procure uma regra entre `br-lan` e `pppoe-wan` com ação `drop`. Rode o ping do cliente de novo e confira se **o contador da regra aumenta** — é isso que comprova a causa.
- **Verificar no RouterOS:**
  ```routeros
  /ip firewall filter print stats
  /ip firewall nat print
  ```
- **Correção:** remover **somente** a regra responsável, identificada pelo handle/número. Não limpar o firewall inteiro.
- **Confirmação:** contador para de crescer e o cliente alcança a Internet.

### 5.5 DNS incorreto no CPE (Incidente #06)

- **Evidência:** `ping 1.1.1.1` funciona, mas nomes não resolvem pela `enp0s8`.
- **Verificar no CPE:** DNS em uso pela WAN:
  ```sh
  ubus call network.interface.wan status | grep -A3 dns-server
  ```
  O esperado é `1.1.1.1`, recebido pelo PPPoE.
- **Correção:** restaurar o DNS recebido pelo PPPoE (remover o DNS manual incorreto).
- **Confirmação:** `resolvectl query -i enp0s8 www.iana.org` e `dig @192.168.1.1 www.iana.org` resolvem.

### 5.6 Latência e perda no PPPoE (Incidente #07)

- **Evidência:** LAN normal (cliente → CPE sem perda), mas perda/atraso a partir do PPPoE.
- **Verificar no CPE:**
  ```sh
  tc -s qdisc show dev pppoe-wan
  ```
  Uma `qdisc netem` com contadores de `dropped` comprova a degradação no laboratório. O estado normal é `noqueue`.
- **Correção:** remover a qdisc `netem` da `pppoe-wan`.
- **Confirmação:** medições do Passo 7 voltam à baseline (0% de perda, ~17–22 ms até a Internet).
- **Procedimento completo:** [RB-02 — Latência alta e perda de pacotes](RB-02-latencia-perda-de-pacotes.md).

---

## 6. Validação antes de encerrar

Não encerre o atendimento no primeiro ping positivo. No `lab-cli01`, valide a cadeia completa:

```bash
ip route
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
getent ahostsv4 ubuntu.com
curl -4 -I https://ubuntu.com
```

**Critério de encerramento:** rota default presente, CPE e Internet sem perda, resolução de nomes OK e `HTTP/2 200` no teste HTTPS.

Depois de qualquer correção, confirme também que **não ficou nada residual** de testes ou incidentes: regras de firewall temporárias, `netem` na `pppoe-wan`, interfaces desabilitadas.

---

## 7. Quando escalar para o N2

Escale, com as evidências já coletadas, quando:

- o roteador do provedor está **sem saída para a Internet** (falha de upstream);
- a falha atinge **vários assinantes** ao mesmo tempo (indício de incidente massivo, não de cliente isolado);
- a correção exige alterar configuração **global** do concentrador (pool, profile, NAT) e não só a do assinante;
- a causa não foi identificada após percorrer todos os passos deste runbook.

---

## 8. Registro do chamado (modelo)

```text
Sintoma relatado:
Assinante / CPE:
Até onde funciona:
Onde começa a falhar:
Evidência principal (comando + saída):
Causa raiz:
Ação executada:
Validação (IP, DNS, HTTPS):
Status: Resolvido / Escalado para N2
```

---

## 9. Mapa rápido de decisão

| Evidência | Suspeita principal | Seção |
|---|---|---|
| Cliente sem `192.168.1.x` | DHCP / LAN | 5.1 |
| Tem IP, mas não alcança `192.168.1.1` | LAN / CPE | 5.1 |
| `AUTH_TOPEER_FAILED` | Credencial PPPoE | 5.2 |
| `Timeout waiting for PADO` | PPPoE Server / acesso ISP | 5.3 |
| PPPoE ativo, mas Internet falha | Roteamento / firewall / NAT | 5.4 |
| `1.1.1.1` funciona, nomes não | DNS | 5.5 |
| Internet funciona com perda/latência | Qualidade do enlace | 5.6 |
