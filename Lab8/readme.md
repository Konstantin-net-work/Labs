# Домашняя работа №8
## VxLAN. Routing.

**Цель:**  
реализовать передачу суммарных префиксов через EVPN route-type 5.
### План работ:
1. Разместите двух "клиентов" в разных VRF в рамках одной фабрики.
2. Настроите маршрутизацию между клиентами через внешнее устройство (граничный роутер\фаерволл\etc)

<div align="center">
  <img src="Схема.png" alt="Схема CLOS" width="600">
  <br>
  <i>Рис. 1. Топология сети</i>
</div>

<br>

### Таблица адресации

<img src="../Lab1/2.webp" alt="Адресное пространство" width="600">
<br>

| Устройство | Адрес Loopback |
|------------|----------------|
| Spine-1    | 10.1.1.1       |
| Spine-2    | 10.1.1.2       |
| Leaf-1     | 10.1.2.1       |
| Leaf-2     | 10.1.2.2       |
| Leaf-3     | 10.1.2.3       |

| Устройство | AS     |
|------------|--------|
| Spine-1    | 65110  |
| Spine-2    | 65110  |
| Leaf-1     | 65121  |
| Leaf-2     | 65122  |
| Leaf-3     | 65123  |
| "NGFW"     | 65200  |

## На Leaf-1 добавлен VRF-1 а так же настроено VPN
```bash
vrf instance VRF-1
```
```bash
interface Vlan30
   vrf VRF-1
   ip address 192.168.168.1/24
```
```bash
vrf VRF-1
      rd 10.1.2.1:10101
      route-target import evpn 10101:10101
      route-target export evpn 10101:10101
      redistribute connected
```
Добавлен vni для VRF-1
```bash
interface Vxlan1
      vxlan vrf VRF-2 vni 10102
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vlan 30 vni 10030
   vxlan vrf SUBS vni 10100
   vxlan vrf VRF-1 vni 10101
```
## На Leaf-2 так же добавлен VRF-2
```bash
vrf instance VRF-2
```
```bash
interface Vlan40
   vrf VRF-2
   ip address 192.168.169.1/24
```
```bash
interface Vxlan1
      vxlan vrf VRF-2 vni 10102
```
```bash
   vrf VRF-2
      rd 10.1.2.2:10102
      route-target import evpn 10102:10102
      route-target export evpn 10102:10102
      redistribute connected
```  
## На leaf-3 добавлены оба VRF а так же настроена BGP связанность с коммутатором "NGFW"

```bash
vrf instance VRF-1
!
vrf instance VRF-2
```
```bash
   vrf VRF-1
      rd 10.1.2.3:10101
      route-target import evpn 10101:10101
      route-target export evpn 10101:10101
      neighbor 10.1.3.1 remote-as 65200
      neighbor 10.1.3.1 description VRF-1
      no neighbor 10.1.3.1 allowas-in
   !
   vrf VRF-2
      rd 10.1.2.3:10102
      route-target import evpn 10102:10102
      route-target export evpn 10102:10102
      neighbor 10.1.3.3 remote-as 65200
      neighbor 10.1.3.3 description VRF-2
      no neighbor 10.1.3.3 allowas-in
```
```bash
interface Vxlan1
   vxlan vrf VRF-1 vni 10101
   vxlan vrf VRF-2 vni 10102
```
## "NGFW"

```bash
router bgp 65200
   router-id 10.1.3.1
   neighbor 10.1.3.0 remote-as 65123
   neighbor 10.1.3.0 as-path remote-as replace out
   neighbor 10.1.3.0 description VRF-1
   neighbor 10.1.3.2 remote-as 65123
   neighbor 10.1.3.2 as-path remote-as replace out
   neighbor 10.1.3.2 description VRF-2
   network 192.168.168.0/24
   network 192.168.169.0/24
   aggregate-address 192.168.168.0/23 summary-only
```
```bash
interface Ethernet1
   description to-VRF-1
   no switchport
   ip address 10.1.3.1/31
!
interface Ethernet2
   description to-VRF-2
   no switchport
   ip address 10.1.3.3/31
```
## Так же на Spine-коммутаторах добавлена команда neighbor LEAFS-LO allowas-in 1 - разрешающая в маршруте свою AS в одном экземпляре
```bash
router bgp 65110
    neighbor LEAFS-LO allowas-in 1
```

### Проверка

После настройки интерфейсов PC была проведена проверка связанности ping'ом.

| Устройство | Подсеть ПК     | IP-адрес ПК   | Имя ПК   | VLAN  |
|------------|----------------|---------------|----------|-------|
| Leaf-1     |192.168.168.0/24| 192.168.168.2 | PC-1-1   | VRF-1 |
| Leaf-2     |192.168.169.0/24| 192.168.169.2 | PC-2     | VRF-2 |
| Leaf-2     |192.168.169.0/24| 192.168.169.3 | PC-2-2   | VRF-2 |



## Проверка пингом

<img src="tests/PC-3-ping-trace.png" alt="проверка 1" width="600">

## "причина" добавления команды на Spine-коммутаторах
<img src="tests/Spine-1-sh-bgp-evpn.png" alt="Spine-1-sh-bgp-evpn" width="600">  <br>
## Вывод маршрутов на Leaf-3
<img src="tests/Leaf-3-sh-route.png" alt="sho evpn instance" width="600">  <br>
## Вывад команды "sh ip bgp" на коммутаторе "NGFW"
<img src="tests/NGFW-sh-ip-bgp.png" alt="Host-sh-po-ping" width="600">  <br>


