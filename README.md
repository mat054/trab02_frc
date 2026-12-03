<h1 align="center">Trabalho 02 - Camada de Rede: NAT + DHCP + DNAT</h1>

<p align="center">
  Roteador FreeBSD com NAT, isolamento da LAN, DHCP com reserva por MAC<br>
  e redirecionamento da porta TCP 80 da WAN para a porta TCP 8080 de um cliente da LAN.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sistema-FreeBSD%2015.1-ab2b28?style=flat-square" alt="Sistema: FreeBSD 15.1">
  <img src="https://img.shields.io/badge/Firewall-PF-1f4e79?style=flat-square" alt="Firewall: PF">
  <img src="https://img.shields.io/badge/DHCP-dnsmasq-4a90a4?style=flat-square" alt="DHCP: dnsmasq">
  <img src="https://img.shields.io/badge/LAN-10.20.0.0%2F16-6f42c1?style=flat-square" alt="LAN 10.20.0.0/16">
  <img src="https://img.shields.io/badge/DNAT-TCP%2080%20%E2%86%92%208080-6aa84f?style=flat-square" alt="DNAT TCP 80 para 8080">
</p>

---

## Sobre o projeto

Trabalho 02 da disciplina **Fundamentos de Redes de Computadores** da Universidade de Brasília - FCTE, com o professor **Tiago Alves**.

A partir de uma rede de acesso `192.168.X.0/24` (rede cabeada do laboratório, gateway `192.168.X.1`), o trabalho configura um roteador que:

- assume um IP da rede de acesso na interface **WAN**;
- provê uma **LAN privada `/16`** (`10.20.0.0/16`, faixa RFC 1918);
- faz **NAT** de saída da LAN para a WAN;
- **isola** a LAN de acessos iniciados do lado de fora;
- distribui configurações de rede por **DHCP**, com **reserva de IP por MAC** e registro das concessões em log;
- aplica **DNAT** da porta TCP 80 da WAN para a porta TCP 8080 de um cliente da LAN.

Tudo é configurado à mão sobre o FreeBSD puro, com o **PF** da base do sistema e o **dnsmasq**. Não foi usada nenhuma distribuição pronta de firewall ou roteador.

---

## Integrantes

<div align="center">

| [<img src="https://res.cloudinary.com/dll5ypaj7/image/fetch/f_auto,w_300,h_300,c_fill,r_30,bo_2px_solid_rgb:2d333b/https://github.com/mat054.png" width="200">](https://github.com/mat054)<br><nobr><sub style="font-size: 160%;">Mateus Castro</sub></nobr> | [<img src="https://res.cloudinary.com/dll5ypaj7/image/fetch/f_auto,w_300,h_300,c_fill,r_30,bo_2px_solid_rgb:2d333b/https://github.com/LuizaMaluf.png" width="200">](https://github.com/LuizaMaluf)<br><nobr><sub style="font-size: 160%;">Luiza Maluf</sub></nobr> | [<img src="https://res.cloudinary.com/dll5ypaj7/image/fetch/f_auto,w_300,h_300,c_fill,r_30,bo_2px_solid_rgb:2d333b/https://github.com/arthurrochamoreira.png" width="200">](https://github.com/arthurrochamoreira)<br><nobr><sub style="font-size: 160%;">Arthur Moreira</sub></nobr> |
| :---: | :---: | :---: |

</div>

---

## Topologia

```text
 rede de acesso 192.168.X.0/24 (gateway 192.168.X.1)
        │
   vtnet0 (WAN) 192.168.X.Y
 ┌─────────────────────────────────────┐
 │ Roteador FreeBSD 15.1               │
 │ ip.forwarding · PF (NAT, filtro,    │
 │ DNAT) · dnsmasq (só DHCP)           │
 └─────────────────────────────────────┘
   vtnet1 (LAN) 10.20.0.1/16
        │
 LAN 10.20.0.0/16 ── cliente reservado 10.20.0.10 (servidor TCP :8080)
                 └── clientes comuns 10.20.0.100–200 (pool DHCP)
```

Os nomes `vtnet0`/`vtnet1` são os do ambiente de desenvolvimento. Em outro equipamento, as interfaces reais são informadas em `config/lab.env` (`WAN_IF` e `LAN_IF`).

### Endereçamento

| Item | Valor |
| :--- | :--- |
| **WAN** | `192.168.X.Y/24`, gateway `192.168.X.1` |
| **LAN** | `10.20.0.0/16` (`255.255.0.0`) |
| **Gateway da LAN** | `10.20.0.1` |
| **Pool DHCP** | `10.20.0.100` a `10.20.0.200`, concessão de 12 h |
| **Reserva por MAC** | `10.20.0.10`, fora do pool e destino do DNAT |
| **DNS entregue** | `192.168.X.1`, ou `164.41.101.4` / `164.41.101.11` se o professor indicar |

---

## Os cinco tópicos pedidos no enunciado

| Tópico | Resposta curta | Detalhes |
| :--- | :--- | :--- |
| **1. Sistema operacional** | **FreeBSD 15.1-RELEASE**, kernel GENERIC, instalação padrão. No desenvolvimento, arm64 em VM no UTM (QEMU) num Mac Apple Silicon; scripts e configurações não dependem da arquitetura | [docs/arquitetura.md](docs/arquitetura.md) |
| **2. Aplicações** | **PF**, **dnsmasq**, `sysctl`/`rc.conf`, **netcat**, `tcpdump` e `pfctl` (tabela abaixo) | [docs/arquitetura.md](docs/arquitetura.md#aplicações-utilizadas) |
| **3. Como implementar a LAN** | Preencher `config/lab.env` e rodar `sh scripts/apply.sh` como root | [docs/instalacao.md](docs/instalacao.md) |
| **4. Como validar** | `sh scripts/status.sh` e os roteiros `tests/01` a `tests/06` | [docs/validacao.md](docs/validacao.md) |
| **5. Limitações conhecidas** | Ambiente de desenvolvimento virtual, um cliente por link no UTM, só IPv4, entre outras | [docs/limitacoes.md](docs/limitacoes.md) |

---

## Aplicações utilizadas

| Aplicação | Origem | Função |
| :--- | :--- | :--- |
| **PF** (`pf`, `pfctl`) | base do FreeBSD | NAT de saída, firewall (isolamento) e DNAT |
| **dnsmasq** | pacote (`pkg install dnsmasq`) | só DHCP na LAN, com o DNS desligado: pool, gateway, DNS, máscara, reserva, leases e log |
| `ifconfig`, `sysctl`, `sysrc`, `rc.conf` | base | endereços, rota padrão e encaminhamento IPv4 persistentes |
| `dhclient` | base | cliente DHCP nos clientes da LAN |
| `nc` (netcat) | base | servidor TCP `:8080` no cliente e cliente TCP no host WAN |
| `tcpdump`, `pfctl -s*` | base | observar a tradução e os bloqueios |
| `doas` | pacote | root sem senha, **só na VM de desenvolvimento** |

---

## Como o roteador funciona

```text
                       host na WAN
                            │
              ┌─────────────┴─────────────┐
              ↓                           ↓
     192.168.X.Y:80                qualquer outra porta
              ↓                     ou acesso direto à LAN
     rdr ... tag DNAT                     ↓
              ↓                   block in on $wan all
     10.20.0.10:8080                      ↓
     (pass ... tagged DNAT)           descartado
```

- **NAT de saída.** O que a LAN envia para fora sai pela WAN com o IP do roteador: `nat on $wan from $lan_net -> ($wan)`. As respostas voltam pelo estado criado na saída.
- **Isolamento.** Tudo que é iniciado do lado da WAN é descartado (`block in on $wan all`), mesmo vindo de um host que tenha rota para `10.20.0.0/16`. As exceções valem só para o próprio roteador (SSH, ping no IP WAN e respostas DHCP) e para o DNAT.
- **DNAT.** A regra `rdr` reescreve `192.168.X.Y:80` para `10.20.0.10:8080` e **marca** o pacote. O filtro só libera `10.20.0.10:8080` para pacotes marcados (`tagged DNAT`). Assim, uma conexão direta a `10.20.0.10:8080` continua bloqueada.
- **DHCP.** O dnsmasq escuta só na interface da LAN (`interface=`, `bind-interfaces`, `no-dhcp-interface=`), então nenhuma resposta DHCP vaza para a rede do laboratório.

> O PF aplica a **última** regra que casa, exceto quando a regra tem `quick`. Por isso o bloqueio geral da WAN vem antes das exceções.

---

## Guia de instalação

### 1. Pré-requisitos

- FreeBSD 15.1 com **duas interfaces de rede**: uma na rede de acesso (WAN) e outra num segmento só da LAN, sem outro servidor DHCP.
- Acesso de root no roteador.
- Internet na WAN, para o `pkg` instalar o `dnsmasq`.
- Um cliente na LAN (o reservado, pelo MAC) e um host de teste do lado WAN.

### 2. Configure os parâmetros

```sh
cp config/lab.env.example config/lab.env
```

No laboratório, `config/lab.env` fica assim (os demais valores do exemplo não mudam):

```sh
WAN_IP=192.168.X.Y           # IP autorizado na rede de acesso
WAN_GATEWAY=192.168.X.1
DNS_IP=192.168.X.1           # ou 164.41.101.4 / 164.41.101.11, conforme o professor
RESERVED_MAC=<MAC do cliente que roda o servidor TCP>
```

Os scripts recusam `config/lab.env` que ainda tenha os valores de exemplo `X` e `Y`.

### 3. Aplique e confira

```sh
sh scripts/apply.sh          # pré-requisitos -> rede -> DHCP -> firewall -> status
sh scripts/status.sh         # deve terminar com "status: tudo OK"
```

Os scripts geram `/etc/pf.conf` e `/usr/local/etc/dnsmasq.conf` a partir dos templates, validam a sintaxe (`pfctl -nf`, `dnsmasq --test`) **antes** de instalar, guardam backup do arquivo anterior e gravam a configuração no `/etc/rc.conf` para valer após reiniciar.

### 4. Desfaça, se necessário

```sh
sh scripts/rollback.sh --sim   # desliga PF, DHCP, LAN e repasse; mantém a WAN
```

---

## Comandos disponíveis

| Comando (no roteador, como root) | Função |
| :--- | :--- |
| `sh scripts/apply.sh` | Aplica tudo em ordem segura e mostra o status |
| `sh scripts/status.sh` | Confere interfaces, rota, forwarding, PF, NAT, DNAT, bloqueio, DHCP e persistência |
| `sh scripts/00-check-prerequisites.sh` | Confere os pré-requisitos sem alterar nada |
| `sh scripts/01-setup-network.sh` | WAN, LAN `/16`, rota padrão e encaminhamento IPv4 |
| `sh scripts/02-setup-firewall.sh` | NAT, isolamento e DNAT no PF |
| `sh scripts/03-setup-dhcp.sh` | DHCP, reserva, leases e log no dnsmasq |
| `sh scripts/rollback.sh --sim` | Desfaz o roteador, mantendo a WAN |
| `sh tests/tcp-server.sh 8080` | Servidor TCP do DNAT, no cliente reservado |
| `sh tests/collect-evidence.sh` | Coleta evidências em `docs/evidencias/` |

Procedimentos de manutenção (bloquear ou remover um cliente, trocar a reserva, o pool ou a porta do DNAT) estão na [seção 9 de docs/instalacao.md](docs/instalacao.md#9-manutenção-bloquear-remover-e-alterar).

---

## Lista de testes

| # | Teste | Roteiro | Resultado em 10/11/2026 (UTM) |
| :---: | :--- | :--- | :---: |
| 01 | Conectividade | [tests/01-connectivity.md](tests/01-connectivity.md) | OK |
| 02 | Tradução de endereço (NAT) | [tests/02-nat.md](tests/02-nat.md) | OK |
| 03 | Isolamento de segmento | [tests/03-isolation.md](tests/03-isolation.md) | OK¹ |
| 04 | DHCP, reserva, leases e logs | [tests/04-dhcp.md](tests/04-dhcp.md) | OK |
| 05 | DNAT TCP 80 → 8080 com netcat | [tests/05-dnat.md](tests/05-dnat.md) | OK |
| 06 | Persistência após reinício | [tests/06-persistencia.md](tests/06-persistencia.md) | OK |

¹ A primeira rodada do teste 03 mostrou `10.20.0.10:8080` acessível direto por um host WAN com rota para a LAN. A falha foi corrigida com `tag DNAT` / `tagged DNAT` no PF (ver [docs/validacao.md](docs/validacao.md)).

As evidências estão em [docs/evidencias/](docs/evidencias/).

### Como conferir as leases do DHCP

```sh
cat /var/db/dnsmasq.leases                                     # <expira (epoch)> <MAC> <IP> <hostname> <client-id>
grep -E 'DHCP(DISCOVER|OFFER|REQUEST|ACK|NAK)' /var/log/dnsmasq.log | tail
tail -f /var/log/dnsmasq.log                                   # ciclo em tempo real durante um dhclient
```

---

## Estrutura do projeto

```text
trab02_frc/
│
├── config/
│   ├── lab.env.example          # parâmetros compartilhados (copiar para lab.env)
│   ├── pf.conf.template         # NAT, isolamento e DNAT
│   └── dnsmasq.conf.template    # DHCP, reserva, leases e log
│
├── scripts/
│   ├── 00-check-prerequisites.sh
│   ├── 01-setup-network.sh
│   ├── 02-setup-firewall.sh
│   ├── 03-setup-dhcp.sh
│   ├── apply.sh
│   ├── status.sh
│   └── rollback.sh
│
├── tests/
│   ├── 01-connectivity.md … 06-persistencia.md
│   ├── tcp-server.sh            # servidor TCP do DNAT
│   └── collect-evidence.sh
│
├── docs/
│   ├── arquitetura.md
│   ├── instalacao.md
│   ├── validacao.md
│   ├── limitacoes.md
│   └── evidencias/
│
├── entrega/
│   ├── checklist.md
│   └── config-renderizada/      # pf.conf, dnsmasq.conf e rc.conf finais
│
└── README.md
```

### Responsabilidades principais

| Arquivo | Responsabilidade |
| :--- | :--- |
| `config/pf.conf.template` | Regras do PF: NAT, isolamento e DNAT |
| `config/dnsmasq.conf.template` | DHCP restrito à LAN, reserva por MAC, leases e log |
| `scripts/01-setup-network.sh` | Interfaces, rota padrão e encaminhamento IPv4 persistentes |
| `scripts/02-setup-firewall.sh` | Renderiza, valida e aplica o `pf.conf` |
| `scripts/03-setup-dhcp.sh` | Instala, renderiza, valida e aplica o `dnsmasq.conf` |
| `scripts/apply.sh` | Executa 00 → 01 → 03 → 02 → status, com log em `/var/log/trab02-apply.log` |
| `scripts/status.sh` | Conferência de leitura, com OK/FALHA por item |
| `tests/*.md` | Roteiros de teste com passos e resultado esperado |

---

## Características e limitações

- Só IPv4: não há NAT, DHCPv6 nem anúncio de rotas IPv6 na LAN.
- O roteador não serve DNS; os clientes usam o `DNS_IP` entregue pelo DHCP.
- O DNAT aponta para um único IP (o reservado) e só é testável de fora, porque não há *hairpin NAT*.
- Bloqueios do firewall são silenciosos (`block-policy drop`): tentativas dão *timeout*, não "conexão recusada".
- Ajustes manuais em `/etc/pf.conf` ou no `dnsmasq.conf` se perdem quando os scripts rodam de novo.
- O desenvolvimento e os testes registrados foram feitos em VMs no UTM, com um cliente por link de LAN.

A lista completa está em [docs/limitacoes.md](docs/limitacoes.md).

---

## Referências

- **WRIGHT, G. R.; STEVENS, W. R.** *TCP/IP Illustrated, Vol. 2.* Addison-Wesley, 1995.
- **LUCAS, M. W.** *Networking for System Administrators.* 2nd ed. Tilted Windmill Press, 2025.
- **FreeBSD Handbook.** *Firewalls (PF)* e *Advanced Networking*. https://docs.freebsd.org/en/books/handbook/
- **KELLEY, S.** Manual do dnsmasq. https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html
- Páginas de manual do FreeBSD: `pf.conf(5)`, `pfctl(8)`, `rc.conf(5)`, `dhclient(8)`, `nc(1)`.
- **COSTA, M. A. L.** *Conjunto de ensaios didáticos para a experimentação de fundamentos de redes de computadores.* Trabalho de Conclusão de Curso, Engenharia de Software, UnB. Práticas 05 (DHCP), 06 (NAT) e 08 (Firewall). https://markinlimac.github.io/monografia-redes/

---

<p align="center">
  <sub>Trabalho 02 da disciplina Fundamentos de Redes de Computadores</sub><br>
  <sub>Universidade de Brasília - FCTE - Prof. Tiago Alves</sub>
</p>
