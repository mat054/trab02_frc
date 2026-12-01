# Teste 02 — NAT (tradução de endereços)

Prova que o tráfego da LAN sai pela WAN com o IP do roteador.

## Passos

1. No roteador, capturar nas duas interfaces (dois terminais):
   ```sh
   tcpdump -ni $LAN_IF 'port 53 or port 443'
   tcpdump -ni $WAN_IF 'port 53 or port 443'
   ```
2. No cliente LAN, gerar tráfego (ping para fora é bloqueado de propósito, Teste 06):
   ```sh
   host www.unb.br                                  # UDP 53 para o DNS 192.168.X.1
   fetch -o /dev/null https://www.freebsd.org/      # TCP 443
   ```
3. No roteador, listar regras e estados do NAT:
   ```sh
   pfctl -sn
   pfctl -ss | grep 10.20.0.
   ```

## Esperado

| Onde | Evidência |
|---|---|
| `tcpdump` na LAN | `10.20.0.10.porta > 192.168.X.1.53` (origem do cliente) |
| `tcpdump` na WAN | `192.168.X.Y.porta > 192.168.X.1.53` (IP WAN do roteador), nunca `10.20.0.x` |
| `pfctl -ss` | estado `10.20.0.x:porta (192.168.X.Y:porta) -> destino` |
| cliente | `host` resolve e `fetch` baixa |

## Falha

Se a WAN mostrar origem `10.20.0.x`, a regra `nat on $WAN_IF` não casou; conferir `pfctl -sn` e `pfctl -nf /etc/pf.conf`.
