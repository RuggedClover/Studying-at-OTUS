# Лабораторная  работа. Базовая настройка коммутатора

##### Топология
![[топология .png]]

##### Таблица адресации

| Устройство | Интерфейс | IP-адрес / префикс |
| ---------- | --------- | ------------------ |
| S1         | VLAN 1    | 192.168.1.2 /24    |
| PC-A       | NIC       | 192.168.1.10 /24   |

##### Задачи
- **Часть 1.** Проверка конфигурации коммутатора по умолчанию
- **Часть 2**. Создание сети и настройка основных параметров устройства
	- Настройте базовые параметры коммутатора.
	- Настройте IP-адрес для ПК.
- **Часть 3**. Проверка сетевых подключений
	- Отобразите конфигурацию устройства.
	- Протестируйте сквозное соединение, отправив эхо-запрос.
	- Протестируйте возможности удаленного управления с помощью Telnet.

### Решение

#### **Часть 1.** Создание сети и проверка настроек коммутатора по умолчанию


##### Шаг 1. Создайте сеть согласно топологии.

Создал сеть согласно топологии
![[топология сети.png]]

##### Шаг 2. Проверьте настройки коммутатора по умолчанию.

Проверяю текущую конфигурацию
```
Switch>enable 
Switch#show running-config 
```

Проверяю что отсутствует сохранённая конфигурация и файл vlan.dat
```
Switch#show flash:
Directory of flash:/

1 -rw- 4670455 <no date> 2960-lanbasek9-mz.150-2.SE4.bin

64016384 bytes total (59345929 bytes free)
```

---

*Вопрос: Сколько интерфейсов FastEthernet имеется на коммутаторе 2960?*

**Ответ: 24 интерфейса**

---

*Вопрос: Сколько интерфейсов Gigabit Ethernet имеется на коммутаторе 2960?*

**Ответ: 2 интерфейса**

---

*Вопрос: Каков диапазон значений, отображаемых в vty-линиях?*

**Ответ: Диапазон значений от 0 до 15 (всего 16)**

---

*Вопрос: Изучите файл загрузочной конфигурации (startup configuration), который содержится в энергонезависимом ОЗУ (NVRAM).*

*Почему появляется это сообщение?*

**Ответ: Сообщение появляется так как текущая конфигурация не сохранена в энергонезависимую память и показывать нечего.**
```
Switch#show startup-config 
startup-config is not present
```

---

*Вопрос: Изучите характеристики SVI для VLAN 1.*
*Назначен ли IP-адрес сети VLAN 1?*
*Данный интерфейс включен?*

**Ответ: По умолчанию создан SVI для VLAN 1, но он не имеет ip адреса и выключен.**
```
interface Vlan1
no ip address
shutdown
```


---

*Вопрос:  Изучите IP-свойства интерфейса SVI сети VLAN 1.*
*Какие выходные данные вы видите?*

**Ответ:  В конфигурации интерфейса SVI для VLAN 1 отсутствует ip адрес и сам интерфейс выключен. Следовательно, не может быть использован для подключения.**

---

*Вопрос: Подсоедините кабель Ethernet компьютера PC-A к порту 6 на коммутаторе и изучите IP-свойства интерфейса SVI сети VLAN 1. Дождитесь согласования параметров скорости и дуплекса между коммутатором и ПК.*

*Какие выходные данные вы видите?*

**Ответ: Подключил Ethernet кабель к интерфейсу FastEthernet0/1 на свитче и ПК**
**![[подключение Ethernet.png]]**

**На свитче появилось сообщение об изменении состояния интерфейса FastEthernet0/1. Оно означает что интерфейс "поднялся" и есть связь с другим устройством.**
```
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up
```


---


*Вопрос: Изучите сведения о версии ОС Cisco IOS на коммутаторе.*

*Под управлением какой версии ОС Cisco IOS работает коммутатор?*
*Как называется файл образа системы?*

**Ответ:** 
**Коммутатор работает под управлением IOS 15.0(2)SE4**
**Файл образа системы называется c2960-lanbasek9-mz.150-2.SE4.bin**
```
Switch#show version

Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
****
System image file is "flash:c2960-lanbasek9-mz.150-2.SE4.bin"
****
```


---

*Вопрос: Изучите свойства по умолчанию интерфейса FastEthernet, который используется компьютером PC-A.*
*Switch# show interface f0/6* 

*Интерфейс включен или выключен?*
*Что нужно сделать, чтобы включить интерфейс?*

**Ответ:** 
**В конфигурации по умолчанию интерфейс включен** 
**Для включения интерфейса необходимо выполнить команду no shutdown**
```
Switch#
Switch#configure terminal 
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#no shutdown 
```

---

*Вопрос: Изучите флеш-память.*
*Выполните одну из следующих команд, чтобы изучить содержимое флеш-каталога.*
*Switch# show flash* 
*Switch# dir flash:* 
*В конце имени файла указано расширение, например .bin. Каталоги не имеют расширения файла.*

*Какое имя присвоено образу Cisco IOS?*

**Ответ: Образу присвоено имя 2960-lanbasek9-mz.150-2.SE4.bin**
```
Switch#show flash:

Directory of flash:/
 

1 -rw- 4670455 <no date> 2960-lanbasek9-mz.150-2.SE4.bin


64016384 bytes total (59345929 bytes free
```

---


#### **Часть 2.** Настройка базовых параметров сетевых устройств

##### Шаг 1. Настройте базовые параметры коммутатора.

Ввожу базовые параметры конфигурации
```
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#no ip domain-lookup
Switch(config)#hostname S1
S1(config)#service password-encryption
S1(config)#enable secret class
S1(config)#banner motd #
Enter TEXT message.  End with the character '#'.
Unauthorized access is strictly prohibited. #

```

Назначаю IP-адрес интерфейсу SVI на коммутаторе
```
S1#conf t
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.1.2 255.255.255.0
S1(config-if)#no sh

S1(config-if)#

%LINK-3-UPDOWN: Interface Vlan1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up
```

Ограничиваю доступ к консоли паролем и включаю более удобный вывод системных сообщений.
```
S1(config)#line console 0
S1(config-line)#logging synchronous
S1(config-line)#password cisco
S1(config-line)#login
```

Настраиваю каналы  виртуального соединения для удаленного управления, чтобы коммутатор разрешил доступ через Telnet
```
S1#conf t
S1(config)#line vty 0 15
S1(config-line)#password cisco
S1(config-line)#transport input telnet
S1(config-line)#login
```
Команда login указывает коммутатору о необходимости запрашивать пароль при входе через vty линии.

##### Шаг 2. Настройте IP-адрес на компьютере PC-A.

Настроил компьютеру ip адрес в соответствии с таблицей адресации.
![[настройка ПК.png]]


#### **Часть 3.** Проверка сетевых подключений

##### Шаг 1. Отобразите конфигурацию коммутатора

Проверяю конфигурацию коммутатора
```
S1#show running-config 
Building configuration...

Current configuration : 1366 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname S1
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
no ip domain-lookup
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
!
banner motd ^C
Unauthorized access is strictly prohibited

^C
!
!
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 password 7 0822455D0A16
 login
 transport input telnet
!
!
!
!
end

```


##### Шаг 2. Протестируйте сквозное соединение, отправив эхо-запрос.

Проверяю связь с адресом PC-A
```
Cisco Packet Tracer PC Command Line 1.0
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=7ms TTL=128
Reply from 192.168.1.10: bytes=32 time=3ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time=4ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 7ms, Average = 3ms

C:\>
```

Проверяю связь с интерфейсом SVI коммутатора S1
```
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>
```

##### Шаг 3. Проверьте удаленное управление коммутатором S1.

Проверяю удаленно подключение к коммутатору через telnet и сохраняю конфигурацию.

```
C:\>telnet 192.168.1.2
Trying 192.168.1.2 ...Open
Unauthorized access is strictly prohibited


User Access Verification

Password: 
S1>en
Password: 
S1#copy running-config startup-config 
Destination filename [startup-config]? 
Building configuration...
[OK]
S1#
```


#### Вопросы для повторения

---
*Вопрос: Зачем необходимо настраивать пароль VTY для коммутатора?*

**Ответ: Пароль необходимо настраивать для ограничения доступа к коммутатору и предотвращения взлома.**

---

*Вопрос: Что нужно сделать, чтобы пароли не отправлялись в незашифрованном виде?*

Ответ: Использовать SSH вместо Telnet, поскольку SSH шифрует данные, передаваемые между устройствами, в отличие от Telnet.

---
