[PRACTICE-CHECKLIST.md](https://github.com/user-attachments/files/36692871/PRACTICE-CHECKLIST.md)
# Демо 2027 — пошаговый чек-лист для тренировки

Учебный конспект по гайду «Гайд Демо 2027 [ver.1.0.3 Build 4]».
Стенд PNETLab, все машины на Debian 13. Команды выполняются от `root`.

Как забрать чек-лист на учебную ВМ:

```bash
apt update && apt install -y git
git clone https://github.com/vv1NTAGE/demo-2027-guide.git ~/demo-2027-guide
less ~/demo-2027-guide/PRACTICE-CHECKLIST.md
```

## Карта адресов и имён

| Устройство | Интерфейс | IP-адрес | Шлюз |
|---|---|---|---|
| ISP | ens3 | DHCP (NAT/Интернет) | выдан провайдером |
| ISP | ens4 | 172.16.1.1/28 | - |
| ISP | ens5 | 172.16.2.1/28 | - |
| HQ-RTR | ens3 | 172.16.1.2/28 | 172.16.1.1 |
| HQ-RTR | ens4 / vlan100 | 192.168.100.1/27 | - |
| HQ-RTR | ens5 / vlan200 | 192.168.200.1/28 | - |
| HQ-RTR | ens6 / vlan999 | 192.168.99.1/29 | - |
| HQ-SRV | ens3 | 192.168.100.2/27 | 192.168.100.1 |
| HQ-CLI | ens3 | DHCP, закреплён 192.168.200.5/28 | 192.168.200.1 |
| BR-RTR | ens3 | 172.16.2.2/28 | 172.16.2.1 |
| BR-RTR | ens4 | 172.16.10.1/30 | - |
| BR-FW | ens3 | 172.16.10.2/30 | 172.16.10.1 |
| BR-FW | ens4 | 172.16.20.1/28 | - |
| BR-SRV | ens3 | 172.16.20.2/28 | 172.16.20.1 |
| GRE HQ-RTR | gre0 | 10.10.10.1/30 | - |
| GRE BR-RTR | gre0 | 10.10.10.2/30 | - |

Доменные имена: `isp.au-team.irpo`, `hq-rtr.au-team.irpo`, `hq-srv.au-team.irpo`,
`hq-cli.au-team.irpo`, `br-rtr.au-team.irpo`, `br-fw.au-team.irpo`, `br-srv.au-team.irpo`.

Пароли из гайда: root — `Test123`; sshuser, net_admin — `P@ssw0rd`;
Administrator Samba — `P@ssw0rd`; WEB — `P@ssw0rd`;
БД web — `P@ssw0rd`; irpoadmin — `P@ssw0rd`.

---

## 0. Подготовка каждой ВМ

На всех машинах:

```bash
nano /etc/apt/sources.list
# закомментировать строку, начинающуюся с deb cdrom:
apt update
```

Задать полное имя хоста:

```bash
hostnamectl set-hostname isp.au-team.irpo
# для остальных машин: hq-rtr, hq-srv, hq-cli, br-rtr, br-fw, br-srv
hostnamectl set-hostname hq-rtr.au-team.irpo
hostnamectl set-hostname hq-srv.au-team.irpo
hostnamectl set-hostname hq-cli.au-team.irpo
hostnamectl set-hostname br-rtr.au-team.irpo
hostnamectl set-hostname br-fw.au-team.irpo
hostnamectl set-hostname br-srv.au-team.irpo
```

Проверка: `hostname -f`.

---

# МОДУЛЬ 1. Сетевую инфраструктуру

## 1.1. Настройка сети

### ISP

`nano /etc/network/interfaces`:

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet dhcp

auto ens4
iface ens4 inet static
    address 172.16.1.1/28
    post-up nft -f /etc/nftables.conf

auto ens5
iface ens5 inet static
    address 172.16.2.1/28
    post-up nft -f /etc/nftables.conf
```

### HQ-RTR (до настройки VLAN)

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 172.16.1.2/28
    gateway 172.16.1.1
    post-up nft -f /etc/nftables.conf

auto ens4
iface ens4 inet static
    address 192.168.100.1/27

auto ens5
iface ens5 inet static
    address 192.168.200.1/28

auto ens6
iface ens6 inet static
    address 192.168.99.1/29
```

### HQ-SRV

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 192.168.100.2/27
    gateway 192.168.100.1
```

### HQ-CLI (временно, до DHCP)

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 192.168.200.2/28
    gateway 192.168.200.1
```

### BR-RTR

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 172.16.2.2/28
    gateway 172.16.2.1
    post-up nft -f /etc/nftables.conf

auto ens4
iface ens4 inet static
    address 172.16.10.1/30
```

### BR-FW

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 172.16.10.2/30
    gateway 172.16.10.1
    post-up nft -f /etc/nftables.conf

auto ens4
iface ens4 inet static
    address 172.16.20.1/28
```

### BR-SRV

```ini
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
    address 172.16.20.2/28
    gateway 172.16.20.1
```

После правки на каждой машине:

```bash
systemctl restart networking
ip -br a
ip r
```

Если адреса пропали:

```bash
systemctl restart NetworkManager
systemctl restart networking
```

Проверка Интернета (после шага 1.2): `ping -c 3 8.8.8.8`.

## 1.2. Маршрутизация и NAT

Выполнить на ISP, HQ-RTR, BR-RTR, BR-FW.

```bash
grep -q '^net.ipv4.ip_forward=1' /etc/sysctl.conf || echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
sysctl -p
```

`nano /etc/nftables.conf`:

```nft
#!/usr/sbin/nft -f
flush ruleset

table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}
```

Применить:

```bash
nft -f /etc/nftables.conf
systemctl restart networking
nft list ruleset
ping -c 3 8.8.8.8
```

## 1.3. Локальные учётные записи

### На HQ-RTR и BR-RTR — пользователь net_admin

```bash
adduser net_admin
# пароль: P@ssw0rd, остальные поля — Enter
visudo
# в конец файла добавить:
# net_admin ALL=(ALL) NOPASSWD: ALL
```

### На HQ-SRV и BR-SRV — пользователь sshuser (uid 2027)

```bash
adduser --uid 2027 sshuser
# пароль: P@ssw0rd, остальные поля — Enter
visudo
# в конец файла добавить:
# sshuser ALL=(ALL) NOPASSWD: ALL
```

Проверка:

```bash
id sshuser
sudo -l -U sshuser
sudo -l -U net_admin
```

## 1.4. VLAN и Open vSwitch на HQ-RTR

```bash
apt update && apt install -y openvswitch-switch
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
ovs-vsctl add-port hq-sw ens3
ip link add link hq-sw name vlan100 type vlan id 100
ip link add link hq-sw name vlan200 type vlan id 200
ip link add link hq-sw name vlan999 type vlan id 999
ovs-vsctl show
```

В `/etc/network/interfaces` заменить физические интерфейсы на VLAN-интерфейсы:

```ini
auto ens3
iface ens3 inet static
    address 172.16.1.2/28
    gateway 172.16.1.1
    post-up nft -f /etc/nftables.conf

auto vlan100
iface vlan100 inet static
    address 192.168.100.1/27

auto vlan200
iface vlan200 inet static
    address 192.168.200.1/28

auto vlan999
iface vlan999 inet static
    address 192.168.99.1/29
```

Применить и перезагрузить:

```bash
systemctl restart networking
reboot
```

После перезагрузки:

```bash
ip -br a
ovs-vsctl show
ping -c 2 192.168.100.2
ping -c 2 192.168.200.2
```

Если после reboot нет VLAN-интерфейсов, пересоздать:

```bash
ip link add link hq-sw name vlan100 type vlan id 100
ip link add link hq-sw name vlan200 type vlan id 200
ip link add link hq-sw name vlan999 type vlan id 999
systemctl restart networking
```

Установить SSH на HQ-RTR и проверить управление через VLAN 999 (с HQ-SRV):

```bash
# на HQ-RTR
apt install -y openssh-server
# на HQ-SRV
ssh net_admin@192.168.99.1
```

## 1.5. SSH на HQ-SRV и BR-SRV

```bash
apt install -y openssh-server
```

`nano /etc/ssh/sshd_config` — добавить/раскомментировать:

```
Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
```

Создать баннер и перезапустить:

```bash
echo "Authorized access only" > /etc/ssh_banner
systemctl restart ssh
```

Проверка с HQ-CLI:

```bash
ssh sshuser@192.168.100.2 -p 2027
```

## 1.6. GRE-туннель между HQ-RTR и BR-RTR

Можно через `nmtui`: профиль `gre`, устройство `tun1`, режим GRE, родитель `ens3`,
локальный/удалённый IP и адрес `10.10.10.1/30` или `10.10.10.2/30`.
Эквивалент через `nmcli` (с именем `gre0`):

### HQ-RTR

```bash
nmcli connection add type ip-tunnel con-name gre ifname gre0 \
  ip-tunnel.mode gre ip-tunnel.parent ens3 \
  ip-tunnel.local 172.16.1.2 ip-tunnel.remote 172.16.2.2 \
  ipv4.addresses 10.10.10.1/30 ipv4.method manual connection.autoconnect yes
nmcli connection modify gre ip-tunnel.ttl 64
nmcli connection up gre
```

### BR-RTR

```bash
nmcli connection add type ip-tunnel con-name gre ifname gre0 \
  ip-tunnel.mode gre ip-tunnel.parent ens3 \
  ip-tunnel.local 172.16.2.2 ip-tunnel.remote 172.16.1.2 \
  ipv4.addresses 10.10.10.2/30 ipv4.method manual connection.autoconnect yes
nmcli connection modify gre ip-tunnel.ttl 64
nmcli connection up gre
```

В `/etc/network/interfaces` (в конец блока ens3) добавить:

```
    post-up ip link set gre0 up
```

Проверка:

```bash
systemctl restart networking
ip -br a | grep -E 'gre|tun'
ping -c 3 10.10.10.2   # с HQ-RTR
ping -c 3 10.10.10.1   # с BR-RTR
```

## 1.7. OSPF через FRR

Установить на HQ-RTR, BR-RTR, BR-FW:

```bash
apt install -y frr
sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
```

### HQ-RTR

```bash
vtysh
configure terminal
interface gre0
 ip ospf message-digest-key 1 md5 P@ssw0rd
exit
router ospf
 router-id 1.1.1.1
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/28 area 0
 network 192.168.99.0/29 area 0
 exit
write memory
exit
```

### BR-RTR

```bash
vtysh
configure terminal
interface gre0
 ip ospf message-digest-key 1 md5 P@ssw0rd
exit
interface ens4
 ip ospf message-digest-key 1 md5 P@ssw0rd
exit
router ospf
 router-id 2.2.2.2
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 172.16.10.0/30 area 0
 exit
write memory
exit
```

### BR-FW

```bash
vtysh
configure terminal
interface ens3
 ip ospf message-digest-key 1 md5 P@ssw0rd
exit
router ospf
 router-id 3.3.3.3
 area 0 authentication message-digest
 network 172.16.10.0/30 area 0
 network 172.16.20.0/28 area 0
 exit
write memory
exit
```

Перезагрузить три устройства и проверить:

```bash
reboot
vtysh -c "show ip ospf neighbor"
ping 172.16.20.2      # с HQ-SRV или HQ-CLI
```

Если FRR не поднялся:

```bash
systemctl restart NetworkManager
sleep 3
systemctl restart frr
```

## 1.8. DHCP для HQ-CLI на HQ-RTR

```bash
apt install -y isc-dhcp-server
```

`/etc/default/isc-dhcp-server`:

```ini
INTERFACESv4="vlan200"
```

`/etc/dhcp/dhcpd.conf`:

```
option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 192.168.200.0 netmask 255.255.255.240 {
    range 192.168.200.2 192.168.200.14;
    option routers 192.168.200.1;
    option domain-name-servers 192.168.100.2;
    option domain-name "au-team.irpo";

    host hq-cli {
        option dhcp-client-identifier "hq-cli";
        fixed-address 192.168.200.5;
    }
}
```

```bash
systemctl restart isc-dhcp-server
systemctl enable isc-dhcp-server
systemctl status isc-dhcp-server --no-pager
```

На HQ-CLI:

```bash
nano /etc/network/interfaces
# ens3 перевести на inet dhcp
apt install -y isc-dhcp-client
nano /etc/dhcp/dhclient.conf
# добавить: send dhcp-client-identifier "hq-cli";
systemctl restart networking
ip -br a
ping -c 3 8.8.8.8
```

Если DHCP выдал двойной адрес — удалить лишнее подключение в `nmtui` и перезапустить сеть.

## 1.9. DNS на HQ-SRV (dnsmasq)

```bash
apt install -y dnsmasq
```

`nano /etc/dnsmasq.conf`:

```
interface=ens3
domain=au-team.irpo
server=8.8.8.8
listen-address=192.168.100.2
no-resolv
no-hosts
address=/hq-rtr.au-team.irpo/192.168.100.1
address=/hq-srv.au-team.irpo/192.168.100.2
address=/hq-cli.au-team.irpo/192.168.200.5
address=/br-rtr.au-team.irpo/172.16.10.1
address=/br-fw.au-team.irpo/172.16.20.1
address=/br-srv.au-team.irpo/172.16.20.2
ptr-record=1.100.168.192.in-addr.arpa,hq-rtr.au-team.irpo
ptr-record=2.100.168.192.in-addr.arpa,hq-srv.au-team.irpo
ptr-record=5.200.168.192.in-addr.arpa,hq-cli.au-team.irpo
ptr-record=1.10.16.172.in-addr.arpa,br-rtr.au-team.irpo
ptr-record=1.20.16.172.in-addr.arpa,br-fw.au-team.irpo
ptr-record=2.20.16.172.in-addr.arpa,br-srv.au-team.irpo
server=/au-team.irpo/172.16.20.2
```

```bash
echo 'nameserver 127.0.0.1' > /etc/resolv.conf   # на HQ-SRV
systemctl restart dnsmasq
systemctl enable dnsmasq
```

На всех устройствах, кроме ISP и HQ-SRV:

```bash
echo 'nameserver 192.168.100.2' > /etc/resolv.conf
```

Проверка с любого узла:

```bash
ping -c 2 hq-srv.au-team.irpo
```

## 1.10. Часовой пояс

На всех устройствах, кроме виртуального коммутатора HQ-SW:

```bash
timedatectl set-timezone Asia/Krasnoyarsk
timedatectl
```

---

# МОДУЛЬ 2. Организация сетевого администрирования

## 2.1. Samba AD DC на BR-SRV

Проверить: `cat /etc/resolv.conf` — `nameserver 192.168.100.2`.

```bash
apt update
apt install -y samba smbclient winbind libnss-winbind krb5-user net-tools samba-ad-provision
```

При вопросах `krb5-user`: `AU-TEAM.IRPO`, затем `br-srv.au-team.irpo` (дважды), остальное Enter.

```bash
systemctl stop smbd nmbd winbind
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
samba-tool domain provision --realm=AU-TEAM.IRPO --domain=AU-TEAM \
  --adminpass='P@ssw0rd' --dns-backend=SAMBA_INTERNAL --server-role=dc \
  --option="dns forwarder=192.168.100.2" --use-rfc2307
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl unmask samba-ad-dc
systemctl enable --now samba-ad-dc
systemctl disable --now smbd nmbd winbind
```

Политики паролей:

```bash
samba-tool domain passwordsettings set --min-pwd-length=8 --lockout-threshold=5
```

Группа hq и пользователи hquser1..hquser5:

```bash
samba-tool group add hq
for i in 1 2 3 4 5; do
  samba-tool user add hquser$i 'P@ssw0rd'
  samba-tool group addmembers hq hquser$i
done
samba-tool group listmembers hq
```

### Ввод HQ-CLI в домен

```bash
apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit samba-common krb5-user
# в вопросах krb5: AU-TEAM.IRPO, br-srv.au-team.irpo, br-srv.au-team.irpo
realm discover au-team.irpo
realm join -U Administrator au-team.irpo
# пароль Administrator: P@ssw0rd
realm list
pam-auth-update --enable mkhomedir
realm permit --all
```

Права sudo только на cat, grep, id для группы hq:

```bash
visudo -f /etc/sudoers.d/hq
```

```
%hq ALL=(ALL) NOPASSWD: /usr/bin/cat, /usr/bin/grep, /usr/bin/id
```

Проверка:

```bash
id hquser1@au-team.irpo
su - 'hquser1@au-team.irpo'
sudo cat /etc/shadow
sudo grep root /etc/passwd
sudo id
exit
```

## 2.2. Chrony

На ISP:

```bash
apt install -y chrony
nano /etc/chrony/chrony.conf
# закомментировать строку pool
# добавить:
# server ntp1.vniiftri.ru iburst
# local stratum 5
# allow 0.0.0.0/0
systemctl restart chronyd
chronyc sources
```

На HQ-SRV и HQ-CLI:

```bash
sed -i 's/^pool /#pool /' /etc/chrony/chrony.conf
echo 'server 172.16.1.1 iburst' >> /etc/chrony/chrony.conf
systemctl restart chronyd
chronyc sources
```

На BR-RTR и BR-SRV:

```bash
sed -i 's/^pool /#pool /' /etc/chrony/chrony.conf
echo 'server 172.16.2.1 iburst' >> /etc/chrony/chrony.conf
systemctl restart chronyd
chronyc sources
```

## 2.3. Ansible на BR-SRV

На BR-SRV:

```bash
apt install -y ansible sshpass
mkdir -p /etc/ansible
```

На HQ-CLI, BR-FW, BR-RTR установить `openssh-server`; на HQ-CLI и BR-FW создать
`sshuser` с паролем `P@ssw0rd` и правами sudo:

```bash
apt install -y openssh-server
adduser sshuser
# пароль: P@ssw0rd
visudo
# sshuser ALL=(ALL) NOPASSWD: ALL
```

`/etc/ansible/ansible.cfg`:

```ini
[defaults]
host_key_checking=False
```

`/etc/ansible/hosts`:

```ini
[all]
hq-rtr ansible_host=192.168.100.1 ansible_user=net_admin ansible_password=P@ssw0rd
hq-srv ansible_host=192.168.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
hq-cli ansible_host=192.168.200.5 ansible_user=sshuser ansible_password=P@ssw0rd
br-rtr ansible_host=172.16.10.1 ansible_user=net_admin ansible_password=P@ssw0rd
br-fw ansible_host=172.16.10.2 ansible_user=sshuser ansible_password=P@ssw0rd

[all:vars]
ansible_python_interpreter=/usr/bin/python3.13
ansible_become_password=P@ssw0rd
```

Проверка:

```bash
ansible all -m ping
```

## 2.4. Docker на BR-SRV

```bash
apt install -y docker.io docker-compose
systemctl enable --now docker
```

Скачать `Additional.iso` из гайда (стр. 47), распаковать в `/root`, получить папку `Additional`.

```bash
for f in /root/Additional/docker/*.tar; do docker load -i "$f"; done
docker images
mkdir -p /root/testapp
cp /root/Additional/docker/compose.yaml /root/testapp/
cd /root/testapp
docker compose up -d
# если docker compose не сработал: docker-compose up -d
docker ps
```

Проверка с HQ-CLI: `http://172.16.20.2:8080`.

## 2.5. Apache + MariaDB на HQ-SRV

```bash
apt install -y apache2 mariadb-server mariadb-client php8.4 php8.4-mysqli
systemctl enable --now apache2 mariadb
```

Из `Additional/web`:

```bash
cp /root/Additional/web/dump.sql /tmp/
mariadb -u root
```

В консоли MariaDB:

```sql
CREATE DATABASE webdb;
CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

```bash
mariadb -u root webdb < /tmp/dump.sql
mkdir -p /var/www/html
cp /root/Additional/web/index.php /var/www/html/
cp /root/Additional/web/logo.png /var/www/html/
chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html
rm -f /var/www/html/index.html
nano /var/www/html/index.php
# прописать: host=localhost, db=webdb, user=web, password=P@ssw0rd
systemctl restart apache2
```

Проверка с HQ-CLI: `http://192.168.100.2/`.

## 2.6. Проброс портов (DNAT) на HQ-RTR и BR-RTR

### HQ-RTR — `/etc/nftables.conf`

```nft
#!/usr/sbin/nft -f
flush ruleset

table ip nat {
    chain prerouting {
        type nat hook prerouting priority -100; policy accept;
        tcp dport 8080 dnat to 192.168.100.2:80
        tcp dport 2027 dnat to 192.168.100.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}
```

### BR-RTR — `/etc/nftables.conf`

```nft
#!/usr/sbin/nft -f
flush ruleset

table ip nat {
    chain prerouting {
        type nat hook prerouting priority -100; policy accept;
        tcp dport 8080 dnat to 172.16.20.2:8080
        tcp dport 2027 dnat to 172.16.20.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}
```

Применить:

```bash
nft -f /etc/nftables.conf
systemctl restart networking
```

Проверка с ISP:

```bash
ssh sshuser@172.16.1.2 -p 2027
ssh sshuser@172.16.2.2 -p 2027
```

В браузере: `http://172.16.1.2:8080` и `http://172.16.2.2:8080`.

## 2.7. Яндекс Браузер на HQ-CLI

```bash
# скачать Yandex.deb с официального сайта в /root
cd /root
apt install -y ./Yandex.deb
yandex-browser-stable --no-sandbox
```

---

# МОДУЛЬ 3. Эксплуатация объектов сетевой инфраструктуры

## 3.1. Импорт пользователей AD

На BR-SRV:

```bash
cd /root/Additional
chmod +x import.sh
./import.sh
# источник: users.csv из Additional.iso
samba-tool user list
```

Проверить на HQ-CLI вход одним из импортированных пользователей.

## 3.2. Обратный прокси nginx на ISP

```bash
apt install -y nginx
```

`/etc/nginx/sites-available/proxy.conf`:

```nginx
server {
    listen 80;
    server_name web.au-team.irpo;
    location / {
        proxy_pass http://172.16.1.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name docker.au-team.irpo;
    location / {
        proxy_pass http://172.16.2.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
ln -s /etc/nginx/sites-available/proxy.conf /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nano /etc/nginx/nginx.conf
# раскомментировать: server_names_hash_bucket_size 64;
nginx -t
systemctl reload nginx
```

Чтобы имена резолвились с HQ-CLI, добавить в `/etc/dnsmasq.conf` на HQ-SRV:

```
address=/web.au-team.irpo/172.16.1.1
address=/docker.au-team.irpo/172.16.1.1
```

```bash
systemctl restart dnsmasq
```

Проверка на HQ-CLI: `http://docker.au-team.irpo` и `http://web.au-team.irpo`.

## 3.3. Web-based аутентификация на ISP

```bash
apt install -y apache2-utils
htpasswd -c /etc/nginx/.htpasswd WEB
# пароль: P@ssw0rd
```

В `proxy.conf` в `location /` сервера `web.au-team.irpo` добавить:

```nginx
        auth_basic "Restricted Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
```

```bash
nginx -t && systemctl reload nginx
```

Проверка: на HQ-CLI при заходе на `http://web.au-team.irpo` ввести `WEB` / `P@ssw0rd`.

## 3.4. Центр сертификации на HQ-SRV

```bash
mkdir -p /etc/ssl/ca && cd /etc/ssl/ca
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -sha256 -days 365 -out ca.crt -subj "/CN=au-team.irpo"

openssl genrsa -out web.key 2048
openssl req -new -key web.key -out web.csr -subj "/CN=web.au-team.irpo"
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out web.crt -days 30 -sha256 -extfile <(printf "subjectAltName=DNS:web.au-team.irpo")

openssl genrsa -out docker.key 2048
openssl req -new -key docker.key -out docker.csr -subj "/CN=docker.au-team.irpo"
openssl x509 -req -in docker.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out docker.crt -days 30 -sha256 -extfile <(printf "subjectAltName=DNS:docker.au-team.irpo")

ls -l /etc/ssl/ca
```

На ISP:

```bash
apt install -y openssh-server
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart ssh
mkdir -p /etc/nginx/ssl
```

С HQ-SRV скопировать сертификаты на ISP:

```bash
cd /etc/ssl/ca
scp ca.crt web.crt web.key docker.crt docker.key root@172.16.1.1:/etc/nginx/ssl/
```

Конфигурация nginx на ISP (https):

```nginx
server {
    listen 443 ssl;
    server_name web.au-team.irpo;
    ssl_certificate /etc/nginx/ssl/web.crt;
    ssl_certificate_key /etc/nginx/ssl/web.key;
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    location / {
        proxy_pass http://172.16.1.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 443 ssl;
    server_name docker.au-team.irpo;
    ssl_certificate /etc/nginx/ssl/docker.crt;
    ssl_certificate_key /etc/nginx/ssl/docker.key;
    location / {
        proxy_pass http://172.16.2.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
nginx -t && systemctl reload nginx
```

На HQ-CLI скопировать CA и импортировать в Яндекс Браузер:

```bash
scp root@192.168.100.2:/etc/ssl/ca/ca.crt /tmp/ca.crt
yandex-browser-stable --no-sandbox
```

В браузере: `browser://settings/certificates` → «Локальные сертификаты» →
«Установленные вами» → «Импорт» → `/tmp/ca.crt` → перезапустить браузер.

Проверка: `https://web.au-team.irpo` и `https://docker.au-team.irpo` без предупреждений.

## 3.5. Atop на HQ-SRV

```bash
apt install -y atop
nano /etc/default/atop
# LOGINTERVAL=420
systemctl restart atop
systemctl enable atop
systemctl status atop --no-pager
```

## 3.6. CUPS на HQ-SRV и HQ-CLI

На HQ-SRV:

```bash
apt install -y cups cups-pdf
nano /etc/cups/cupsd.conf
```

В `cupsd.conf`:

```
Listen 0.0.0.0:631
```

В блоке `<Location />` добавить `Allow all`. Затем:

```bash
systemctl restart cups
systemctl enable cups
lpstat -p -d
```

На HQ-CLI:

```bash
apt install -y cups-client
lpadmin -p PDF -E -v ipp://192.168.100.2:631/printers/PDF
lpadmin -d PDF
lpstat -d
```

## 3.7. Инвентаризация через Ansible на BR-SRV

```bash
mkdir -p /etc/ansible/PC-INFO
cp /root/Additional/playbook/*.yml /etc/ansible/
cd /etc/ansible
ansible-playbook *.yml
ls -l /etc/ansible/PC-INFO
```

В `/etc/ansible/PC-INFO` должны появиться `.yml`-файлы с именами компьютеров.

## 3.8. fail2ban на HQ-SRV

```bash
apt install -y fail2ban
nano /etc/fail2ban/jail.local
```

```
[sshd]
enabled = true
port = 2027
maxretry = 3
bantime = 60
backend = systemd
```

```bash
systemctl restart fail2ban
systemctl enable fail2ban
fail2ban-client status sshd
```

Проверка: с HQ-CLI трижды ввести неверный пароль SSH, затем:

```bash
fail2ban-client status sshd
```

## 3.9. Резервное копирование UrBackup (аналог Кибер Бэкап)

На HQ-SRV установить `urbackup-server`, при установке указать каталог бэкапов `/backup`.

На HQ-CLI:

```bash
mkdir -p /backup
chmod 777 /backup
```

На HQ-SRV:

```bash
apt install -y sshfs
systemctl stop urbackup-server
mkdir -p /backup
sshfs root@192.168.200.5:/backup /backup
systemctl start urbackup-server
```

Веб-интерфейс на HQ-CLI: `http://192.168.100.2:55414`.

1. Settings → Users → Create: `irpoadmin` / `P@ssw0rd`, галочка Admin.
2. Добавить группу клиентов `irpo`.
3. Settings → Server → проверить путь хранилища `/backup`.
4. На HQ-SRV установить `urbackup-client`.
5. В веб-интерфейсе Status → Add new client, выбрать `hq-srv`.
6. Настройки клиента → File backups → каталоги для бэкапа: `/etc`, группа `irpo`.
7. Status → Start backup, убедиться, что бэкап создан в `/backup`.

---

# МОДУЛЬ 4. Диагностика и обслуживание инфраструктуры

## 4.1. iperf3

На HQ-SRV:

```bash
apt install -y iperf3
iperf3 -s -D
```

На BR-SRV:

```bash
apt install -y iperf3
iperf3 -c 10.10.10.1 -t 10 > /tmp/speedtest.txt
cat /tmp/speedtest.txt
```

## 4.2. Cron на HQ-SRV

```bash
(crontab -l 2>/dev/null; echo "0 8 * * * systemctl restart dnsmasq") | crontab -
crontab -l
systemctl status cron --no-pager
```

## 4.3. Ansible: восстановление FRR после загрузки

На BR-SRV:

```bash
cd /etc/ansible
wget http://192.168.227.92:8081/frr_recovery.yml -O frr_recovery.yml
ansible-playbook frr_recovery.yml
```

Проверка на HQ-RTR, BR-RTR, BR-FW:

```bash
ls -l /opt/scripts/restart_frr.sh
systemctl status frr-recovery --no-pager
```

## 4.4. htop на HQ-SRV

```bash
apt install -y htop
htop
# F4 -> apache2 -> Enter
```

## 4.5. Анализ неудачных входов SSH на HQ-SRV

```bash
grep "Failed password" /var/log/auth.log > /tmp/failed_logins.txt || true
touch /tmp/failed_logins.txt
wc -l /tmp/failed_logins.txt
ls -l /tmp/failed_logins.txt
```
