---
tags: [lfcs, linux, sysadmin, cheatsheet]
---

# LFCS · Cheatsheet de comandos

Chuleta para repasar y tener a mano: los comandos justos de cada dominio oficial, con una línea de explicación. El porqué y los detalles están en [[LFCS - Course summary]]. Los comandos son de Ubuntu 24.04, como en el curso.

[[#1. Temporal o persistente|Persistencia]] · [[#2. Diagnóstico rápido|Diagnóstico]] · [[#3. Operations Deployment (25%)|Operations]] · [[#4. Networking (25%)|Networking]] · [[#5. Storage (20%)|Storage]] · [[#6. Essential Commands (20%)|Essential]] · [[#7. Users and Groups (10%)|Users]]

> [!tip] En el examen
> Se corrige cómo queda el sistema: deja todo persistente salvo que la tarea diga lo contrario. Si no recuerdas una sintaxis, tira de `man 5 <fichero>`, `--help` y los ejemplos de `/usr/share/doc/` (por ejemplo `/usr/share/doc/netplan/examples/`).

# 1. Temporal o persistente

| Qué | Solo ahora (se pierde al reiniciar) | Persistente |
| --- | --- | --- |
| Servicio | `systemctl start x` | `systemctl enable --now x` |
| Modo de arranque | `systemctl isolate rescue.target` | `systemctl set-default multi-user.target` |
| Parámetro del kernel | `sysctl -w clave=valor` | `/etc/sysctl.d/99-x.conf` + `sysctl --system` |
| Módulo del kernel | `modprobe nbd` | `nbd` en `/etc/modules-load.d/x.conf` |
| IP y rutas | `ip addr add` / `ip route add` | `/etc/netplan/*.yaml` + `netplan apply` |
| Montaje | `mount` | línea en `/etc/fstab` (pruébala con `mount -a`) |
| Swap | `swapon` | línea `swap` en `/etc/fstab` |
| Etiqueta SELinux | `chcon -t tipo` | `semanage fcontext -a` + `restorecon -Rv` |
| Booleano SELinux | `setsebool x on` | `setsebool -P x on` |
| Modo SELinux | `setenforce 1` | `SELINUX=enforcing` en `/etc/selinux/config` |
| Reglas iptables | `iptables …` | `netfilter-persistent save` |
| Límites de usuario | `ulimit` | `/etc/security/limits.conf` |
| Variables de entorno | `export VAR=x` | `/etc/environment`, `/etc/profile.d/*.sh` o `~/.bashrc` |
| Contenedor | `docker run` | `docker run --restart unless-stopped` + docker habilitado |
| VM | `virsh start vm1` | `virsh autostart vm1` |

`ufw`, `hostnamectl`, `timedatectl`, `usermod`, `chage`, `crontab` y `semanage` ya guardan el cambio.

# 2. Diagnóstico rápido

```bash
uptime                          # carga media de 1, 5 y 15 min: compárala con nproc
nproc; lscpu                    # núcleos; detalle de la CPU
lspci -k; lsusb                 # hardware PCI con su driver; USB
free -h                         # RAM y swap: mira "available", no "free"
df -h; df -i                    # espacio e inodos por sistema de archivos
sudo du -xh --max-depth=1 / | sort -h   # qué directorio ocupa más
lsblk -f                        # discos, particiones, FS, UUID y montaje
top                             # procesos en vivo (P por CPU, M por memoria, k matar)
sudo ss -ltunp                  # puertos escuchando y qué proceso
systemctl --failed              # units que han fallado
journalctl -xeu nginx           # últimos logs de un servicio, con explicación
sudo dmesg -T | tail            # mensajes del kernel (discos, red, OOM)
sudo lsof +L1                   # borrados pero abiertos: df lleno y du no lo ve
```

# 3. Operations Deployment (25%)

Detalle en [[LFCS - Course summary#4. Dominio 1 · Operations Deployment (25%)|el resumen]].

## systemd y arranque

```bash
systemctl status nginx                  # estado y últimas líneas de log
sudo systemctl enable --now nginx       # arrancar y activar en el arranque
sudo systemctl disable --now nginx
sudo systemctl restart nginx            # reload si solo recarga configuración
systemctl is-active nginx; systemctl is-enabled nginx
sudo systemctl mask nginx               # que nada pueda arrancarlo (unmask)
systemctl cat nginx                     # ver la unit y sus overrides
sudo systemctl edit nginx               # override en /etc/systemd/system/nginx.service.d/
sudo systemctl daemon-reload            # tras editar units a mano
systemctl list-units --type=service --state=running
systemctl list-dependencies nginx
systemctl show nginx -p LimitNOFILE     # límites que tiene aplicados
systemctl get-default
sudo systemctl set-default multi-user.target
sudo shutdown -r +5 'Reinicio'          # -c cancela
```

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My App
After=network.target

[Service]
ExecStart=/usr/local/bin/myapp.sh
Restart=always
User=myapp

[Install]
WantedBy=multi-user.target
```

## Procesos y logs

```bash
ps aux; ps -ef --forest                 # todos; en árbol
pgrep -a nginx                          # PID y comando por nombre
kill PID; kill -9 PID                   # SIGTERM; SIGKILL como último recurso
pkill -HUP nginx                        # señal por nombre
nice -n 10 cmd; sudo renice -n 5 -p PID # prioridad: de -20 (más) a 19 (menos)
sudo lsof -p PID; sudo lsof -i :80      # qué tiene abierto un PID; quién usa el 80
journalctl -u ssh -f                    # seguir un servicio
journalctl -p err -b                    # errores del arranque actual
journalctl -S "1 hour ago"              # desde hace una hora (-U hasta)
journalctl -b -1                        # arranque anterior
last; lastlog                           # logins
```

## Tareas programadas

```bash
crontab -e; crontab -l                  # las del usuario actual
sudo crontab -u jane -e                 # las de otro usuario
# min hora día-mes mes día-semana  comando
*/10 * * * *   /usr/local/bin/check.sh  # cada 10 minutos
30 2 * * 1-5   /usr/local/bin/backup.sh # de lunes a viernes a las 2:30
# /etc/cron.d/backup lleva usuario:  30 2 * * * root /usr/local/bin/backup.sh
# /etc/anacrontab:  periodo(días)  retraso(min)  id  comando
at now + 30 minutes                     # escribe los comandos y Ctrl+D
atq; atrm 3
systemctl list-timers                   # timers de systemd (OnCalendar=)
```

## Paquetes y repositorios

```bash
sudo apt update && sudo apt install nginx
sudo apt upgrade
sudo apt remove nginx; sudo apt purge nginx    # purge borra también la configuración
sudo apt autoremove                     # dependencias que ya no hacen falta
apt show nginx; apt search --names-only nginx
apt-cache policy nginx                  # versión instalada, candidata y repo
apt list --installed | grep nginx
dpkg -L nginx                           # ficheros que instaló
dpkg -S /usr/sbin/nginx                 # a qué paquete pertenece un fichero
dpkg -V nginx                           # verificar ficheros (sin salida = bien)
sudo apt install ./paquete.deb
sudo apt-mark hold nginx                # no actualizarlo (unhold)
```

Repositorio de terceros: clave en `/etc/apt/keyrings/` (pasada por `gpg --dearmor`) y una línea `deb [signed-by=/etc/apt/keyrings/x.gpg] URL noble main` en `/etc/apt/sources.list.d/x.list`, luego `apt update`.

## Kernel

```bash
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1                                 # ahora
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-fwd.conf    # persistente
sudo sysctl --system
uname -r; lsmod; modinfo nbd
sudo modprobe nbd; sudo modprobe -r nbd
echo 'blacklist nbd' | sudo tee /etc/modprobe.d/blacklist-nbd.conf
sudo vim /etc/default/grub && sudo update-grub    # parámetros de arranque
```

## Recuperación

```bash
sudo fsck.ext4 -f -p /dev/vdb1          # ext4, siempre desmontado
sudo xfs_repair /dev/vdb1               # XFS, siempre desmontado
sudo mount -o remount,rw /              # / ha arrancado en solo lectura
```

- Arrancar en modo rescate: en GRUB pulsa `e`, añade `systemd.unit=rescue.target` (o `emergency.target`) al final de la línea `linux` y arranca con Ctrl+X.
- Olvidada la contraseña de root: añade `rw init=/bin/bash` a esa línea, `passwd root`, `touch /.autorelabel` si hay SELinux, y `sync; reboot -f`.
- Un fstab roto lleva a `emergency.target`: corrige la línea y prueba con `mount -a` antes de reiniciar.

## SELinux

El contexto es `usuario:rol:type:nivel`. El acceso solo se decide por type (dominio del proceso contra type del objeto); el usuario y el rol limitan a qué types puede llegar un proceso.

| Campo | Qué define | Ejemplos |
| --- | --- | --- |
| Usuario | Identidad SELinux y roles permitidos; no cambia con `su` ni `sudo` | `unconfined_u`, `staff_u`, `user_u`, `system_u` |
| Rol | Qué dominios puede usar un proceso (en ficheros siempre `object_r`) | `staff_r`, `sysadm_r`, `system_r` |
| Type | Lo que comprueba la política | `httpd_t`, `httpd_sys_content_t` |
| Nivel | MLS/MCS | `s0` |

```bash
getenforce; sestatus
sudo setenforce 0                       # permissive hasta reiniciar (1 = enforcing)
ls -Z /var/www; ps -eZ | grep nginx; id -Z
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'   # regla persistente
sudo restorecon -Rv /web                # aplicar las reglas
sudo chcon -t httpd_sys_content_t f     # temporal: un relabel lo deshace
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on
sudo semanage port -a -t http_port_t -p tcp 8081
sudo semanage port -l | grep http
sudo ausearch -m avc -ts recent         # denegaciones recientes
sudo audit2why -a                       # por qué se denegó
sudo audit2allow -a -M mymod && sudo semodule -i mymod.pp
sudo semanage login -l; sudo semanage user -l
sudo semanage login -a -s user_u pepe   # confinar a un usuario
```

Activarlo en Ubuntu: `sudo systemctl disable --now apparmor`, `sudo apt install selinux-basics selinux-policy-default auditd`, `sudo selinux-activate` y reiniciar (arranca en permissive).

## Contenedores (Docker)

```bash
docker pull nginx:1.27; docker images
docker run -d --name web -p 8080:80 --restart unless-stopped nginx
docker run -d --name web2 -v /srv/html:/usr/share/nginx/html:ro nginx   # bind mount
docker ps -a
docker logs -f web; docker exec -it web bash
docker stop web; docker start web
docker rm -f web; docker rmi nginx:1.27  # contenedor primero, luego imagen
docker build -t me/web:1.0 .
docker inspect web; docker volume create data
sudo usermod -aG docker $USER           # docker sin sudo (vuelve a entrar)
sudo systemctl enable --now docker      # config del motor: /etc/docker/daemon.json
```

## Máquinas virtuales (libvirt)

```bash
virsh list --all
virsh start vm1; virsh shutdown vm1; virsh reboot vm1
virsh destroy vm1                       # apagado forzado (no la borra)
virsh autostart vm1                     # --disable para quitarlo
virsh dominfo vm1
virsh setvcpus vm1 2 --config; virsh setmem vm1 2048M --config
virsh console vm1                       # salir con Ctrl+]
virsh edit vm1; virsh define vm1.xml
virsh undefine vm1 --remove-all-storage
virt-install --osinfo ubuntu24.04 --name vm1 --memory 1024 --vcpus 1 \
  --import --disk /var/lib/libvirt/images/noble.img --graphics none
```

# 4. Networking (25%)

Detalle en [[LFCS - Course summary#5. Dominio 2 · Networking (25%)|el resumen]].

## IPs y rutas

```bash
ip -c a; ip link; ip route; ip -6 route
sudo ip link set enp0s8 up
sudo ip addr add 10.0.0.40/24 dev enp0s8
sudo ip route add 192.168.0.0/24 via 10.0.0.100
sudo ip route add default via 10.0.0.1
ip route get 8.8.8.8                    # qué ruta usaría
```

```yaml
# /etc/netplan/99-static.yaml   (chmod 600)
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [10.0.0.9/24, "2001:db8::9/64"]
      routes:
        - to: default
          via: 10.0.0.1
        - to: 192.168.0.0/24
          via: 10.0.0.100
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

```bash
sudo netplan try                        # aplica y revierte si no confirmas
sudo netplan apply; sudo netplan get
```

## DNS, nombre y hora

```bash
resolvectl status; resolvectl query example.com
sudo vim /etc/systemd/resolved.conf     # DNS=1.1.1.1 → restart systemd-resolved
echo '10.0.0.5 db1' | sudo tee -a /etc/hosts
getent hosts db1
sudo hostnamectl set-hostname srv1
timedatectl
sudo timedatectl set-timezone Europe/Madrid
sudo timedatectl set-ntp true
timedatectl timesync-status             # servidor, offset, jitter
# /etc/systemd/timesyncd.conf → [Time] NTP=… → restart systemd-timesyncd
# con chrony: "server X iburst" en /etc/chrony/chrony.conf y chronyc sources
```

## Diagnóstico de red

```bash
ping -c 3 10.0.0.1
tracepath 8.8.8.8
sudo ss -ltunp
nc -zv 10.0.0.5 80                      # ¿puerto remoto abierto?
curl -I http://10.0.0.5
ip -s link                              # errores por interfaz
dig example.com                         # paquete dnsutils
```

## SSH

```
# /etc/ssh/sshd_config  (o un fichero en /etc/ssh/sshd_config.d/)
Port 2222
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers jane
Match User backup
    PasswordAuthentication yes
```

```bash
sudo sshd -t && sudo systemctl reload ssh       # validar y aplicar
ssh-keygen; ssh-copy-id jane@10.0.0.5
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys ~/.ssh/config
ssh-keygen -R 10.0.0.5                  # borrar huella antigua
```

> [!warning] Ubuntu 24.04
> SSH arranca por socket: si cambias `Port` o `ListenAddress`, haz `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`. Revisa también `sshd_config.d/50-cloud-init.conf`, que puede reactivar `PasswordAuthentication`.

## Firewall, NAT y redirección

```bash
sudo ufw allow 22/tcp                   # antes de activarlo
sudo ufw default deny incoming
sudo ufw enable; sudo ufw status verbose
sudo ufw allow from 10.0.0.0/24 to any port 3306 proto tcp
sudo ufw insert 1 deny from 10.0.0.37   # arriba para que gane
sudo ufw status numbered; sudo ufw delete 2
```

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-fwd.conf && sudo sysctl --system
# DNAT: lo que entra por enp1s0 al 8080 va a 192.168.0.5:80
sudo iptables -t nat -A PREROUTING -i enp1s0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.0.5:80
# Redirigir un puerto local: 80 → 8080 en la misma máquina
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
# NAT de salida
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o enp6s0 -j MASQUERADE
sudo iptables -t nat -L -n -v
sudo apt install iptables-persistent && sudo netfilter-persistent save
```

## Bridge y bonding

```yaml
# /etc/netplan/99-bond.yaml (plantillas en /usr/share/doc/netplan/examples/)
network:
  version: 2
  ethernets:
    enp0s8: {dhcp4: no}
    enp0s9: {dhcp4: no}
  bonds:                                # para un bridge: "bridges: br0:" sin parameters
    bond0:
      interfaces: [enp0s8, enp0s9]
      dhcp4: yes
      parameters:
        mode: active-backup             # balance-rr, 802.3ad…
        mii-monitor-interval: 100
```

```bash
cat /proc/net/bonding/bond0             # estado del bond
ip -d link show br0; bridge link        # bridge y sus puertos
```

## Reverse proxy y balanceo (Nginx)

```nginx
upstream app {
    least_conn;                         # sin esto: round-robin
    server 10.0.0.11 weight=3;
    server 10.0.0.12:8081;
    server 10.0.0.13 backup;
}
server {
    listen 80;
    location / {
        proxy_pass http://app;          # o directamente http://10.0.0.11:8081
        include proxy_params;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/lb.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

# 5. Storage (20%)

Detalle en [[LFCS - Course summary#6. Dominio 3 · Storage (20%)|el resumen]].

## Particiones y sistemas de archivos

```bash
lsblk -f; sudo blkid
sudo fdisk /dev/sdb                     # n nueva, t tipo (L lista), p ver, w escribir
sudo cfdisk /dev/sdb                    # lo mismo con menús
sudo partprobe                          # releer la tabla sin reiniciar
sudo mkfs.ext4 -L data /dev/sdb1
sudo mkfs.xfs -L backup /dev/sdb2       # -f para sobrescribir
sudo tune2fs -L nuevo /dev/sdb1         # etiqueta ext4 (-l ver propiedades)
sudo xfs_admin -L nuevo /dev/sdb2       # etiqueta XFS
```

## Montaje y fstab

```
# /etc/fstab
# dispositivo                         punto        tipo  opciones          dump pass
UUID=a51d7731-b033-4c07-b171-628ae951ea01  /data   xfs   defaults          0    2
/dev/sdb1                             /mnt/ro      ext4  ro,noexec,nosuid  0    2
10.0.0.5:/srv/share                   /mnt/share   nfs   defaults,_netdev  0    0
/swapfile                             none         swap  defaults          0    0
tmpfs                                 /mnt/ram     tmpfs size=100M         0    0
```

```bash
sudo mount -a                           # probar el fstab ANTES de reiniciar
findmnt --verify                        # revisar el fstab
findmnt /data
sudo mount -o remount,ro /data
sudo mount --bind /srv/data /mnt/data   # el mismo árbol en dos sitios
```

## Swap

```bash
swapon --show
sudo mkswap /dev/sdb3 && sudo swapon /dev/sdb3
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
sudo swapoff /swapfile                  # antes de borrarlo
```

## LVM

```bash
sudo pvcreate /dev/sdc /dev/sdd
sudo vgcreate vg1 /dev/sdc /dev/sdd
sudo lvcreate -L 2G -n data vg1         # -l 100%FREE para todo lo libre
sudo mkfs.ext4 /dev/vg1/data
sudo pvs; sudo vgs; sudo lvs
sudo vgextend vg1 /dev/sde              # crecer el VG con un disco nuevo
sudo lvextend -r -L +1G vg1/data        # -r crece también el FS
sudo lvreduce -r -L 1G vg1/data         # solo ext4: XFS no se puede encoger
sudo vgreduce vg1 /dev/sde; sudo pvremove /dev/sde
sudo lvremove vg1/data
sudo xfs_growfs /data; sudo resize2fs /dev/vg1/data   # crecer el FS a mano
```

## NFS, NBD y autofs

```bash
# Servidor NFS
sudo apt install nfs-kernel-server
echo '/srv/share 10.0.0.0/24(rw,sync,no_subtree_check)' | sudo tee -a /etc/exports
sudo exportfs -r; sudo exportfs -v
# Cliente NFS
sudo apt install nfs-common
sudo mount 10.0.0.5:/srv/share /mnt/share

# NBD (cliente)
sudo modprobe nbd
sudo nbd-client -l 10.0.0.5             # exports disponibles
sudo nbd-client 10.0.0.5 -N partition2  # crea /dev/nbd0
sudo nbd-client -d /dev/nbd0            # desconectar (desmonta antes)

# autofs
sudo apt install autofs
# /etc/auto.master:  /nfs  /etc/auto.nfs  --timeout=60
# /etc/auto.nfs:     share  -fstype=nfs4,rw  10.0.0.5:/srv/share
sudo systemctl restart autofs && ls /nfs/share
```

## Rendimiento

```bash
sudo apt install sysstat
iostat -dh 1                            # qué disco está ocupado, cada segundo
pidstat -d 1                            # qué proceso lee o escribe
sudo dmsetup info /dev/dm-0             # qué LV es un dm-X
```

# 6. Essential Commands (20%)

Detalle en [[LFCS - Course summary#7. Dominio 4 · Essential Commands (20%)|el resumen]].

## Ficheros, enlaces y permisos

```bash
cp -a src/ dst/; mv a b; rm -r dir      # -a conserva permisos y fechas
ln file hard; ln -s /ruta/file soft; readlink -f soft
chmod 640 f; chmod u+x,g-w,o= f
sudo chown -R jane:dev dir/
chmod 4755 bin                          # SUID (s en el dueño)
chmod 2775 shared/                      # SGID: lo nuevo hereda el grupo
chmod 1777 public/                      # sticky: solo el dueño borra lo suyo
umask 027                               # permisos por defecto de lo nuevo
stat f
```

## find

```bash
find /etc -type f -name '*.conf'
find / -iname 'felix*'                  # sin distinguir mayúsculas
find / -xdev -size +100M                # más de 100 MB en ese FS
find /var -mmin -5                      # modificado hace menos de 5 min (-mtime en días)
find / -user jane -group dev
find / -perm /4000                      # con SUID (/ cualquiera, - todos, nada exacto)
find /tmp -name '*.log' -exec rm {} \;  # ejecutar algo con cada resultado
find . -name 'a*' -o -name 'b*'         # OR; \! para negar
```

## Texto

```bash
grep -rin 'error' /var/log/             # recursivo, sin mayúsculas, con nº de línea
grep -v '^#' f | grep -v '^$'           # quitar comentarios y líneas vacías
grep -E '^(ab|cd)[0-9]{3}$' f           # regex extendida
grep -wc 'root' f; grep -l 'x' *.conf   # palabra entera y contar; qué ficheros
sed -i 's/viejo/nuevo/g' f              # reemplazar en el fichero
sed -n '5,10p' f; sed '/^#/d' f         # mostrar líneas 5-10; borrar comentarios
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # usuarios normales
cut -d: -f1,7 /etc/passwd
sort -n -k2 f; sort f | uniq -c | sort -rn    # ordenar; contar repetidos
wc -l f; head -n 20 f; tail -n 20 f; diff a b
cmd > out 2> err; cmd &> todo; cmd >> append; cmd 2>&1 | tee log
```

## Archivar y copiar

```bash
tar czf backup.tar.gz dir/              # z gzip, j bzip2, J xz
tar tf backup.tar.gz                    # ver el contenido
tar xf backup.tar.gz -C /tmp/           # extraer en otro sitio
gzip -k f; gunzip f.gz; xz f; unxz f.xz
zip -r a.zip dir/; unzip a.zip
rsync -a dir/ jane@10.0.0.5:/backup/dir/   # solo copia lo que cambió
scp -r dir/ jane@10.0.0.5:/tmp/
sudo dd if=/dev/sdb of=disk.img bs=1M status=progress
```

## Git

```bash
git config --global user.name "Alex"; git config --global user.email "alex@x.com"
git init; git clone URL
git status; git add f; git commit -m "msg"
git log --oneline; git diff; git show HASH
git branch dev; git checkout dev        # o git checkout -b dev / git switch -c dev
git checkout main && git merge dev
git remote add origin URL; git remote -v
git push -u origin main; git pull
git reset f                             # sacar del staging
git rm f                                # borrar del disco y del índice
```

## Certificados SSL

```bash
# Autofirmado + clave sin cifrar, 365 días
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout k.key -out c.crt -subj "/CN=example.com"
# Clave + CSR para una CA
openssl req -newkey rsa:2048 -nodes -keyout k.key -out r.csr -subj "/CN=example.com"
openssl req -in r.csr -noout -text
openssl x509 -in c.crt -noout -text
openssl x509 -in c.crt -noout -subject -issuer -dates
openssl verify -CAfile ca.crt c.crt
openssl s_client -connect example.com:443 -servername example.com   # el de un servidor
```

## Disco lleno y servicios que no arrancan

```bash
df -h; df -i                            # ¿espacio o inodos?
sudo du -xh --max-depth=1 / | sort -h
sudo lsof +L1                           # borrados pero abiertos: reinicia ese servicio
sudo journalctl --vacuum-size=200M; sudo apt clean
systemctl status x; journalctl -u x -e  # por qué falla
sudo ss -ltnp | grep :80                # ¿puerto ocupado?
systemctl show x -p User -p LimitNOFILE -p MemoryMax
```

# 7. Users and Groups (10%)

Detalle en [[LFCS - Course summary#8. Dominio 5 · Users and Groups (10%)|el resumen]].

## Usuarios y grupos

```bash
sudo useradd -m -s /bin/bash -G dev -u 1500 jane   # o adduser jane (interactivo)
sudo useradd -r -s /usr/sbin/nologin svc           # cuenta de sistema
sudo passwd jane
sudo usermod -aG docker jane            # añadir a un grupo (sin -a lo saca de los demás)
sudo usermod -g dev jane                # grupo primario
sudo usermod -s /bin/zsh -d /home/j -m jane    # shell; home moviendo el contenido
sudo usermod -l janet jane              # renombrar
sudo usermod -L jane; sudo usermod -U jane     # bloquear / desbloquear
sudo userdel -r jane                    # con su home
sudo chage -l jane                      # caducidades
sudo chage -d 0 jane                    # cambiar contraseña al entrar
sudo chage -M 90 -E 2027-12-31 jane     # máx. 90 días; caduca la cuenta
sudo groupadd dev; sudo groupmod -n devs dev; sudo groupdel devs
sudo gpasswd -a jane dev; sudo gpasswd -d jane dev
id jane; groups jane; getent passwd jane; getent group dev
```

## sudo

```bash
sudo visudo -f /etc/sudoers.d/jane
# jane   ALL=(ALL) ALL
# %dev   ALL=(ALL) NOPASSWD: /usr/bin/systemctl
sudo -l; sudo -iu jane; sudo -u jane cmd
sudo passwd -l root                     # bloquear el login de root con contraseña
```

## Entorno

| Fichero | A quién afecta |
| --- | --- |
| `/etc/environment` | Todos; solo `VAR=valor`, sin sintaxis de shell |
| `/etc/profile.d/*.sh` | Todos, en shells de login |
| `/etc/bash.bashrc` | Todos, en shells interactivas de bash |
| `~/.profile` / `~/.bashrc` | Un usuario (login / interactiva) |
| `/etc/skel/` | Se copia al home de los usuarios nuevos |

## Límites de recursos

```
# /etc/security/limits.conf   →   dominio  tipo  recurso  valor
jane   hard  nproc   10                 # máximo 10 procesos
@dev   soft  nofile  4096               # ficheros abiertos para el grupo
*      -     fsize   1024               # soft y hard: ficheros de hasta 1024 KB
```

```bash
ulimit -a                               # límites de la sesión
sudo -iu jane                           # entrar como ese usuario y mirar ulimit -a
```

## ACLs y atributos

```bash
setfacl -m u:jane:rw f                  # dar permisos a un usuario
setfacl -m g:dev:rx f
setfacl -R -m u:jane:rwx dir/           # recursivo
setfacl -d -m g:dev:rwx dir/            # por defecto para lo que se cree dentro
setfacl -x u:jane f; setfacl -b f       # quitar una entrada; quitar todas
getfacl f                               # un + en ls -l indica que tiene ACL
sudo chattr +i f; sudo chattr +a log    # inmutable; solo añadir
lsattr f
```

## LDAP

```bash
sudo apt install libnss-ldapd           # el asistente pide URI, base y servicios
# /etc/nslcd.conf:     uri ldap://10.0.0.20/   base dc=example,dc=com
# /etc/nsswitch.conf:  passwd: files systemd ldap   (también group y shadow)
sudo systemctl restart nslcd
getent passwd --service ldap            # solo usuarios de LDAP
sudo pam-auth-update --enable mkhomedir # crear el home al primer login
```
