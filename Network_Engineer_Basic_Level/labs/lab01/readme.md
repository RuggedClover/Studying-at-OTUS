# Лабораторная работа. Просмотр таблицы MAC-адресов коммутатора

##### Топология

![](topology.png)

##### Таблица адресации

| Устройство | Интерфейс | IP-адрес     | Маска подсети |
| ---------- | --------- | ------------ | ------------- |
| S1         | VLAN 1    | 192.168.1.11 | 255.255.255.0 |
| S2         | VLAN 1    | 192.168.1.12 | 255.255.255.0 |
| PC-A       | NIC       | 192.168.1.1  | 255.255.255.0 |
| PC-B       | NIC       | 192.168.1.2  | 255.255.255.0 |

##### Задачи
- Часть 1. Создание и настройка сети
- Часть 2. Изучение таблицы МАС-адресов коммутатора


### Решение

#### Часть 1. Создание и настройка сети

##### Шаг 1.  Подключите сеть в соответствии с топологией.

Подключил сетевые устройства согласно топологии.

![](my_topology.png)

##### Шаг 2.  Настройте узлы ПК.

Настроил сетевые интерфейсы ПК

PCA

![](PCA_net_settings.png)

PCB

![](PCB_net_settings.png)

##### Шаг 3. Выполните инициализацию и перезагрузку коммутаторов.

Во flash памяти нет файлов config.text и vlan.dat, что говорит о том, что коммутаторы не имеют каких-либо сохраненных настроек.

S1
```
S1>enable 
S1#show flas
S1#show flash: 
Directory of flash:/

    1  -rw-     4670455           <no date>  2960-lanbasek9-mz.150-2.SE4.bin

64016384 bytes total (59345929 bytes free)
S1#reload
```

S2
```
S2>enable 
S2#show flash: 
Directory of flash:/

    1  -rw-     4670455           <no date>  2960-lanbasek9-mz.150-2.SE4.bin

64016384 bytes total (59345929 bytes free)
S2#reload
```

##### Шаг 4. Настройте базовые параметры каждого коммутатора.


**a. Настраиваю имена устройств в соответствии с топологией.**

S1
```
S1#enable 
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#hostname S1
```

S2
```
S2#enable 
S2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#hostname S2
```

**b. Настраиваю IP-адреса, как указано в таблице адресации.**

S1
```
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.1.11 255.255.255.0
S1(config-if)#no shutdown 

S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S1(config-if)#
```

S2
```

S2(config)#interface vlan 1
S2(config-if)#ip address 192.168.1.12 255.255.255.0
S2(config-if)#no shutdown 

S2(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S2(config-if)#
```

c. Назначаю "cisco" в качестве паролей консоли и VTY.

S1
```
S1(config)#service password-encryption 
S1(config)#line vty 0 15
S1(config-line)#password cisco
S1(config-line)#login

```

S2
```
S2(config)#service password-encryption 
S2(config)#line vty 0 15
S2(config-line)#password cisco
S2(config-line)#login

```


d. Назначаю "class" в качестве пароля доступа к привилегированному режиму EXEC.

S1
```
S1(config)#enable secret class
S1(config)#

```

S2
```
S2(config)#enable secret class
S2(config)#

```


#### Часть 2. Изучение таблицы МАС-адресов коммутатора

##### Шаг 1. Запишите МАС-адреса сетевых устройств.

a. Открываю командную строку на PC-A и PC-B и ввожу команду ipconfig /all.

PC-A
```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 00D0.D32C.905E
   Link-local IPv6 Address.........: FE80::2D0:D3FF:FE2C:905E
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.1
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-62-0D-AD-E8-00-D0-D3-2C-90-5E
   DNS Servers.....................: ::
                                     0.0.0.0

Bluetooth Connection:

   Connection-specific DNS Suffix..: 
   Physical Address................: 0060.4703.6B0C
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-62-0D-AD-E8-00-D0-D3-2C-90-5E
   DNS Servers.....................: ::
                                     0.0.0.0


C:\>
```

PC-B
```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 0004.9A81.1967
   Link-local IPv6 Address.........: FE80::204:9AFF:FE81:1967
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.2
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-61-6E-9D-06-00-04-9A-81-19-67
   DNS Servers.....................: ::
                                     0.0.0.0

Bluetooth Connection:

   Connection-specific DNS Suffix..: 
   Physical Address................: 0002.1780.7A4B
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-61-6E-9D-06-00-04-9A-81-19-67
   DNS Servers.....................: ::
                                     0.0.0.0


C:\>
```

MAC-адрес компьютера PC-A: **00D0.D32C.905E**

MAC-адрес компьютера PC-B: **0004.9A81.1967**

b. Подключаюсь к коммутаторам S1 и S2 через консоль и ввожу команду show interface F0/1 на каждом коммутаторе.

S1
```
S1#show interfaces f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 0001.6435.8701 (bia 0001.6435.8701)
 BW 100000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 00:04:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
     0 output errors, 0 collisions, 10 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier
     0 output buffer failures, 0 output buffers swapped out

S1#

```

S2
```
S2#show interfaces f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 000c.cf5b.9301 (bia 000c.cf5b.9301)
 BW 100000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 00:04:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
     0 output errors, 0 collisions, 10 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier
     0 output buffer failures, 0 output buffers swapped out

S2#

```


МАС-адрес коммутатора S1 на интерфейсе Fast Ethernet 0/1: **0001.6435.8701**

МАС-адрес коммутатора S2 на интерфейсе Fast Ethernet 0/1: **000c.cf5b.9301** 


##### Шаг 2. Просмотрите таблицу МАС-адресов коммутатора.

a. Подключаюсь к коммутатору S2 через консоль и вхожу в привилегированный режим EXEC.

S2
```
S2>en
Password: 
S2#
```

b. В привилегированном режиме EXEC ввожу команду show mac address-table и нажимаю клавишу ввода.
```
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.6435.8701    DYNAMIC     Fa0/1
S2#
```

---

*Вопрос: Записаны ли в таблице МАС-адресов какие-либо МАС-адреса?*

Ответ: В таблице есть mac адрес коммутатора S1 **0001.6435.8701** 

---
*Вопрос: Какие МАС-адреса записаны в таблице? С какими портами коммутатора они сопоставлены и каким устройствам принадлежат? Игнорируйте МАС-адреса, сопоставленные с центральным процессором*

Ответ: На данный момент коммутатор знает только mac адрес соседнего коммутатора S1 и этот mac адрес изучен через интерфейс Fa0/1.

---
*Вопрос: Если вы не записали МАС-адреса сетевых устройств в шаге 1, как можно определить, каким устройствам принадлежат МАС-адреса, используя только выходные данные команды show mac address-table? Работает ли это решение в любой ситуации?*

Ответ: Можно сопоставить mac адрес с подключенным устройством по номеру порта. Этот способ не универсальный, так как к порту может быть подключено не конечное устройство, а коммутатор с множеством устройств.

---

##### Шаг 3. Очистите таблицу МАС-адресов коммутатора S2 и снова отобразите таблицу МАС-адресов.


a. В привилегированном режиме EXEC ввожу команду clear mac address-table dynamic и нажимаю клавишу Enter.
```
S2#

S2#clear mac address-table dynamic

S2#
```

b. Снова быстро ввожу команду show mac address-table.

```
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.6435.8701    DYNAMIC     Fa0/1
S2#
```

---
*Вопрос: Указаны ли в таблице МАС-адресов адреса для VLAN 1? Указаны ли другие МАС-адреса?*

Ответ: Новых mac адресов не появилось в таблице

---

*Вопрос: Через 10 секунд введите команду show mac address-table и нажмите клавишу ввода. Появились ли в таблице МАС-адресов новые адреса?*

Ответ: Без изменений. В таблице по прежнему только один mac адрес

---

##### Шаг 4. С компьютера PC-B отправьте эхо-запросы устройствам в сети и просмотрите таблицу МАС-адресов коммутатора.

a. На компьютере PC-B открываю командную строку и ввожу команду arp -a.
```
C:\>arp -a
No ARP Entries Found
C:\>
```

---
*Вопрос: Не считая адресов многоадресной и широковещательной рассылки, сколько пар IP- и МАС-адресов устройств было получено через протокол ARP?*

Ответ: Пока не получено ни одного адреса. Таблица пуста.

---

b. Из командной строки PC-B отправл. эхо-запросы на компьютер PC-A, а также коммутаторы S1 и S2.

```
C:\>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:

Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.11

Pinging 192.168.1.11 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.12

Pinging 192.168.1.12 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.12:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>
```

---
*Вопрос: От всех ли устройств получены ответы? Если нет, проверьте кабели и IP-конфигурации.*

Ответ: Да, от всех устройств был получен ответ.

---

c. Подключившись через консоль к коммутатору S2, ввожу команду show mac address-table.

```
S2>
S2>en
Password: 
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.6435.8701    DYNAMIC     Fa0/1
   1    0004.9a81.1967    DYNAMIC     Fa0/18
   1    00d0.58c3.3e14    DYNAMIC     Fa0/1
   1    00d0.d32c.905e    DYNAMIC     Fa0/1
S2#

```

---
*Вопрос: Добавил ли коммутатор в таблицу МАС-адресов дополнительные МАС-адреса? Если да, то какие адреса и устройства?*

Ответ: В таблицу mac адресов были добавлены адреса PC-A, PC-B, а также mac адрес vlan 1 коммутатора S1

---
*Вопрос: На компьютере PC-B откройте командную строку и еще раз введите команду arp -a.*
 Появились ли в ARP-кэше компьютера PC-B дополнительные записи для всех сетевых устройств, которым были отправлены эхо-запросы?

Ответ: В кэше появились адреса коммутаторов S1, S2 и ПК PC-a

```
C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.1.1           00d0.d32c.905e        dynamic
  192.168.1.11          00d0.58c3.3e14        dynamic
  192.168.1.12          00e0.a3dd.218c        dynamic

C:\>
```
---
*Вопрос: В сетях Ethernet данные передаются на устройства по соответствующим МАС-адресам. Для этого коммутаторы и компьютеры динамически создают ARP-кэш и таблицы МАС-адресов. Если компьютеров в сети немного, эта процедура выглядит достаточно простой. Какие сложности могут возникнуть в крупных сетях?*

Ответ: В больших сетях много узлов и таблица ARP-кэша может существенно вырасти. Теоретически, может привести к переполнению оперативной памяти сетевых устройств или долгому поиску по таблице при пересылке кадров. Также с увеличением устройств в сети, увеличивается количество широковещательного трафика.

---
