# RB-02 — Latência alta e perda de pacotes

| Campo | Valor |
|---|---|
| **ID** | RB-02 |
| **Ambiente** | LAB-NOC — Fase 9 (cenário ISP / PPPoE) |
| **Nível** | N1 — Suporte / NOC |
| **Sintoma de entrada** | Assinante relata "a Internet está lenta", "cai e volta", "trava em chamadas/jogos" |
| **Pré-condição** | O cliente **tem** Internet. Se não tem, use o [RB-01 — Cliente sem Internet](RB-01-cliente-sem-internet-pppoe.md) |
| **Equipamentos envolvidos** | `lab-cli01` (assinante), `lab-cpe01` (CPE OpenWRT), `lab-rtr01` (concentrador PPPoE RouterOS) |
| **Versão** | 1.1 — validado no laboratório em 14–16/12/2026 |
| **Baseado em** | Incidente #07 da Fase 9 (latência e perda no PPPoE) e [Roteiro N1](../incidentes/roteiro-n1-cliente-sem-internet.pdf), passo 7 |

> Este runbook foi escrito e testado em ambiente de laboratório. Os endereços e nomes são do LAB-NOC, não de uma rede de produção. Os resultados da validação estão na [seção 11](#11-registro-de-validação).

---

## 1. Objetivo

Transformar uma queixa subjetiva ("está lento") em **medição**, localizar **em qual trecho** a latência ou a perda começa e corrigir somente a causa comprovada.

Regra principal:

> **Não conclua nada sem medir. Compare cada trecho com a baseline e investigue o primeiro trecho que se degrada.**

---

## 2. Baseline de referência

| Trecho | Destino do teste | Referência saudável |
|---|---|---|
| Cliente → CPE | `192.168.1.1` | ~0,5–3 ms, 0% de perda |
| Cliente → concentrador PPPoE | `172.16.200.1` | ~1–5 ms, 0% de perda |
| Cliente → Internet | `1.1.1.1` | ~12–22 ms, 0% de perda |
| Fila da `pppoe-wan` no CPE | `tc qdisc` | `noqueue` (sem `netem`) |
| MTU do caminho (PMTU) | `tracepath` | 1492 |

> Os números valem para este laboratório. A latência até a Internet depende da conexão do computador que hospeda as VMs e variou entre ~13 e ~19 ms nas medições de validação. Em uma operação real, a baseline vem do histórico de monitoramento de cada cliente ou região.

---

## 3. Fluxo de diagnóstico

```mermaid
flowchart TD
    A([Cliente relata lentidão<br/>ou instabilidade]) --> B{Tem Internet?}
    B -- Não --> RB1[Usar o RB-01]
    B -- Sim --> C[Medir os 3 trechos<br/>com ping -c 20]
    C --> D{Cliente → CPE<br/>dentro da baseline?}
    D -- Não --> L[Problema na LAN do assinante<br/>ver 5.1]
    D -- Sim --> E{Cliente → 172.16.200.1<br/>dentro da baseline?}
    E -- Não --> P[Degradação no trecho PPPoE<br/>CPE ↔ concentrador — ver 5.2]
    E -- Sim --> F{Cliente → 1.1.1.1<br/>dentro da baseline?}
    F -- Não --> U[Degradação depois do provedor<br/>upstream — ver 5.3]
    F -- Sim --> G[Rede dentro da baseline:<br/>investigar aplicação/equipamento<br/>do cliente — ver 5.4]
```

---

## 4. Procedimento passo a passo

Registre a saída de cada medição: ela é a evidência do chamado. **Antes de cada comando, confira no prompt em qual equipamento você está.**

### Passo 1 — Confirmar que o cliente tem Internet

No `lab-cli01`:

```bash
ping -c 4 1.1.1.1
```

- **Sem resposta** → não é lentidão, é falta de serviço: usar o [RB-01](RB-01-cliente-sem-internet-pppoe.md).
- **Responde** → seguir para a medição.

### Passo 2 — Medir cada trecho a partir do cliente

No `lab-cli01`:

```bash
ping -c 20 192.168.1.1      # cliente -> CPE
ping -c 20 172.16.200.1     # cliente -> concentrador PPPoE
ping -c 20 1.1.1.1          # cliente -> Internet
```

Use **20 pacotes ou mais**. Com 4 pacotes, uma perda intermitente pode não aparecer.

> **Perda baixa é aleatória.** Na validação, com 10% de perda simulada, o ping de 20 pacotes até o concentrador terminou com **0% de perda**, e o ping seguinte, até a Internet, perdeu 3 de 20. Com uma perda de 10%, há cerca de 12% de chance de 20 pacotes passarem sem nenhuma perda. Quando houver suspeita de perda intermitente, aumente a amostra: `ping -c 100`.

**Como ler a saída do `ping`:**

```text
20 packets transmitted, 17 received, 15% packet loss
rtt min/avg/max/mdev = 97.487/114.040/137.338/11.317 ms
```

| Campo | O que indica |
|---|---|
| `packet loss` | Percentual de pacotes perdidos. Na baseline do LAB, o esperado é 0% |
| `avg` | Latência média do trecho |
| `max` | Picos. Um `max` muito acima do `avg` indica instabilidade |
| `mdev` | Variação entre as respostas (aproxima o **jitter**). Alto = conexão instável, ruim para voz, vídeo e jogos |

> **Não conclua pelo resumo sozinho.** Olhe também a sequência das respostas. Na validação, um ping até o concentrador teve `max` de 16,9 ms só no **primeiro pacote** (`icmp_seq=1`), com os 19 seguintes entre 2 e 9 ms. O primeiro pacote costuma demorar mais (resolução ARP, primeiro encaminhamento) e sozinho também infla o `mdev`. Degradação é um padrão que se repete ao longo das respostas, não um pico isolado.

### Passo 3 — Montar a comparação por trecho

Preencha com os valores medidos:

| Trecho | Perda | avg | max | mdev | Dentro da baseline? |
|---|---|---|---|---|---|
| Cliente → CPE | | | | | |
| Cliente → `172.16.200.1` | | | | | |
| Cliente → `1.1.1.1` | | | | | |

O **primeiro trecho fora da baseline** é onde a degradação começa. Os trechos seguintes herdam o problema e também aparecem degradados; isso não significa que tenham problema próprio.

### Passo 4 — Confirmar o caminho com `tracepath`

No `lab-cli01`:

```bash
tracepath -4 1.1.1.1
```

- Mostra os saltos até o destino e o tempo de cada um, além da PMTU do caminho (esperado: 1492 por causa do PPPoE).
- **Cuidado na leitura:** um salto intermediário com tempo alto ou sem resposta, **seguido de saltos normais**, geralmente é só um roteador que dá baixa prioridade a responder ICMP. Só considere problema quando a latência alta **se mantém do salto em diante até o destino**.
- **`no reply` até o fim não é, por si só, perda.** Se o `ping` ao destino responde normalmente, os saltos sem resposta são só equipamentos que não devolvem as mensagens usadas pelo `tracepath` (no LAB isso sempre acontece: ver [seção 10](#10-particularidades-do-laboratório)).

### Passo 5 — Repetir a medição a partir do CPE

No `lab-cpe01` (pela rede de gerência, se necessário):

```sh
ping -c 20 172.16.200.1
ping -c 20 1.1.1.1
```

O `ping` do OpenWrt (BusyBox) mostra só `min/avg/max`, **sem `mdev`**: avalie a variação olhando a sequência das respostas.

Essa medição tira a LAN do assinante da equação:

| Resultado | Leitura |
|---|---|
| CPE também mede degradação | O problema está do CPE para fora (WAN / PPPoE / provedor) |
| CPE mede normal, mas o cliente não | O problema está na LAN do assinante ou no próprio dispositivo |

Para separar o sentido do tráfego, meça também do concentrador para o CPE, no `lab-rtr01`:

```routeros
/ping 172.16.200.50 count=20
```

Faça as medições dos dois lados **em sequência, uma logo após a outra**. Medições feitas em horários diferentes não podem ser comparadas.

Com o trecho identificado, siga para a seção 5.

---

## 5. Investigação por trecho

### 5.1 LAN do assinante (cliente → CPE degradado)

- **Evidência:** perda ou latência já no `ping 192.168.1.1`.
- **Verificar erros e descartes nas interfaces:**
  - no `lab-cli01`: `ip -s link show enp0s8`;
  - no `lab-cpe01`: `cat /proc/net/dev` (colunas `errs` e `drop` da `br-lan`). O `ip` do OpenWrt (BusyBox) **não aceita** `ip -s link`.
- **Em uma rede real**, este trecho inclui Wi-Fi, cabos e o próprio dispositivo do cliente: interferência, sinal fraco, cabo ruim e excesso de dispositivos são causas comuns.
- **Ação:** orientar o cliente ou agendar visita técnica, conforme o processo da operação.

> No laboratório, este trecho é virtual (VirtualBox) e não apresentou degradação nos testes.

### 5.2 Trecho PPPoE (CPE ↔ concentrador degradado) — Incidente #07

- **Evidência do #07:** LAN normal (cliente → CPE sem perda), mas perda e atraso **a partir do PPPoE**.
- **Verificar as filas do CPE** (no `lab-cpe01`):
  ```sh
  tc -s qdisc show dev pppoe-wan
  tc -s qdisc show
  ```
  O segundo comando mostra as filas de **todas** as interfaces, para descartar uma `netem` em outro lugar.
  - **Normal:** `qdisc noqueue` na `pppoe-wan` (e `fq_codel` nas interfaces físicas).
  - **Incidente #07:** `qdisc netem` com atraso/perda configurados. Rode o comando **antes e depois** de uma medição: o contador `dropped` aumentando **comprova a causa**.
- **Verificar erros nas interfaces do enlace:**
  - no `lab-cpe01`: `cat /proc/net/dev` (linhas `eth0` e `pppoe-wan`);
  - no `lab-rtr01`: `/interface ethernet print stats`. No CHR rodando no VirtualBox, esse comando mostra só bytes e pacotes, **sem contadores de erro** (ver [seção 10](#10-particularidades-do-laboratório)).
- **Correção (causa do #07):** remover a `netem` da `pppoe-wan` (no `lab-cpe01`):
  ```sh
  tc qdisc del dev pppoe-wan root
  ```
- **Confirmação:** `tc qdisc show dev pppoe-wan` volta a mostrar `noqueue` e as medições do Passo 2 voltam à baseline.

> O `netem` é a forma de **simular** degradação no laboratório. Em uma rede real, a degradação neste trecho costuma vir de problema físico (fibra, conectores, potência óptica), saturação do enlace ou CPU alta no concentrador. O raciocínio de localização é o mesmo; a correção normalmente envolve N2 ou campo.

### 5.3 Depois do provedor (concentrador OK, Internet degradada)

- **Evidência:** `172.16.200.1` dentro da baseline, mas `1.1.1.1` com perda ou latência alta, medido do cliente **e** do CPE.
- **Verificar no `lab-rtr01`** se o próprio roteador do provedor mede a degradação:
  ```routeros
  /system resource print
  /ping 1.1.1.1 count=20
  /ping 8.8.8.8 count=20
  ```
- **Leitura:** veja primeiro o `cpu-load` do roteador. Se ele também mede degradação até a Internet, o problema está na saída (upstream) e **não é do assinante**. O segundo destino separa "um destino" de "toda a saída".
- **Ação:** escalar (seção 7).

### 5.4 Rede dentro da baseline

- **Evidência:** todos os trechos com 0% de perda e latência normal.
- **Leitura:** a rede entrega o esperado. A queixa pode ser de um site/serviço específico, do dispositivo do cliente ou do horário (reavaliar quando o sintoma voltar).
- **Ação:** registrar as medições no chamado. Elas provam o estado da rede no momento do atendimento.

---

## 6. Validação antes de encerrar

Repita as medições do Passo 2 e confira:

- [ ] todos os trechos com **0% de perda**;
- [ ] `avg` dentro da baseline e `mdev` baixo;
- [ ] `tc qdisc show dev pppoe-wan` mostrando `noqueue` (nenhuma `netem` residual);
- [ ] navegação normal: `curl -4 -I https://ubuntu.com` retornando `HTTP/2 200`.

---

## 7. Quando escalar para o N2

Escale, com a tabela de medições do Passo 3 anexada, quando:

- a degradação começa **depois do concentrador** (upstream / Internet);
- a degradação no trecho de acesso sugere **problema físico** ou saturação, que exige N2 ou equipe de campo;
- **vários assinantes** do mesmo concentrador ou região apresentam o mesmo sintoma (indício de incidente massivo);
- a causa não foi identificada após percorrer todos os passos.

---

## 8. Registro do chamado (modelo)

```text
Sintoma relatado:
Assinante / CPE:
Medições (perda / avg / max / mdev):
  Cliente -> CPE:
  Cliente -> concentrador:
  Cliente -> Internet:
Trecho onde a degradação começa:
Evidência principal (comando + saída):
Causa raiz:
Ação executada:
Validação (medições pós-correção):
Status: Resolvido / Escalado para N2
```

---

## 9. Mapa rápido de decisão

| Evidência | Trecho suspeito | Seção |
|---|---|---|
| Perda/latência já até `192.168.1.1` | LAN do assinante | 5.1 |
| CPE OK, perda/latência a partir de `172.16.200.1` | Acesso PPPoE | 5.2 |
| `qdisc netem` na `pppoe-wan` com `dropped` crescendo | Degradação simulada (#07) | 5.2 |
| Concentrador OK, Internet degradada | Upstream | 5.3 |
| Todos os trechos na baseline | Fora da rede (aplicação/dispositivo) | 5.4 |
| Latência oscilando em todos os trechos, inclusive entre VMs | Recurso do computador hospedeiro (só no LAB) | 10 |

---

## 10. Particularidades do laboratório

Comportamentos observados na validação que **não** indicam falha, mas podem confundir o diagnóstico:

| Observação | Explicação | Como lidar |
|---|---|---|
| `tracepath` chega a `10.0.2.2` e depois só mostra `no reply` até o salto 30, enquanto `ping 1.1.1.1` funciona | O NAT do VirtualBox não devolve as respostas de TTL expirado dos saltos externos | Use o `tracepath` para os 3 primeiros saltos e a PMTU; meça a Internet com `ping` |
| `ping` do `lab-rtr01` para `1.1.1.1` e `8.8.8.8` responde com **TTL 255** | Quem responde é o NAT do VirtualBox, não o destino real | A latência medida serve como referência, mas não é a do destino final |
| `/interface ethernet print stats` sem colunas de erro | O CHR no VirtualBox não expõe contadores físicos | Não use esse comando para procurar erro de interface no LAB |
| `ip -s link` falha no `lab-cpe01` | O `ip` do BusyBox não tem a opção `-s` | Use `cat /proc/net/dev` |
| `ping` do `lab-cpe01` sem `mdev` | O `ping` do BusyBox mostra só `min/avg/max` | Avalie a variação pela sequência das respostas |
| Latência e perda **oscilando** em todos os trechos, inclusive entre duas VMs ligadas diretamente | Falta de CPU no computador hospedeiro: as VMs esperam a vez de processar | Ver o caso abaixo |

**Caso registrado em 14–16/12/2026 — falta de CPU no hospedeiro.**

| Etapa | Evidência |
|---|---|
| Sintoma (14/12) | Com as 4 VMs ligadas, o `lab-cpe01` mediu até o concentrador avg de ~91–99 ms e 10% de perda |
| Descartado | Nenhuma `netem` em nenhuma interface; zero erros em `/proc/net/dev`; `lab-cpe01` ocioso (`top`: 90% idle); `lab-rtr01` normal (`cpu-load` 13%); memória e disco do hospedeiro sem gargalo |
| Achado no hospedeiro | CPU do computador com frequência reduzida pelo gerenciamento de energia (~0,8 GHz, metade da frequência base de 1,6 GHz), dividida entre 4 VMs |
| Contorno | Desligar a VM `LAB-UBU-SRV01`, que não participa do caminho do assinante: medições de volta à baseline (CPE → concentrador avg 2,3 ms, 0% de perda) |
| Correção (16/12) | Remover a limitação de frequência (CPU fixa em 1,6 GHz) |
| Confirmação (16/12) | Com as **4 VMs ligadas** e a CPU em 1,59 GHz, 100 pacotes por trecho: `lab-cli01` → concentrador avg 3,2 ms e `lab-cli01` → `1.1.1.1` avg 13,5 ms, ambos com **0% de perda** |

**Causa raiz confirmada:** CPU do hospedeiro com frequência reduzida, insuficiente para as 4 VMs. Com a mesma carga e a CPU normal, a degradação constante não voltou. Ainda aparecem **picos isolados** (máximo de 51 ms em 100 pacotes, sobretudo em picos de uso, como o boot de uma VM), sem perda e sem alterar a média: característica de um laboratório virtualizado num notebook.

**Lições:**
- antes de qualquer teste, confirme a baseline;
- em ambiente virtualizado, investigue o hospedeiro quando a degradação aparece entre VMs ligadas diretamente;
- comprove a causa mudando **uma variável por vez** e repetindo a mesma medição.

---

## 11. Registro de validação

Validação realizada em 14–16/12/2026, com a VM `LAB-UBU-SRV01` desligada.

**Baseline (lab limpo):**

| Medição | Perda | avg | Observação |
|---|---|---|---|
| `lab-cli01` → CPE | 0% | 0,7–1,6 ms | |
| `lab-cli01` → concentrador | 0% | 1,5–4,6 ms | |
| `lab-cli01` → `1.1.1.1` | 0% | 12,9–19,4 ms | Varia com a conexão do hospedeiro |
| `lab-cli01` → `tracepath` | — | — | `pmtu 1492` |
| `lab-cpe01` → concentrador | 0% | 0,7–2,3 ms | |
| `lab-rtr01` → CPE (`172.16.200.50`) | 0% | 2,1–2,8 ms | |
| `lab-rtr01` → `1.1.1.1` / `8.8.8.8` | 0% | 16,2 / 22,1 ms | `cpu-load` 13% |

**Incidente #07 reproduzido** (`netem delay 100ms 20ms loss 10%` na `pppoe-wan` do `lab-cpe01`):

| Medição no `lab-cli01` | Perda | avg | mdev | Leitura |
|---|---|---|---|---|
| → CPE | 0% | 0,72 ms | 0,20 ms | Normal |
| → concentrador | 0% | 100,0 ms | 10,3 ms | **A degradação começa aqui** |
| → `1.1.1.1` | 15% | 114,0 ms | 11,3 ms | Herda a degradação |

- **Comprovação:** `tc -s qdisc show dev pppoe-wan` foi de `dropped 0` para `dropped 13` (13 de 120 pacotes ≈ 10,8%, coerente com os 10% configurados).
- **Correção:** `tc qdisc del dev pppoe-wan root` → `qdisc noqueue`.
- **Pós-correção:** concentrador avg 1,48 ms, Internet avg 12,87 ms, 0% de perda, `curl -4 -I https://ubuntu.com` → `HTTP/2 200`.
