# Teste 06 — Ping não sai do segmento

O roteador não encaminha ICMP *echo request* (ping) da LAN para fora de `10.20.0.0/16`. Dentro da LAN o ping funciona, e o tráfego TCP/UDP continua saindo pelo NAT.

Regra: `block in quick on $LAN_IF inet proto icmp from $LAN_CIDR to ! $LAN_CIDR icmp-type echoreq` (`config/pf.conf.template`).

## Passos

1. No roteador, capturar nas duas interfaces (dois terminais):
   ```sh
   tcpdump -ni $LAN_IF icmp
   tcpdump -ni $WAN_IF icmp
   ```
2. No cliente LAN:

| Comando | Esperado |
|---|---|
| `ping -c 3 10.20.0.1` | 3 respostas: ping dentro do segmento é permitido |
| `ping -c 3 192.168.X.1` | 100% de perda |
| `ping -c 3 192.168.X.Y` | 100% de perda: o IP WAN do roteador também está fora do segmento |
| `host www.unb.br` | resolve: UDP continua saindo pelo NAT |
| `fetch -o /dev/null https://www.freebsd.org/` | download OK: TCP continua saindo pelo NAT |

3. No roteador, conferir a regra e o contador:
   ```sh
   pfctl -vsr | grep -A2 'proto icmp from 10.20.0.0/16'
   ```

## Esperado

| Onde | Evidência |
|---|---|
| `tcpdump` na LAN | `10.20.0.10 > 192.168.X.1: ICMP echo request`, sem *reply* |
| `tcpdump` na WAN | nada: o pedido não foi encaminhado |
| `pfctl -vsr` | contador `Packets` da regra cresce a cada ping bloqueado |

## Falha

Se o ping para `192.168.X.1` responder, a regra não foi carregada: conferir `pfctl -sr | grep icmp` e reaplicar `scripts/02-setup-firewall.sh`.
