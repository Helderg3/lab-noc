# RB-04 — Serviço indisponível no servidor Linux

| Campo | Valor |
|---|---|
| **ID** | RB-04 |
| **Ambiente** | LAB-NOC — servidor de apoio `LAB-UBU-SRV01` |
| **Nível** | N1 — Suporte / NOC |
| **Sintoma de entrada** | O health check reporta `[FALHA]` / `exit 1`, ou um usuário relata que um site/serviço não abre |
| **Equipamentos envolvidos** | `LAB-UBU-SRV01` (Apache e Nginx), Windows (teste do lado do cliente) |
| **Ferramenta** | [LAB-NOC Health Check](https://github.com/Helderg3/lab-noc-health-check) (`lab-health.sh` v0.6) |
| **Versão** | 1.0 — validado no laboratório em 17/12/2026 |
| **Relacionados** | [RB-03 — Sem acesso de gerência](RB-03-sem-acesso-de-gerencia.md) |

> Este runbook foi escrito e testado em ambiente de laboratório, com duas falhas simuladas (serviço parado e erro de configuração). Os resultados estão na [seção 11](#11-registro-de-validação).

---

## 1. Objetivo

Restabelecer um serviço que parou de atender, separando **três situações diferentes**:

1. o serviço **foi parado** (parada limpa);
2. o serviço **caiu ou não consegue subir** (falha);
3. o serviço está **rodando, mas não atende**.

Regra principal:

> **Antes de reiniciar qualquer coisa, descubra por que parou. Antes de subir de novo, teste a configuração.**

---

## 2. Baseline do servidor

| Item | Apache | Nginx |
|---|---|---|
| Serviço | `apache2` | `nginx` |
| Estado (`is-active` / `is-enabled`) | `active` / `enabled` | `active` / `enabled` |
| Porta | `80` (`*:80`) | `8080` (`0.0.0.0:8080` e `[::]:8080`) |
| Teste de configuração | `sudo apache2ctl configtest` → `Syntax OK` | `sudo nginx -t` → `test is successful` |
| Arquivo da porta | `/etc/apache2/ports.conf` (`Listen 80`) | `/etc/nginx/sites-available/default` (`listen 8080 default_server;`) |
| Logs | `journalctl -u apache2` · `/var/log/apache2/error.log` | `journalctl -u nginx` · `/var/log/nginx/error.log` |
| Teste do cliente | `curl -I http://192.168.56.103` → `200 OK` | `curl -I http://192.168.56.103:8080` → `200 OK` |

**Health check em estado normal:**

```text
$ bash ~/lab/scripts/lab-health/lab-health.sh | grep -A3 'Servicos'; echo "exit=${PIPESTATUS[0]}"
[Servicos]
Apache..........: active [OK]
Nginx...........: active [OK]

exit=0
```

---

## 3. Fluxo de diagnóstico

```mermaid
flowchart TD
    A([Health check FALHA<br/>ou site não abre]) --> B[Qual serviço?<br/>Testar todos do lado do cliente]
    B --> C{systemctl status}
    C -- inactive dead --> D[Parada limpa<br/>quem parou? — ver 5.1]
    C -- failed --> E[Não sobe<br/>ver logs — ver 5.2]
    C -- active --> F[Rodando, mas não atende<br/>porta e resposta — ver 5.3]
    D --> G{nginx -t /<br/>apache2ctl configtest}
    E --> G
    G -- OK --> H[systemctl start]
    G -- Erro --> I[Corrigir o arquivo e a linha<br/>apontados pelo teste]
    I --> G
    H --> J([Validar: health check<br/>e teste do cliente])
```

---

## 4. Procedimento passo a passo

Os exemplos usam o Nginx. Para o Apache, troque `nginx` por `apache2`, e `nginx -t` por `apache2ctl configtest`.

### Passo 1 — Confirmar o alerta

No `LAB-UBU-SRV01`:

```bash
bash ~/lab/scripts/lab-health/lab-health.sh | grep -A3 'Servicos'; echo "exit=${PIPESTATUS[0]}"
```

- `exit=1` com `[FALHA]` → anote **qual serviço** e **qual estado** (`inactive`, `failed`).
- O `PIPESTATUS[0]` pega o código de saída do script, não do `grep`.

### Passo 2 — Medir o escopo do lado do cliente

No **Windows** (`cmd`):

```cmd
curl -I http://192.168.56.103
curl -I http://192.168.56.103:8080
```

| Resultado | Leitura |
|---|---|
| Um responde `200 OK` e o outro `curl: (7) Failed to connect` | Falha **isolada em um serviço**. O servidor e a rede estão OK |
| Nenhum responde | Pode ser o servidor inteiro ou a rede: verificar o acesso de gerência ([RB-03](RB-03-sem-acesso-de-gerencia.md)) |

### Passo 3 — Ler o estado do serviço

No `LAB-UBU-SRV01`:

```bash
systemctl status nginx --no-pager -l
```

| `Active:` | Significado | Próximo passo |
|---|---|---|
| `inactive (dead)`, com `ExecStop ... status=0/SUCCESS` | **Parada limpa:** alguém ou algo mandou parar | [5.1](#51-serviço-parado-parada-limpa) |
| `failed (Result: exit-code)` | **Falha:** o serviço não conseguiu subir ou caiu | [5.2](#52-erro-de-configuração-o-serviço-não-sobe) |
| `active (running)` | O processo está rodando | [5.3](#53-serviço-ativo-mas-sem-resposta) |

> A diferença entre **parada limpa** e **falha** muda a pergunta do chamado: "quem parou?" ou "por que caiu?".

### Passo 4 — Ler os logs

No `LAB-UBU-SRV01`:

```bash
sudo journalctl -u nginx -n 20 --no-pager
sudo tail -n 20 /var/log/nginx/error.log
```

Procure:

- `Stopping` / `Stopped` sem erro: parada limpa. O horário ajuda a descobrir quem parou;
- `[emerg]`: erro que impede o serviço de subir. A linha diz o **arquivo** e o **número da linha**;
- `Failed with result 'exit-code'`: o serviço tentou subir e falhou.

### Passo 5 — Testar a configuração

No `LAB-UBU-SRV01`:

```bash
sudo nginx -t
```

- `syntax is ok` / `test is successful` → a configuração pode subir;
- `[emerg] ... in /caminho/arquivo.conf:N` + `test failed` → **não suba nem reinicie** o serviço antes de corrigir o arquivo apontado.

> `apache2ctl configtest` pode mostrar o aviso `AH00558: ... Could not reliably determine the server's fully qualified domain name`. **Não é erro:** o que vale é o `Syntax OK` no fim.

### Passo 6 — Porta e resposta

No `LAB-UBU-SRV01`:

```bash
sudo ss -tlnp | grep -E ':80 |:8080 '
curl -sI http://127.0.0.1:8080 | head -1
```

- Nada escutando na porta → o serviço não está atendendo (combina com `inactive` ou `failed`).
- Local responde, mas o Windows não → o problema está entre o cliente e o servidor (rede ou firewall).

---

## 5. Causas conhecidas e correção

### 5.1 Serviço parado (parada limpa)

- **Evidência:** `Active: inactive (dead)`, `ExecStop ... (code=exited, status=0/SUCCESS)` e, no journal, `Stopping` → `Deactivated successfully` → `Stopped`, sem `[emerg]`.
- **Antes de subir:** descubra **quem parou e por quê**, pelo horário no journal. Em produção, uma parada limpa pode ser **manutenção programada**: subir o serviço no meio dela pode atrapalhar o trabalho de outra equipe.
- **Correção:**
  ```bash
  sudo nginx -t && sudo systemctl start nginx
  ```
  O `&&` só deixa o `start` rodar se o teste passar.
- **Validado no LAB:** simulação A ([seção 11](#11-registro-de-validação)).

### 5.2 Erro de configuração (o serviço não sobe)

- **Evidência:** `Active: failed (Result: exit-code)`, `ExecStartPre=/usr/sbin/nginx -t ... status=1/FAILURE` e, no journal, `[emerg] unknown directive "..." in /etc/nginx/conf.d/arquivo.conf:1`.
- **Como acontece:** alguém altera a configuração e não testa. O serviço **continua no ar**, porque o processo em execução usa a configuração que leu quando subiu. O erro fica "escondido" no disco e só aparece na próxima reinicialização, que pode ser um reboot de madrugada.
- **Correção:** corrigir (ou reverter) o arquivo e a linha apontados pelo `[emerg]`, e então:
  ```bash
  sudo nginx -t && sudo systemctl start nginx
  ```
- **Validado no LAB:** simulação B ([seção 11](#11-registro-de-validação)).

#### `reload` × `restart` com a configuração quebrada (validado)

| Comando | O que aconteceu no LAB | Serviço |
|---|---|---|
| `sudo nginx -t` | `test failed`, apontando o arquivo e a linha | **No ar** (`active`, `200 OK`) |
| `sudo systemctl reload nginx` | `Reload failed`, `exit=1`. O Nginx recusou a configuração nova e manteve a antiga | **No ar** (`active`, `200 OK`) |
| `sudo systemctl restart nginx` | Parou, tentou subir, o teste falhou: `failed` | **Fora** (`curl: (7) Failed to connect`) |

**Boas práticas que saem disso:**
1. depois de alterar uma configuração, **sempre** rode `nginx -t` (ou `apache2ctl configtest`);
2. para aplicar uma configuração nova, prefira **`reload`**: se houver erro, ele falha sem derrubar o serviço;
3. use `restart` só quando necessário, e **nunca** sem testar a configuração antes.

### 5.3 Serviço ativo, mas sem resposta

> **Não reproduzido no LAB.** Procedimento de referência.

- **Evidência:** `systemctl` mostra `active (running)`, mas o cliente não recebe resposta. **O health check não detecta esse caso**, porque só verifica o `is-active` (ver [seção 10](#10-particularidades-do-laboratório)).
- **Verificar:**
  - `sudo ss -tlnp | grep nginx`: o serviço está escutando na **porta esperada** (8080)? Uma alteração no `listen` muda a porta sem derrubar o serviço;
  - `curl -sI http://127.0.0.1:8080 | head -1`: responde localmente? Se sim e o cliente não, investigar rede/firewall;
  - `sudo tail -n 20 /var/log/nginx/error.log`: erros de permissão, arquivos ausentes, falha de upstream;
  - se outro processo já usa a porta, o log mostra `bind() to 0.0.0.0:8080 failed (98: Address already in use)`.
- **Ação:** corrigir a causa identificada. Se não houver causa clara, escalar (seção 7).

---

## 6. Validação antes de encerrar

- [ ] `nginx -t` (ou `apache2ctl configtest`) sem erro;
- [ ] `systemctl is-active` → `active`;
- [ ] porta esperada escutando (`ss -tlnp`);
- [ ] health check com os dois `[OK]` e `exit=0`;
- [ ] teste do cliente (Windows): `curl -I` retornando `200 OK` nas duas portas;
- [ ] nenhum arquivo de teste ou de configuração temporária esquecido.

---

## 7. Quando escalar para o N2

Escale quando:

- a correção exige **alterar a configuração do serviço** além de reverter uma mudança evidente (o N1 identifica a linha; a decisão sobre o conteúdo é de quem administra o serviço);
- o serviço **cai de novo** depois de subir (indício de causa que não é configuração: recurso, aplicação, dependência);
- o servidor inteiro está inacessível, ou **vários serviços** caíram juntos;
- a parada foi limpa e **ninguém sabe quem parou** (pode ser manutenção de outra equipe ou acesso indevido).

> Em produção, `restart` causa uma interrupção, mesmo que curta. Siga o processo de mudança da operação e, se houver dúvida, confirme antes.

---

## 8. Registro do chamado (modelo)

```text
Serviço afetado:
Origem do alerta (health check / usuário):
Escopo (só este serviço? outros OK?):
Estado no systemctl (inactive dead / failed / active):
Evidência principal (journal / nginx -t):
Causa raiz:
Ação executada:
Validação (health check exit, curl do cliente):
Status: Resolvido / Escalado para N2
```

---

## 9. Mapa rápido de decisão

| Evidência | Situação | Seção |
|---|---|---|
| `inactive (dead)`, `ExecStop ... SUCCESS`, sem `[emerg]` | Parada limpa | 5.1 |
| `failed (Result: exit-code)`, `[emerg]` no journal | Erro de configuração | 5.2 |
| `nginx -t` falha, mas o serviço está `active` | Configuração quebrada "escondida": **não reiniciar** | 5.2 |
| `active (running)`, mas o cliente não recebe resposta | Porta, rede ou aplicação | 5.3 |
| Nenhum serviço responde ao cliente | Servidor ou rede | RB-03 |

---

## 10. Particularidades do laboratório

| Observação | Explicação | Como lidar |
|---|---|---|
| O health check verifica só o `systemctl is-active` | Não testa a porta nem a resposta HTTP | Complementar com `ss` e `curl` (Passo 6). O caso 5.3 passaria despercebido |
| Disco em 80% ou 90% não muda o `exit` do script | Só os serviços definem o `exit` | Ler o campo "Status do disco" na saída |
| `lab-health.timer` instalado, mas `disabled` / `inactive` | O agendamento (1 min após o boot, depois a cada 2 min) foi testado e funcionou. Foi **desativado de propósito**, por ser um ambiente de laboratório | Hoje o script roda **manualmente**. Para reativar: `sudo systemctl enable --now lab-health.timer` |
| O último registro em `~/lab/logs/lab-health.log` é da v0.5, com `Nginx: inactive [FALHA]` | Execução antiga, de quando o agendamento estava ativo | Histórico, não reflete o estado atual |
| `AH00558` no `apache2ctl configtest` | Falta `ServerName` global | Aviso, não erro: vale o `Syntax OK` |
| `curl: (7) Failed to connect ... after ~2000 ms` no Windows | Conexão recusada (nada escutando na porta) | Não confundir com timeout de rede |
| A porta do Nginx não está em `sites-enabled/` diretamente | `sites-enabled/default` é um link para `sites-available/default` | Para achar a porta: `sudo grep -rn 'listen' /etc/nginx/` |

---

## 11. Registro de validação

Validação realizada em 17/12/2026, no `LAB-UBU-SRV01`.

### Simulação A — Serviço parado

| Etapa | Comando | Resultado |
|---|---|---|
| Quebrar | `sudo systemctl stop nginx` | — |
| Detectar | health check | `Nginx: inactive [FALHA]`, `exit=1` |
| Cliente | Windows → `:8080` / `:80` | `curl: (7) Failed to connect` / `200 OK` (Apache): falha isolada |
| Estado | `systemctl status nginx` | `inactive (dead)`, `ExecStop ... status=0/SUCCESS` |
| Logs | `journalctl -u nginx` | `Stopping` → `Deactivated successfully` → `Stopped` |
| Porta | `ss -tlnp \| grep ':8080'` | Nada escutando |
| Corrigir | `sudo nginx -t && sudo systemctl start nginx` | `test is successful` |
| Validar | `curl -I` / health check | `200 OK` / `exit=0` |

### Simulação B — Erro de configuração

| Etapa | Comando | Resultado |
|---|---|---|
| Quebrar | `echo 'diretiva_invalida on;' \| sudo tee /etc/nginx/conf.d/rb04-teste.conf` | — |
| Teste | `sudo nginx -t` | `[emerg] unknown directive "diretiva_invalida" in /etc/nginx/conf.d/rb04-teste.conf:1` · `test failed` |
| Serviço | `is-active` / `curl` local | `active` / `200 OK`: **ainda no ar** |
| `reload` | `sudo systemctl reload nginx` | `Reload failed`, `exit=1` · serviço **continua** `active`, `200 OK` |
| `restart` | `sudo systemctl restart nginx` | `exit=1` · `failed` · health check `[FALHA]`, `exit=1` · Windows `curl: (7)` |
| Estado | `systemctl status nginx` | `failed (Result: exit-code)`, `ExecStartPre ... status=1/FAILURE` |
| Logs | `journalctl -u nginx` | `[emerg]` com o arquivo e a linha · `Failed with result 'exit-code'` |
| Corrigir | `sudo rm /etc/nginx/conf.d/rb04-teste.conf` → `sudo nginx -t && sudo systemctl start nginx` | `test is successful` |
| Validar | `ls /etc/nginx/conf.d/` / health check / Windows | Vazia / `exit=0` / `200 OK` |

**Não validado:** a causa 5.3 (serviço ativo sem resposta) e o procedimento equivalente no Apache.
