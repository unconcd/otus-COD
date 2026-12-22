# Домашнее задание (по занятию №5 "Построение Underlay сети (OSPF)")
# Underlay. OSPF
Цель:
настроить OSPF для Underlay сети.

## План ip адресации для лабораторной (Взят из Lab01)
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


**После настройки проверка установления соседства, добавления маршрутов и связности:**

- [Spine1](diag/Spine1.cfg)
- [Spine2](diag/Spine2.cfg)
- [Leaf1](diag/Leaf1.cfg)
- [Leaf2](diag/Leaf2.cfg)
- [Leaf3](diag/Leaf3.cfg)





