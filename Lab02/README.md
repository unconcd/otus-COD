# Домашнее задание (по занятию №5 "Построение Underlay сети (OSPF)")
# Underlay. OSPF
Цель:
настроить OSPF для Underlay сети.

## План ip адресации для лабораторной (Взят из [Lab01](../Lab01/README.md))
![MY_topol](images/my_topology_ip.jpg)

**router-id (Lo0) Spine/Leaf для OSPF**
| Назначение       | Подсеть       |
|------------------|---------------|
| Spine1 Lo0       | 10.0.0.1/32   |
| Spine2 Lo0       | 10.0.0.2/32   |
| Leaf1 Lo0        | 10.0.2.1/32   |
| Leaf2 Lo0        | 10.0.2.2/32   |
| Leaf3 Lo0        | 10.0.2.3/32   |

area для данной лабораторной была взята 0 (0.0.0.0)  
интерфейсы между Spine и Leaf были переведены в режим point-to-point



Конфиги с коммутаторов после настройки ospf согласно схеме:
- [Spine1](configs/Spine1.cfg)
- [Spine2](configs/Spine2.cfg)
- [Leaf1](configs/Leaf1.cfg)
- [Leaf2](configs/Leaf2.cfg)
- [Leaf3](configs/Leaf3.cfg)


**После настройки проверяем установление соседства, добавление маршрутов и связности:**

- [Spine1](diag/Spine1.txt)
- [Spine2](diag/Spine2.txt)
- [Leaf1](diag/Leaf1.txt)
- [Leaf2](diag/Leaf2.txt)
- [Leaf3](diag/Leaf3.txt)



<br>

---

<br>

**Просто дополнительно, в задании этого нет**  
**Настройка BFD**

На всех нодах: 
```text
router ospf 1  
   bfd default
```
При выставлении в линке Spine1-Leaf1 Loss 100%
![MY_topol](images/Link_Loss_100.jpg)

До установки лоса:  
```text
Spine1#sh ip ospf neighbor   
Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface  
10.0.2.2        1        default  1   FULL                   00:00:33    10.1.1.3        Ethernet2  
10.0.2.3        1        default  1   FULL                   00:00:33    10.1.1.5        Ethernet3  
10.0.2.1        1        default  1   FULL                   00:00:36    10.1.1.1        Ethernet1  
```
После установки и срабатывания BFD:  
```text
Spine1#show ip ospf neighbor  
Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface  
10.0.2.2        1        default  1   FULL                   00:00:31    10.1.1.3        Ethernet2  
10.0.2.3        1        default  1   FULL                   00:00:31    10.1.1.5        Ethernet3  
```
При этом связность осталась, пинги проходят, маршруты перестроены и связь с Leaf1 теперь идет через другие лифы и Spine2  
Было:
```text
 O        10.0.0.2/32 [110/30]  
           via 10.1.1.1, Ethernet1  
           via 10.1.1.3, Ethernet2  
           via 10.1.1.5, Ethernet3  
 O        10.0.2.1/32 [110/20]  
           via 10.1.1.1, Ethernet1  
 O        10.0.2.2/32 [110/20]  
           via 10.1.1.3, Ethernet2  
 O        10.0.2.3/32 [110/20]  
           via 10.1.1.5, Ethernet3  
 O        10.1.2.0/31 [110/20]  
           via 10.1.1.1, Ethernet1  
 O        10.1.2.2/31 [110/20]  
           via 10.1.1.3, Ethernet2  
 O        10.1.2.4/31 [110/20]  
           via 10.1.1.5, Ethernet3    
```
Стало:  
```text
 O        10.0.0.2/32 [110/30]  
           via 10.1.1.3, Ethernet2  
           via 10.1.1.5, Ethernet3  
 O        10.0.2.1/32 [110/40]  
           via 10.1.1.3, Ethernet2  
           via 10.1.1.5, Ethernet3  
 O        10.0.2.2/32 [110/20]  
           via 10.1.1.3, Ethernet2  
 O        10.0.2.3/32 [110/20]  
           via 10.1.1.5, Ethernet3  
 O        10.1.2.0/31 [110/30]  
           via 10.1.1.3, Ethernet2  
           via 10.1.1.5, Ethernet3  
 O        10.1.2.2/31 [110/20]  
           via 10.1.1.3, Ethernet2  
 O        10.1.2.4/31 [110/20]  
           via 10.1.1.5, Ethernet3  
```

