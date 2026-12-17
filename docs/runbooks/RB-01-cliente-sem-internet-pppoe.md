# RB-01 — Cliente sem Internet (acesso PPPoE)

| Campo | Valor |
|---|---|
| **ID** | RB-01 |
| **Ambiente** | LAB-NOC — Fase 9 (cenário ISP / PPPoE) |
| **Nível** | N1 — Suporte / NOC |
| **Sintoma de entrada** | Assinante relata "estou sem Internet" ou "a Internet não abre" |
| **Equipamentos envolvidos** | `lab-cli01` (assinante), `lab-cpe01` (CPE OpenWRT), `lab-rtr01` (concentrador PPPoE RouterOS) |
| **Versão** | 1.1 — comandos revalidados no laboratório em 17/12/2026 |
| **Baseado em** | [Roteiro N1](../incidentes/roteiro-n1-cliente-sem-internet.pdf) e incidentes #01 a #07 + incidente final da Fase 9 |

> Escrito a partir do roteiro N1 e dos incidentes da Fase 9. Em 17/12/2026, os comandos de verificação e as correções que podem ser executadas sem quebrar o ambiente foram rodados no laboratório saudável ([seção 10](#10-registro-de-validação)). As mensagens de falha vêm dos registros da Fase 9: os incidentes não foram reproduzidos de novo. Os endereços e nomes são do LAB-NOC, não de uma rede de produção.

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
| Cliente → Internet | ~12–22 ms, 0% de perda (varia com a conexão do computador hospedeiro) |
| MTU da sessão PPPoE | 1492 |
| DNS entregue ao CPE | `1.1.1.1` |

**Baseline de configuração** (validada em 17/12/2026, com o ambiente saudável):

| Equipamento | Comando | Estado normal |
|---|---|---|
| `lab-cpe01` | `uci show dhcp.lan` | `dhcpv4='server'` e **sem** a opção `ignore` |
| `lab-cpe01` | `/etc/init.d/dnsmasq status` | `running` |
| `lab-cpe01` | `uci get network.wan.username` | `cliente01` |
| `lab-cpe01` | `uci show network.wan \| grep -E 'dns\|peerdns'` | Vazio (nenhum DNS manual) |
| `lab-cpe01` | `uci show firewall \| grep '\.name='` | Zonas `lan`, `wan` e `mgmt`, e as 9 regras padrão do OpenWrt (`Allow-DHCP-Renew`, `Allow-Ping`, `Allow-IGMP`, `Allow-DHCPv6`, `Allow-MLD`, `Allow-ICMPv6-Input`, `Allow-ICMPv6-Forward`, `Allow-IPSec-ESP`, `Allow-ISAKMP`) |
| `lab-cpe01` | Filtro de contadores ([5.4](#54-pppoe-ativo-mas-tráfego-bloqueado-incidente-03-e-incidente-final)) | Vazio |
| `lab-cpe01` | `tc -s qdisc show dev pppoe-wan` | `qdisc noqueue` |
| `lab-rtr01` | `/ppp active print` | `cliente01`, `172.16.200.50`, com `CALLER-ID` = MAC da WAN do CPE (`08:00:27:3D:9A:F0`) |
| `lab-rtr01` | `/interface pppoe-server server print` | `LAB-ISP` na `ether3`, sem a flag `X` |
| `lab-rtr01` | `/interface ethernet print` | `ether1`, `ether2` e `ether3` com a flag `R` |
| `lab-rtr01` | `/ip firewall filter print stats` | **Vazio** (nenhuma regra de filtro) |
| `lab-rtr01` | `/ip firewall nat print` | Só a `PPPOE-NAT` (masquerade de `172.16.200.0/24` pela `ether1`) |

> **Compare sempre com esta baseline.** Na maioria dos incidentes, o N1 não sabe o que foi alterado: o que aparece **diferente** da baseline é o suspeito.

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
    G -- Não --> H{Erro no ubus ou<br/>no logread do CPE}
    H -- AUTH_TOPEER_FAILED --> R5[Credencial PPPoE<br/>ver 5.2]
    H -- Timeout PADO --> R6[PPPoE Server ou<br/>acesso ISP — ver 5.3]
    G -- Sim --> I{CPE alcança 1.1.1.1?}
    I -- Não --> R7[Provedor: roteamento /<br/>NAT / firewall — ver 5.4]
    I -- Sim --> R8[Encaminhamento LAN → WAN<br/>no CPE — ver 5.4]
```

---

## 4. Procedimento passo a passo

Execute na ordem. Em cada passo, **registre a saída** antes de avançar: ela é a evidência do chamado. **Antes de cada comando, confira no prompt em qual equipamento você está.**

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

**Sequência normal no `logread`** (sessão estabelecida com sucesso):

```text
pppd[...]: Connected to 08:00:27:78:8E:22 via interface eth0    ← MAC da ether3 do concentrador
pppd[...]: CHAP authentication succeeded
pppd[...]: local  IP address 172.16.200.50
pppd[...]: remote IP address 172.16.200.1
pppd[...]: primary   DNS address 1.1.1.1
```

O `logread` é um registro circular: depois de muito tempo ligado, as linhas mais antigas podem ter sido descartadas.

| Evidência | Suspeita principal | Ação |
|---|---|---|
| `AUTH_TOPEER_FAILED` / `CHAP bad username or password` | Credencial PPPoE | [5.2](#52-credencial-pppoe-incorreta-incidente-01) |
| `CONNECT_FAILED` / `Timeout waiting for PADO` | PPPoE Server ou interface de acesso do provedor | [5.3](#53-pppoe-não-conecta-incidentes-02-e-04) |
| WAN up com `172.16.200.x` e rota default | PPPoE OK; problema está depois da sessão ou no encaminhamento | Passo 5 e teste abaixo |

Os códigos de erro (`AUTH_TOPEER_FAILED`, `CONNECT_FAILED`) aparecem na saída do `ubus call network.interface.wan status`; as mensagens do `pppd` (como `Timeout waiting for PADO`) aparecem no `logread`.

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

O `CALLER-ID` da sessão em `/ppp active print` é o **MAC da WAN do CPE**. Num provedor, é assim que o N1 confirma **qual equipamento** está autenticando com o login do cliente.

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

Cada causa abaixo foi reproduzida e corrigida no laboratório na Fase 9. Corrija **somente** a causa comprovada e siga para a validação (seção 6).

> **Duas camadas de configuração no CPE.** No OpenWrt, a configuração **persistente** fica no `uci` (`/etc/config/`) e sobrevive ao reboot; o estado **em execução** aparece no `ubus` e no `nft`. Corrija na camada persistente (`uci` + `commit`); uma correção feita só no estado em execução se perde no próximo reboot ou recarga do serviço. É a mesma lógica do IP temporário × netplan do [RB-03](RB-03-sem-acesso-de-gerencia.md).

### 5.1 DHCP / LAN (Incidente #05)

- **Evidência:** cliente sem IPv4 e sem rota na `enp0s8`; `Network is unreachable`.
- **Verificar no CPE** e comparar com a baseline:
  ```sh
  uci show dhcp.lan
  /etc/init.d/dnsmasq status
  ```
  Normal: `dhcpv4='server'`, sem a opção `ignore`, e `running`. Sinais de falha: `dhcp.lan.ignore='1'` (DHCP desativado na LAN), qualquer outra diferença em relação à baseline, ou o `dnsmasq` fora de `running`.
- **Correção no CPE** (comandos padrão do OpenWrt, não reproduzidos no LAB):
  ```sh
  uci delete dhcp.lan.ignore      # se a opção ignore existir
  uci commit dhcp
  /etc/init.d/dnsmasq restart     # ou "start", se estiver parado
  ```
- **Renovar o lease no cliente** (no `lab-cli01`):
  ```bash
  sudo networkctl renew enp0s8
  ```
- **Confirmação:** cliente volta a receber `192.168.1.x/24` e default via `192.168.1.1`.

### 5.2 Credencial PPPoE incorreta (Incidente #01)

- **Evidência:** `AUTH_TOPEER_FAILED` / `CHAP bad username or password` no CPE; nenhuma sessão em `/ppp active print`.
- **Verificar o usuário dos dois lados:**
  - no `lab-cpe01`: `uci get network.wan.username`;
  - no `lab-rtr01`: `/ppp secret print proplist=name,service,profile,disabled` (o `proplist` **não exibe a senha** na tela). Confira também se o secret não está `disabled`.
- **Correção:** restaurar a credencial correta no CPE e renegociar a sessão (no `lab-cpe01`):
  ```sh
  uci set network.wan.password='SENHA-CORRETA'   # não reproduzido no LAB
  uci commit network
  ifup wan                                       # renegocia a sessão
  ```
- **Confirmação:** a sessão aparece em `/ppp active print` com IP do pool `172.16.200.10–50` e **uptime de poucos segundos**.

> Nunca registre a senha do assinante no chamado. Evite `uci show network.wan` sem filtro: ele exibe a senha.

### 5.3 PPPoE não conecta (Incidentes #02 e #04)

- **Evidência:** `CONNECT_FAILED` / `Timeout waiting for PADO` no CPE (o CPE envia PADI e ninguém responde).
- **Verificar no RouterOS:**
  ```routeros
  /interface pppoe-server server print
  /interface ethernet print
  ```
- **Causas possíveis e correção** (no `lab-rtr01`):
  - **#02** — PPPoE Server `LAB-ISP` desabilitado (flag `X`):
    ```routeros
    /interface pppoe-server server enable [find service-name=LAB-ISP]
    ```
  - **#04** — `ether3` (ISP-ACCESS) desabilitada (flag `X`):
    ```routeros
    /interface ethernet enable ether3
    ```
- **Confirmação:** CPE recebe PADO, sessão sobe e aparece em `/ppp active print`.

> No VirtualBox, desabilitar a `ether3` não derruba o link percebido pelo OpenWRT. Por isso o #04 foi tratado como interface **administrativamente desabilitada**, não como rompimento físico.

### 5.4 PPPoE ativo, mas tráfego bloqueado (Incidente #03 e incidente final)

- **Evidência:** sessão PPPoE ativa, roteador com Internet, cliente sem Internet.
- **Isolar onde o tráfego é descartado:**
  - CPE alcança `1.1.1.1` e o cliente não → bloqueio no **encaminhamento LAN → WAN do CPE**.
  - CPE também não alcança → verificar **firewall / NAT do RouterOS**.
- **Verificar no RouterOS** e comparar com a baseline:
  ```routeros
  /ip firewall filter print stats
  /ip firewall nat print
  ```
  Normal: **nenhuma** regra de filtro, e só a `PPPOE-NAT`. Qualquer regra de filtro é suspeita; a falta da `PPPOE-NAT` impede a saída do assinante para a Internet.
- **Verificar no CPE.** O firewall padrão do OpenWrt já tem **várias regras de `drop` e `reject`**: procurar só por essas palavras não ajuda. Use duas verificações:
  1. **Regras persistentes:** compare com a baseline (3 zonas e 9 regras padrão). Um nome a mais é suspeito:
     ```sh
     uci show firewall | grep '\.name='
     ```
  2. **Regras que estão bloqueando agora:** mostre só as regras de bloqueio que já pegaram pacotes. Rode antes e depois de um teste do cliente (ex.: `ping -c 4 1.1.1.1` no `lab-cli01`):
     ```sh
     nft -a list ruleset | grep -E 'counter packets [1-9]' | grep -E 'drop|reject'
     ```
     Normal: vazio. A regra culpada aparece com o **contador subindo** a cada teste: é isso que **comprova** a causa.

  > **Limite da técnica (validado):** ela só encontra regras que têm `counter`. O bloqueio padrão no fim da chain `forward` (`jump handle_reject`) **não tem contador**: tráfego que o CPE não deve encaminhar, como da LAN do assinante para a rede de gerência, é recusado com `Destination Port Unreachable` **sem aparecer no filtro**. Isso é o comportamento normal, não um incidente.

- **Correção:** remover **somente** a regra responsável, na camada em que ela está (comandos padrão, não reproduzidos no LAB):
  - **regra no `uci`** (aparece em `uci show firewall`), correção permanente:
    ```sh
    uci delete firewall.@rule[N]     # N = índice mostrado no uci show
    uci commit firewall
    /etc/init.d/firewall reload
    ```
  - **regra só no `nft`** (não aparece no `uci`):
    ```sh
    nft delete rule inet fw4 NOME-DA-CHAIN handle N   # handle = número no fim da linha da regra
    ```
  O firewall do OpenWrt recria suas regras a partir do `uci` no boot e quando é recarregado. Por isso, uma regra que está no `uci` e foi apagada só pelo `nft` **volta** depois do próximo reboot ou recarga.
- **Confirmação:** o contador para de subir e o cliente alcança a Internet.

### 5.5 DNS incorreto no CPE (Incidente #06)

- **Evidência:** `ping 1.1.1.1` funciona, mas nomes não resolvem pela `enp0s8`.
- **Verificar no CPE** e comparar com a baseline:
  ```sh
  ubus call network.interface.wan status | grep -A3 dns-server
  uci show network.wan | grep -E 'dns|peerdns'
  ```
  Normal: `"dns-server": [ "1.1.1.1" ]`, recebido pelo PPPoE (um segundo bloco `dns-server` vazio pertence à seção `inactive` e também é normal), e o `uci` sem nenhuma linha. Qualquer linha `network.wan.dns` ou `network.wan.peerdns='0'` indica DNS manual no lugar do DNS do provedor.
- **Correção:** voltar a usar o DNS recebido pelo PPPoE (no `lab-cpe01`; comandos padrão, não reproduzidos no LAB):
  ```sh
  uci delete network.wan.dns
  uci delete network.wan.peerdns
  uci commit network
  ifup wan
  ```
- **Confirmação:** `resolvectl query -i enp0s8 www.iana.org` e `dig @192.168.1.1 www.iana.org` resolvem.

### 5.6 Latência e perda no PPPoE (Incidente #07)

- **Evidência:** LAN normal (cliente → CPE sem perda), mas perda/atraso a partir do PPPoE.
- **Verificar no CPE:**
  ```sh
  tc -s qdisc show dev pppoe-wan
  ```
  Uma `qdisc netem` com contadores de `dropped` comprova a degradação no laboratório. O estado normal é `noqueue`.
- **Correção:** remover a qdisc `netem` da `pppoe-wan`.
- **Confirmação:** medições do Passo 7 voltam à baseline (0% de perda, ~12–22 ms até a Internet).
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

Depois de qualquer correção, confirme também que **não ficou nada residual** de testes ou incidentes, comparando com a baseline (seção 2): filtro de contadores vazio no CPE, `uci show firewall` com os nomes padrão, `tc qdisc` em `noqueue`, `/ip firewall filter` vazio no RouterOS e nenhuma interface com a flag `X`.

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
| Ping da LAN do assinante para a gerência recebe `Destination Port Unreachable` | **Comportamento normal**: o CPE não encaminha a LAN para a gerência | — |

---

## 10. Registro de validação

Validação de Nível 1 realizada em 17/12/2026: comandos executados com o **ambiente saudável**, para confirmar que existem, funcionam e mostram o que este runbook descreve.

### Verificações

| Equipamento | Comando | Resultado |
|---|---|---|
| `lab-cpe01` | `logread \| grep -i ppp \| tail -n 20` | Sequência completa da sessão: `Connected to 08:00:27:78:8E:22` → `CHAP authentication succeeded` → `local IP address 172.16.200.50` → `primary DNS address 1.1.1.1` |
| `lab-cpe01` | `uci show dhcp.lan` | `dhcpv4='server'`, sem `ignore` |
| `lab-cpe01` | `/etc/init.d/dnsmasq status` | `running` |
| `lab-cpe01` | `uci get network.wan.username` | `cliente01` |
| `lab-cpe01` | `ubus ... \| grep -A3 dns-server` | `1.1.1.1` (e um bloco vazio da seção `inactive`) |
| `lab-cpe01` | `uci show network.wan \| grep -E 'dns\|peerdns'` | Vazio |
| `lab-cpe01` | `uci show firewall \| grep '\.name='` | 3 zonas e 9 regras padrão |
| `lab-cpe01` | `tc -s qdisc show dev pppoe-wan` | `noqueue` |
| `lab-rtr01` | `/ppp secret print proplist=name,service,profile,disabled` | `cliente01 pppoe profile-pppoe no`, sem exibir a senha |
| `lab-rtr01` | `/interface pppoe-server server print` | `LAB-ISP`, `ether3`, sem `X` |
| `lab-rtr01` | `/ip firewall filter print stats` | Vazio |
| `lab-rtr01` | `/ip firewall nat print` | Só a `PPPOE-NAT` |

**Prova cruzada da sessão PPPoE:** o CPE registrou a conexão com `08:00:27:78:8E:22` (MAC da `ether3` do `lab-rtr01`), e o RouterOS mostrou como `CALLER-ID` o MAC `08:00:27:3D:9A:F0` (WAN do `lab-cpe01`).

### Correções executadas sem quebrar o ambiente

| Equipamento | Comando | Resultado |
|---|---|---|
| `lab-cpe01` | `ifup wan` | Sessão renegociada: `"up": true`, `172.16.200.50`. No RouterOS, o uptime da sessão foi de **4h11m59s** para **2m27s** |
| `lab-cli01` | `sudo networkctl renew enp0s8` | Lease renovado: `valid_lft` voltou para **43200 s** (12 h) |
| `lab-rtr01` | `/interface ethernet enable ether3` | Sem erro e sem alteração (a interface já estava ativa) |
| `lab-rtr01` | `/interface pppoe-server server enable [find service-name=LAB-ISP]` | Sem erro e sem alteração (o servidor já estava ativo) |

### Técnica do contador (5.4)

| Teste | Resultado | Conclusão |
|---|---|---|
| Filtro com o ambiente saudável | Vazio | Baseline |
| `lab-cli01`: `ping -c 4 -I enp0s8 192.168.56.1` (LAN → gerência) | `Destination Port Unreachable` de `192.168.1.1`; filtro continua vazio | O bloqueio padrão (`jump handle_reject` no fim da chain `forward`) não tem contador |
| `lab-rtr01`: `/tool fetch url="http://172.16.200.50"` (WAN → CPE) | `Connection refused`; filtro mostra `reject wan` com `counter packets 1 bytes 60` | Uma regra **com** contador que bloqueia tráfego aparece no filtro |

### Não validado

- As mensagens de falha (`AUTH_TOPEER_FAILED`, `Timeout waiting for PADO` etc.) vêm dos registros da Fase 9; os incidentes não foram reproduzidos de novo.
- As correções que alteram a configuração (`uci set`/`delete` + `commit`, `nft delete rule`, `/etc/init.d/firewall reload`, `/etc/init.d/dnsmasq restart`) são comandos padrão do OpenWrt e não foram executadas no LAB.
