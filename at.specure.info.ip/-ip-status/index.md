[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpStatus](./index.md)

# IpStatus

`enum class IpStatus`

Describes state of private and public Ip addresses

### Enum Values

| Name | Summary |
|---|---|
| [NO_INFO](-n-o_-i-n-f-o.md) | No information about Ip addresses |
| [NO_ADDRESS](-n-o_-a-d-d-r-e-s-s.md) | Neither public and private addresses not found |
| [ONLY_LOCAL](-o-n-l-y_-l-o-c-a-l.md) | Only private address is available |
| [NAT](-n-a-t.md) | Both private and public addresses are available using Address Translation |
| [NO_NAT](-n-o_-n-a-t.md) | Both private and public addresses are available without Address Translation |
| [NAT_IPV4_TO_IPV6](-n-a-t_-i-p-v4_-t-o_-i-p-v6.md) | Both private and public addresses are available with Address Translation IPv4 to IPv6 |
| [NAT_IPV6_TO_IPV4](-n-a-t_-i-p-v6_-t-o_-i-p-v4.md) | Both private and public addresses are available with Address Translation IPv6 to IPv4 |
