# Домашнее задание по лекции "Построение сетей дата-центра"

<img width="887" height="418" alt="175958359-1d8ca2c3-3cbe-4c51-a0dc-2c64fbb1a4d6" src="https://github.com/user-attachments/assets/0cd1febe-7c2c-4cdc-9020-2e4ddd952c2c" />


Для указанной топологии необходимо настроить маршрутизацию eBGP для underlay сети DC.

Номера AS используйте из топологии. Адресацию стыковочных линков и импортируемых сетей выберите на свое усмотрение. \
!!! Важно, чтобы в сети были доступны по BGP 2 разных маршрута до каждой клиентской сети через разные spine. \
Количество подключенных конечных хостов можно не соблюдать, достаточно двух.

Отправьте полный список конфигураций: каждого leaf и spine маршрутизаторов.

Задание 2*
Настройте ECMP для балансировки трафика в Underlay сети по линкам до разных spine

Отправьте полный список конфигураций, где для соответствующей AF включена балансировка.

Правила приема домашнего задания \
В личном кабинете отправлены:

ссылка на документ (Google Doc) с выполненным заданием. В документе настроены права доступа “Просматривать могут все в Интернете, у кого есть ссылка”;
файл в формате .png или .jpg.

# Ответ:

# Spine 5

enable \
configure terminal \
hostname Spine5

! Настройка интерфейсов \
interface e0/0 \
 no switchport \
 ip address 10.0.5.1 255.255.255.252 \
 no shutdown \
interface e0/1 \
 no switchport \
 ip address 10.0.5.5 255.255.255.252 \
 no shutdown \
interface e0/2 \
 no switchport \
 ip address 10.0.5.9 255.255.255.252 \
 no shutdown \
interface e0/3 \
 no switchport \
 ip address 10.0.5.13 255.255.255.252 \
 no shutdown

! Настройка BGP \
router bgp 65000 \
 bgp router-id 5.5.5.5 \
 ! Соседство с Leaf-коммутаторами \
 neighbor 10.0.5.2 remote-as 65001 \
 neighbor 10.0.5.6 remote-as 65002 \
 neighbor 10.0.5.10 remote-as 65003 \
 neighbor 10.0.5.14 remote-as 65004
 ! Разрешаем ECMP для установки нескольких путей в таблицу маршрутизации \
 maximum-paths 4

 # Spine 6

 enable \
configure terminal \
hostname Spine6

! Настройка интерфейсов \
interface e0/0 \
 no switchport \
 ip address 10.0.6.1 255.255.255.252 \
 no shutdown \
interface e0/1 \
 no switchport \
 ip address 10.0.6.5 255.255.255.252 \
 no shutdown \
interface e0/2 \
 no switchport \
 ip address 10.0.6.9 255.255.255.252 \
 no shutdown \
interface e0/3 \
 no switchport \
 ip address 10.0.6.13 255.255.255.252 \
 no shutdown

! Настройка BGP \
router bgp 65000 \
 bgp router-id 6.6.6.6 \
 neighbor 10.0.6.2 remote-as 65001 \
 neighbor 10.0.6.6 remote-as 65002 \
 neighbor 10.0.6.10 remote-as 65003 \
 neighbor 10.0.6.14 remote-as 65004 \
 maximum-paths 4

 # Leaf1

 enable \
configure terminal \
hostname Leaf1

! Настройка интерфейсов \
interface e0/0 \
 no switchport \
 ip address 10.0.5.2 255.255.255.252 \
 no shutdown \
interface e0/1 \
 no switchport \
 ip address 10.0.6.2 255.255.255.252 \
 no shutdown \
interface Loopback0 \
 ip address 1.1.1.1 255.255.255.255 \
interface e0/2 \
 no switchport \
 ip address 192.168.1.1 255.255.255.0 \
 no shutdown

! Настройка BGP \
router bgp 65001 \
 bgp router-id 1.1.1.1 \
 ! Соседство с двумя Spine \
 neighbor 10.0.5.1 remote-as 65000 \
 neighbor 10.0.6.1 remote-as 65000 \
 ! Анонс клиентской сети и Loopback \
 network 192.168.1.0 mask 255.255.255.0 \
 network 1.1.1.1 mask 255.255.255.255 \
 maximum-paths 4

 # Leaf2 

 enable \
configure terminal \
hostname Leaf2

interface e0/0 \
 no switchport \
 ip address 10.0.5.6 255.255.255.252 \
 no shutdown \
interface e0/1 \
 no switchport
 ip address 10.0.6.6 255.255.255.252 \
 no shutdown \
interface Loopback0 \
 ip address 2.2.2.2 255.255.255.255 \
interface e0/2 \
 no switchport \
 ip address 192.168.2.1 255.255.255.0 \
 no shutdown

router bgp 65002 \
 bgp router-id 2.2.2.2 \
 neighbor 10.0.5.5 remote-as 65000 \
 neighbor 10.0.6.5 remote-as 65000 \
 network 192.168.2.0 mask 255.255.255.0 \
 network 2.2.2.2 mask 255.255.255.255 \
 maximum-paths 4

  # Leaf3

  enable \
configure terminal \
hostname Leaf3

interface e0/0 \
 no switchport \
 ip address 10.0.5.10 255.255.255.252 \
 no shutdown \
interface e0/1 \
 no switchport \
 ip address 10.0.6.10 255.255.255.252 \
 no shutdown \
interface Loopback0 \
 ip address 3.3.3.3 255.255.255.255 \
interface e0/2 \
 no switchport \
 ip address 192.168.3.1 255.255.255.0 \
 no shutdown

router bgp 65003 \
 bgp router-id 3.3.3.3 \
 neighbor 10.0.5.9 remote-as 65000 \
 neighbor 10.0.6.9 remote-as 65000 \
 network 192.168.3.0 mask 255.255.255.0 \
 network 3.3.3.3 mask 255.255.255.255 \
 maximum-paths 4

 # Leaf4

 enable \
configure terminal \
hostname Leaf4

interface e0/1 \
 no switchport \
 ip address 10.0.5.14 255.255.255.252 \
 no shutdown \
interface e0/0 \
 no switchport \
 ip address 10.0.6.14 255.255.255.252 \
 no shutdown \
interface Loopback0 \
 ip address 4.4.4.4 255.255.255.255 \
interface e0/2 \
 no switchport \
 ip address 192.168.4.1 255.255.255.0 \
 no shutdown

router bgp 65004 \
 bgp router-id 4.4.4.4 \
 neighbor 10.0.5.13 remote-as 65000 \
 neighbor 10.0.6.13 remote-as 65000 \
 network 192.168.4.0 mask 255.255.255.0 \
 network 4.4.4.4 mask 255.255.255.255 \
 maximum-paths 4

# Команды для проверки конфигурации

show ip bgp \
show ip route bgp

# ECMP настроен командой maximum-paths 4
