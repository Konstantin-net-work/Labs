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
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vlan 30 vni 10030
   vxlan vrf SUBS vni 10100
   vxlan vrf VRF-1 vni 10101
```
## На Leaf-2 так же добавлен VRF-2
   
## На leaf-1 и leaf-2 интерфейсы связанные с HOST-1 так же настроены в port-chanel
Leaf-1
```bash
interface Ethernet5
   description link-to-Host
   switchport mode trunk
   channel-group 1 mode active
```
Leaf-2
```bash
interface Ethernet5
   description link-to-Host-2
   switchport mode trunk
   channel-group 1 mode active
```
Так же на leaf-1 и leaf-2 настроен интерфейс po1 с идентичными параметрами  кроме параметра "веса" для "ручного" выбора DF устройства. (leaf-1 = 50, leaf-2 = 20) 
```bash
interface Port-Channel1
   description to-Host-PO
   switchport mode trunk
   !
   evpn ethernet-segment
      identifier 0000:0000:0000:0000:0001
      designated-forwarder election algorithm preference 20
      route-target import 00:00:00:00:00:01
   lacp system-id 1111.1111.1111
```

После настройки интерфейсов PC была проведена проверка связанности ping'ом.

| Устройство | Подсеть ПК     | IP-адрес ПК   | Имя ПК   | VLAN  |
|------------|----------------|---------------|----------|-------|
| Leaf-1     |192.168.168.0/24| 192.168.168.2 | PC-1-1   | VRF-1 |
| Leaf-2     |192.168.169.0/24| 192.168.169.2 | PC-2     | VRF-2 |
| Leaf-2     |192.168.169.0/24| 192.168.169.3 | PC-2-2   | VRF-2 |



## Проверка пингом с выключением интерфейсов

<img src="Sh+ping/Ping-from-host-1.png" alt="проверка 1" width="600">

## Скриншоты проверок на устройствах:

<img src="Sh+ping/leaf-2 sho mac-ip.png" alt="sho mac-ip" width="600">  <br>
<img src="Sh+ping/leaf-2-sho evpn instance.png" alt="sho evpn instance" width="600">  <br>
<img src="Sh+ping/Host-sh-po-ping.png" alt="Host-sh-po-ping" width="600">  <br>


