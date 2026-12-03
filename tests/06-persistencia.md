# Teste 06 - Persistência após reinício

Rede, encaminhamento, PF (NAT, isolamento e DNAT) e DHCP voltam sozinhos depois de reiniciar o roteador e o cliente, **sem nenhum comando manual**.

## Passos

1. Antes, no roteador, registrar o estado e confirmar que está tudo certo:
   ```sh
   sh scripts/status.sh            # deve terminar com "status: tudo OK"
   ```
2. Reiniciar o roteador (como root):
   ```sh
   shutdown -r now
   ```
   Em desenvolvimento, ligar o roteador **antes** do cliente (ver `docs/limitacoes.md`).
3. Depois do boot, sem digitar mais nada além dos comandos de conferência:
   ```sh
   ifconfig $WAN_IF; ifconfig $LAN_IF      # IPs da WAN e da LAN (10.20.0.1/16)
   netstat -rn -f inet | grep default      # rota padrão
   sysctl net.inet.ip.forwarding           # 1
   pfctl -si | head -2                     # Status: Enabled
   pfctl -sn                               # nat ... e rdr ... tag DNAT
   service dnsmasq status                  # running
   sh scripts/status.sh
   ```
4. Reiniciar o cliente reservado:
   ```sh
   shutdown -r now
   ```
   Depois do boot:
   ```sh
   ifconfig vtnet0                         # 10.20.0.10/16 por DHCP
   netstat -rn | grep default              # gateway 10.20.0.1
   ping -c 2 10.20.0.1
   ping -c 2 192.168.X.1                   # sai pelo NAT
   ```
5. Repetir, com o sistema já reiniciado, os testes 02 (NAT), 03 (isolamento) e 05 (DNAT). O servidor TCP do cliente **não** sobe sozinho: rodar `sh tests/tcp-server.sh 8080` de novo antes do teste 05.

## Esperado

| Onde | Evidência |
|---|---|
| roteador | `status.sh` igual ao de antes do reinício: `status: tudo OK` |
| `rc.conf` | `gateway_enable`, `pf_enable` e `dnsmasq_enable` em `YES` (`sysrc gateway_enable pf_enable dnsmasq_enable`) |
| cliente | recebe `10.20.0.10/16` e gateway `10.20.0.1` no boot, sem `dhclient` manual |
| testes 02, 03 e 05 | mesmos resultados de antes do reinício |

## Falhas comuns

- Cliente sem IP depois do boot: ligou antes do DHCP do roteador estar no ar. Rodar `service dhclient restart vtnet0` no cliente.
- `pfctl -si` mostra `Status: Disabled`: faltou `pf_enable="YES"` em `/etc/rc.conf` (o `02-setup-firewall.sh` grava essa linha).
- DNAT sem resposta depois do boot: o servidor TCP do cliente reservado não foi iniciado de novo.

Evidência do ensaio de 10/11/2026: `docs/evidencias/20261110-162724-fase3-pos-reboot/resumo-testes.txt`.
