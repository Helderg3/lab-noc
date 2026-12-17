# RB-03 — Sem acesso de gerência ao equipamento

| Campo | Valor |
|---|---|
| **ID** | RB-03 |
| **Ambiente** | LAB-NOC — rede de gerência (Host-Only / OOB) |
| **Nível** | N1 — Suporte / NOC |
| **Sintoma de entrada** | O analista não consegue acessar um equipamento pela gerência (SSH/PuTTY não conecta) |
| **Equipamentos envolvidos** | Windows (hospedeiro), `lab-cli01`, `lab-cpe01`, `lab-rtr01`, `LAB-UBU-SRV01` |
| **Versão** | 1.0 — baseado em incidente real no laboratório (14–15/12/2026); causa 5.4 validada em 16/12/2026 |
| **Relacionados** | [RB-01 — Cliente sem Internet](RB-01-cliente-sem-internet-pppoe.md) · [RB-02 — Latência e perda](RB-02-latencia-perda-de-pacotes.md) |

> Este runbook foi escrito a partir de um incidente real ocorrido no laboratório, e não de uma simulação. Os endereços e nomes são do LAB-NOC, não de uma rede de produção. O registro completo está na [seção 10](#10-registro-do-incidente-real).

---

## 1. Objetivo

Restabelecer o acesso de gerência a um equipamento, localizando **em qual camada** o acesso falha: equipamento desligado, endereçamento, rede, camada 2 ou serviço.

Regra principal:

> **Leia a mensagem de erro antes de agir. Ela já diz em qual camada começar.**

Sem gerência, o analista fica "cego" justamente quando mais precisa investigar. Por isso a gerência deve ser **independente** do caminho do cliente e **não depender de DHCP**.

---

## 2. Baseline da rede de gerência

Rede `192.168.56.0/24`, Host-Only do VirtualBox (adaptador `VirtualBox Host-Only Ethernet Adapter`, que no Windows aparece como "Ethernet 2"). **Todos os endereços são fixos e não há gateway nessa rede.**

| Equipamento | Interface | Endereço | Placa no VirtualBox |
|---|---|---|---|
| Windows (hospedeiro) | Ethernet 2 | `192.168.56.1` | — |
| `LAB-UBU-SRV01` | `enp0s8` | `192.168.56.103` | Host-Only |
| `lab-rtr01` | `ether2` | `192.168.56.104` | Host-Only |
| `lab-cpe01` | `eth2` (OOB) | `192.168.56.105` | Adaptador 3 |
| `lab-cli01` | `enp0s3` | `192.168.56.210` | Adaptador 1 |

**Estado esperado na `lab-cli01`:**

```text
$ ip -4 addr show enp0s3
    inet 192.168.56.210/24 brd 192.168.56.255 scope global enp0s3
       valid_lft forever preferred_lft forever

$ ip route
default via 192.168.1.1 dev enp0s8 proto dhcp src 192.168.1.x metric 100
192.168.56.0/24 dev enp0s3 proto kernel scope link src 192.168.56.210
```

- `valid_lft forever` e **sem** a palavra `dynamic`: endereço fixo.
- **Uma única** rota `default`, pela `enp0s8` (rede do assinante). A gerência **não** tem gateway.

---

## 3. Fluxo de diagnóstico

```mermaid
flowchart TD
    A([PuTTY não conecta]) --> B{Qual o erro?}
    B -- Connection refused --> S[Rede OK, serviço recusou<br/>ver 5.4]
    B -- Access denied --> C[Rede e SSH OK<br/>credencial/usuário]
    B -- Connection timed out --> D{VM ligada e<br/>boot concluído?}
    D -- Não --> V[Ligar a VM e aguardar<br/>ver 5.2]
    D -- Sim --> E{Windows pinga outro<br/>equipamento da gerência?}
    E -- Não --> H[Adaptador Host-Only<br/>do Windows — ver 5.3]
    E -- Sim --> F{Pelo console, a interface<br/>de gerência tem IP?}
    F -- Não --> I[Gerência sem IP<br/>ver 5.1]
    F -- Sim --> G{Camada 2 OK?<br/>ip neigh / ping a outro<br/>equipamento da gerência}
    G -- Não --> P[Placa na rede errada ou<br/>cabo virtual — ver 5.3]
    G -- Sim --> S
```

---

## 4. Procedimento passo a passo

O exemplo usa a `lab-cli01` (`192.168.56.210`). Para outro equipamento, troque o endereço e a interface pelos da baseline.

### Passo 1 — Ler a mensagem de erro

| Erro do PuTTY | O que significa | Onde começar |
|---|---|---|
| `Network error: Connection timed out` | Nenhuma resposta. Os pacotes não chegam ou não voltam | Rede / endereçamento (Passo 2) |
| `Network error: Connection refused` | O equipamento respondeu, mas nada aceita conexão na porta 22 | Serviço SSH ([5.4](#54-serviço-ssh-parado-ou-firewall)) |
| `Access denied` | Rede e SSH funcionando | Usuário ou senha |

> Um serviço parado normalmente gera **refused**, não **timeout**. Se deu timeout, o problema está antes do serviço.

### Passo 2 — A VM está ligada?

No **VirtualBox**: a VM precisa estar **Em execução**, e o console deve mostrar a tela de login. Restaurar um snapshot costuma deixar a VM desligada, e o SSH só responde depois que o boot termina.

### Passo 3 — O Windows alcança a rede de gerência?

No **Windows** (`cmd`):

```cmd
ping 192.168.56.210
ping 192.168.56.105
```

O segundo destino é **outro equipamento da mesma rede**, usado como comparação:

| `.210` | `.105` | Leitura |
|---|---|---|
| Falha | Responde | A rede de gerência do Windows funciona. O problema é da `lab-cli01` → Passo 4 |
| Falha | Falha | O problema é do lado do Windows / adaptador Host-Only → [5.3](#53-placa-na-rede-errada-ou-adaptador-host-only) |
| Responde | — | A rede está OK. Se o PuTTY ainda falha, ver [5.4](#54-serviço-ssh-parado-ou-firewall) |

### Passo 4 — Entrar pelo console e ver o endereçamento

Sem gerência, use o **console da VM no VirtualBox**, que equivale à porta de console de um equipamento físico.

Na `lab-cli01` (console):

```bash
ip -4 addr show enp0s3
ip route get 192.168.56.1
```

| Resultado | Leitura |
|---|---|
| `enp0s3` sem `inet 192.168.56.210` | **A gerência está sem IP** → [5.1](#51-gerência-sem-ip-incidente-real) |
| `192.168.56.1 via 192.168.1.1 dev enp0s8` | Sem rota própria para a gerência, o tráfego sai pela rede do assinante: confirma a falta de IP na `enp0s3` |
| `192.168.56.1 dev enp0s3 src 192.168.56.210` | Endereçamento e rota corretos → Passo 5 |

> Sintoma típico de gerência sem IP: `ping 192.168.56.1` responde com `From 192.168.1.1 ... Destination Port Unreachable`. É o CPE recusando encaminhar da LAN do assinante para a rede de gerência, o que é o **comportamento correto**: o assinante não deve alcançar a gerência.

### Passo 5 — Testar a camada 2

Na `lab-cli01`:

```bash
ip neigh show dev enp0s3
ping -c 4 192.168.56.105
```

No **Windows**:

```cmd
arp -a | findstr 192.168.56.210
```

| Resultado | Leitura |
|---|---|
| `192.168.56.1` com MAC (`REACHABLE`/`STALE`) e ping ao `.105` OK | Camada 2 OK → Passo 6 |
| `FAILED` / `INCOMPLETE` e ping ao `.105` falhando | A placa não troca quadros na rede Host-Only → [5.3](#53-placa-na-rede-errada-ou-adaptador-host-only) |

> **Falso positivo comum:** `ping 192.168.56.1` (da VM para o Windows) falhar **não prova** problema de rede. O Firewall do Windows normalmente não responde ping vindo dessa rede. Valide sempre pelo sentido Windows → VM e por um terceiro equipamento (`.105`).

### Passo 6 — Verificar o serviço SSH

Na `lab-cli01`:

```bash
sudo ss -tlnp | grep ':22'
sudo ufw status
```

**Esperado:** porta 22 escutando em `0.0.0.0:22` e `ufw` inativo (ou com regra liberando a porta 22). Caso contrário → [5.4](#54-serviço-ssh-parado-ou-firewall).

> No Ubuntu do LAB, quem escuta a porta 22 pode ser o `systemd` (ativação por socket), e não só o `sshd`. As duas situações são normais: ver [5.4](#54-serviço-ssh-parado-ou-firewall).

---

## 5. Causas conhecidas e correção

### 5.1 Gerência sem IP (incidente real)

- **Evidência:** `enp0s3` em `UP`, mas sem IPv4; `ip route get 192.168.56.1` saindo pela `enp0s8`.
- **Verificar a configuração** (na `lab-cli01`):
  ```bash
  sudo cat /etc/netplan/00-installer-config.yaml
  ```
  `dhcp4: true` na interface de gerência significa que o endereço dependia de um servidor DHCP. Se o DHCP não responder, a interface fica sem IP.
- **Contorno imediato** (temporário, some no próximo boot ou na próxima reconfiguração da rede):
  ```bash
  sudo ip addr add 192.168.56.210/24 dev enp0s3
  ```
- **Correção definitiva: IP fixo no netplan.** O bloco da `enp0s3` fica assim:
  ```yaml
      enp0s3:
        match:
          macaddress: 08:00:27:41:51:7d
        set-name: enp0s3
        dhcp4: false
        dhcp6: false
        accept-ra: false
        optional: true
        addresses:
          - 192.168.56.210/24
  ```
  **Não** coloque gateway nem rotas na interface de gerência: a rota padrão precisa continuar na `enp0s8`.
- **Conferir e aplicar com segurança:**
  ```bash
  sudo cat -A /etc/netplan/00-installer-config.yaml   # Tab aparece como ^I: não pode haver nenhum
  sudo netplan try                                     # desfaz sozinho em 120 s se não for confirmado
  ```
- **Confirmação:** `ip -4 addr show enp0s3` com `valid_lft forever` e sem `dynamic`; o IP precisa **sobreviver a um reboot**.
- **Depois:** tirar um snapshot novo da VM (ver [seção 9](#9-particularidades-do-laboratório)).

### 5.2 VM desligada ou ainda inicializando

- **Evidência:** timeout, VM não aparece **Em execução** no VirtualBox ou o console ainda mostra o boot.
- **Correção:** ligar a VM e aguardar a tela de login.

### 5.3 Placa na rede errada ou adaptador Host-Only

- **Verificar no VirtualBox** (Configurações → Rede) se a placa de gerência de cada VM está em **Placa de rede exclusiva de hospedeiro (Host-Only)**, com o **mesmo Nome** de adaptador e **Virtual Cable Connected** marcado:
  - `lab-cli01` → Adaptador 1;
  - `lab-cpe01` → Adaptador 3.
- **Verificar no Windows** (`cmd`): `ipconfig /all` → o adaptador com `192.168.56.1` e a **Descrição** `VirtualBox Host-Only Ethernet Adapter`.
- **Correção:** escolher o mesmo adaptador Host-Only em todas as VMs. Para "religar o cabo" virtual: janela da VM → **Dispositivos → Rede** → desmarcar e marcar **Conectar cabo**.

### 5.4 Serviço SSH parado ou firewall

- **Evidência:** `Network error: Connection refused`, que aparece **na hora** (o *timeout* demora ~20 segundos), e nada escutando na porta 22.
- **Entender como o SSH sobe nesta VM.** O Ubuntu do LAB usa **ativação por socket**:

  | Unidade | Estado normal | Papel |
  |---|---|---|
  | `ssh.socket` | `active`, **`enabled`** | O `systemd` escuta a porta 22 desde o boot |
  | `ssh.service` | `active` quando há conexão, **`disabled`** | É ligado pelo socket quando chega a primeira conexão (`TriggeredBy: ssh.socket`) |

  `ssh.service` como **`disabled` não é defeito**. Não rode `systemctl enable ssh` para "corrigir" isso.
- **Verificar** (na VM, pelo console):
  ```bash
  systemctl status ssh.socket --no-pager
  systemctl status ssh --no-pager
  systemctl is-enabled ssh.socket ssh
  sudo ss -tlnp | grep ':22'
  ```
- **Correção:** religar o socket. Ele volta a escutar a porta e liga o serviço na próxima conexão:
  ```bash
  sudo systemctl start ssh.socket
  ```
  Se o socket não estiver habilitado para o boot (`is-enabled` diferente de `enabled`): `sudo systemctl enable --now ssh.socket`.
- **Atenção:** `systemctl stop ssh` sozinho **não** derruba o acesso. O `systemd` avisa (`Stopping 'ssh.service', but its triggering units are still active: ssh.socket`) e continua escutando a porta 22. Para o acesso realmente parar, é preciso parar o socket também.
- Se o `ufw` estiver ativo sem regra para o SSH: `sudo ufw allow 22/tcp`.

> **Validado no LAB (16/12/2026):** com `systemctl stop ssh`, o PuTTY continuou conectando (o socket religou o `ssh.service` 3 segundos antes do login); com `systemctl stop ssh.socket ssh`, o `ss` ficou vazio e o PuTTY mostrou `Connection refused`; com `systemctl start ssh.socket`, o acesso voltou e o `is-enabled` ficou igual ao estado inicial (`enabled` / `disabled`).

---

## 6. Validação antes de encerrar

- [ ] Windows → `ping 192.168.56.210` com 0% de perda;
- [ ] PuTTY conecta em `192.168.56.210`;
- [ ] `ip -4 addr show enp0s3` com o IP fixo (`valid_lft forever`);
- [ ] `ip route` com **uma única** rota `default`, pela `enp0s8`;
- [ ] o acesso **continua funcionando depois de um reboot** da VM;
- [ ] snapshot atualizado.

---

## 7. Quando escalar para o N2

Em uma operação real, escale quando:

- **vários equipamentos** perdem a gerência ao mesmo tempo (indício de falha na própria rede de gerência);
- o equipamento continua sem gerência e **também sem console** (exige acesso físico ou equipe de campo);
- a correção exige mudar a configuração de rede de um equipamento **em produção**. Mexer na interface pela qual você está conectado pode derrubar o seu próprio acesso: por isso o `netplan try`, com reversão automática.

> **Em produção, não reinicie equipamento para "tentar recuperar a gerência" sem autorização.** Primeiro verifique se o serviço do cliente está afetado (pelo monitoramento ou por outro caminho): perder a gerência nem sempre significa que o equipamento parou de funcionar.

---

## 8. Registro do chamado (modelo)

```text
Equipamento sem gerência:
Erro apresentado (timeout / refused / access denied):
Outros equipamentos da gerência acessíveis? (sim/não):
Acesso por console? (sim/não):
Endereçamento da interface de gerência:
Evidência principal (comando + saída):
Causa raiz:
Contorno aplicado:
Correção definitiva:
Validação (inclusive após reboot):
Status: Resolvido / Escalado para N2
```

---

## 9. Particularidades do laboratório

| Observação | Explicação | Como lidar |
|---|---|---|
| Ping da VM para o Windows (`192.168.56.1`) não responde | O Firewall do Windows não responde ping vindo da rede Host-Only | Testar no sentido Windows → VM e contra outro equipamento |
| Restaurar um snapshot antigo traz o problema de volta | O snapshot é uma "foto" anterior à correção | Depois de corrigir, tirar um snapshot novo (ex.: `FINAL-F9-CLIENT-v2`) e passar a usá-lo como baseline |
| O console do VirtualBox funciona sem rede | É o equivalente à porta de console de um equipamento físico | Usar como acesso alternativo quando a gerência cair |
| `netplan try` recusou o arquivo com `unknown key 'dd'` | O comando `dd` do Vim foi digitado em modo de inserção e virou texto no YAML | Conferir com `sudo cat -A` antes de aplicar; o `netplan try` valida o arquivo e não aplica nada com erro |
| `cat` no arquivo do netplan retorna `Permission denied` | Os arquivos do netplan só podem ser lidos pelo root | Usar `sudo cat` |
| `ssh.service` aparece como `disabled` | O SSH é ligado por ativação de socket (`ssh.socket` é que fica `enabled`) | Estado normal: não "corrigir" |
| `ss` mostra o `systemd`, e não o `sshd`, na porta 22 | Com ativação por socket, o `systemd` segura a porta até a primeira conexão | Estado normal |

---

## 10. Registro do incidente real

Incidente ocorrido entre 14 e 15/12/2026, durante a validação do RB-02.

| Etapa | Evidência |
|---|---|
| Sintoma | PuTTY → `192.168.56.210`: `Network error: Connection timed out` |
| Comparação | Windows → `.210`: timeout · Windows → `.105` (`lab-cpe01`): 0% de perda, < 1 ms |
| Endereçamento | Console da `lab-cli01`: `enp0s3` em `UP`, **sem IPv4** (só IPv6 link-local) |
| Rota | `ip route get 192.168.56.1` → `via 192.168.1.1 dev enp0s8` |
| Sintoma secundário | `ping 192.168.56.1` → `From 192.168.1.1 ... Destination Port Unreachable` |
| Configuração | netplan com `dhcp4: true` na `enp0s3`: a gerência dependia do DHCP do VirtualBox |
| Hipótese descartada | Placa na rede errada: `lab-cli01` (Adaptador 1), `lab-cpe01` (Adaptador 3) e Windows (Ethernet 2) estavam no mesmo `VirtualBox Host-Only Ethernet Adapter` |
| Contorno | `ip addr add 192.168.56.210/24 dev enp0s3` → rota passa a `dev enp0s3` |
| Camada 2 | `ip neigh`: `192.168.56.1` com MAC `0a:00:27:00:00:05` (o mesmo do "Ethernet 2" no `ipconfig /all`) · `lab-cli01` → `.105`: 0% de perda · Windows → `.210`: 0% · `arp -a`: `.210` = `08-00-27-41-51-7d` |
| Falso positivo | `lab-cli01` → `192.168.56.1`: 100% de perda, mesmo com a camada 2 OK (Firewall do Windows) |
| Serviço | `sshd` escutando em `0.0.0.0:22` · `ufw` inativo |
| Correção | IP fixo `192.168.56.210/24` no netplan, sem gateway, aplicado com `netplan try` |
| Validação | Após reboot: `inet 192.168.56.210/24 ... valid_lft forever`, rota `default` única via `enp0s8`, PuTTY conectando |

**Causa raiz:** a interface de gerência da `lab-cli01` dependia de DHCP e ficou sem endereço. O endereço que era entregue pelo DHCP do VirtualBox deixou de ser atribuído. O motivo exato de o DHCP não ter respondido não foi investigado, porque a correção eliminou a dependência.

**Lições:**
- gerência com IP fixo, sem gateway e independente do caminho do cliente;
- a mensagem de erro (timeout × refused) aponta a camada antes de qualquer comando;
- compare com outro equipamento da mesma rede para separar "problema do equipamento" de "problema da rede";
- ping sem resposta não prova falha: o destino pode só não responder ICMP;
- corrija de forma **permanente** e prove com um reboot; depois, atualize a baseline (snapshot).
