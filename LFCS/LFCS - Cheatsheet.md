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
sudo ss -ltunp                          # puertos escuchando (TCP y UDP) y qué proceso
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
sudo systemctl disable --now nginx      # pararlo y que no arranque solo
sudo systemctl restart nginx            # parar y arrancar (reload solo recarga la configuración)
systemctl is-active nginx; systemctl is-enabled nginx   # ¿está corriendo?; ¿arranca con el sistema?
sudo systemctl mask nginx               # que nada pueda arrancarlo (unmask)
systemctl cat nginx                     # ver la unit y sus overrides
sudo systemctl edit nginx               # override en /etc/systemd/system/nginx.service.d/
sudo systemctl daemon-reload            # tras editar units a mano
systemctl list-units --type=service --state=running   # servicios en marcha
systemctl list-dependencies nginx       # de qué units depende
systemctl show nginx -p LimitNOFILE     # límites que tiene aplicados
systemctl get-default                   # target con el que arranca el sistema
sudo systemctl set-default multi-user.target   # arrancar sin entorno gráfico
sudo shutdown -r +5 'Reinicio'          # reiniciar en 5 min avisando (shutdown -c cancela)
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
last; lastlog                           # historial de sesiones; último login de cada usuario
```

## Tareas programadas

```bash
crontab -e; crontab -l                  # editar; listar las del usuario actual
sudo crontab -u jane -e                 # editar las de otro usuario
# min hora día-mes mes día-semana  comando
*/10 * * * *   /usr/local/bin/check.sh  # cada 10 minutos
30 2 * * 1-5   /usr/local/bin/backup.sh # de lunes a viernes a las 2:30
# /etc/cron.d/backup lleva usuario:  30 2 * * * root /usr/local/bin/backup.sh
# /etc/anacrontab:  periodo(días)  retraso(min)  id  comando
at now + 30 minutes                     # tarea única: escribe los comandos y Ctrl+D
atq; atrm 3                             # ver las pendientes; borrar la número 3
systemctl list-timers                   # timers de systemd (OnCalendar=)
```

## Paquetes y repositorios

```bash
sudo apt update && sudo apt install nginx   # actualizar la lista de paquetes e instalar
sudo apt upgrade                        # actualizar todo lo instalado
sudo apt remove nginx; sudo apt purge nginx   # desinstalar; purge borra también la configuración
sudo apt autoremove                     # quitar dependencias que ya no hacen falta
apt show nginx; apt search --names-only nginx   # ficha del paquete; buscar por nombre
apt-cache policy nginx                  # versión instalada, candidata y repo
apt list --installed | grep nginx       # ¿está instalado?
dpkg -L nginx                           # ficheros que instaló
dpkg -S /usr/sbin/nginx                 # a qué paquete pertenece un fichero
dpkg -V nginx                           # verificar ficheros (sin salida = bien)
sudo apt install ./paquete.deb          # instalar un .deb local con sus dependencias
sudo apt-mark hold nginx                # no actualizarlo (unhold)
```

Repositorio de terceros: clave en `/etc/apt/keyrings/` (pasada por `gpg --dearmor`) y una línea `deb [signed-by=/etc/apt/keyrings/x.gpg] URL noble main` en `/etc/apt/sources.list.d/x.list`, luego `apt update`.

## Kernel

```bash
sysctl net.ipv4.ip_forward              # ver el valor actual de un parámetro
sudo sysctl -w net.ipv4.ip_forward=1                                 # ahora
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-fwd.conf    # persistente
sudo sysctl --system                    # recargar todos los ficheros de sysctl
uname -r; lsmod; modinfo nbd            # versión del kernel; módulos cargados; info de uno
sudo modprobe nbd; sudo modprobe -r nbd # cargar; descargar un módulo
echo 'blacklist nbd' | sudo tee /etc/modprobe.d/blacklist-nbd.conf   # que no se cargue automáticamente
sudo vim /etc/default/grub && sudo update-grub    # parámetros de arranque
```

## Recuperación

```bash
sudo fsck.ext4 -f -p /dev/vdb1          # revisar y reparar ext4, siempre desmontado
sudo xfs_repair /dev/vdb1               # reparar XFS, siempre desmontado
sudo mount -o remount,rw /              # volver a escritura si / arrancó en solo lectura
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
getenforce; sestatus                    # modo actual; estado detallado
sudo setenforce 0                       # permissive hasta reiniciar (1 = enforcing)
ls -Z /var/www; ps -eZ | grep nginx; id -Z   # contexto de ficheros; de procesos; el tuyo
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'   # regla persistente
sudo restorecon -Rv /web                # aplicar las reglas
sudo chcon -t httpd_sys_content_t f     # temporal: un relabel lo deshace
getsebool -a | grep httpd               # ver booleanos (permisos opcionales de la política)
sudo setsebool -P httpd_can_network_connect on   # dejar que el servidor web abra conexiones de red
sudo semanage port -a -t http_port_t -p tcp 8081   # permitir al servidor web escuchar en el 8081
sudo semanage port -l | grep http       # puertos permitidos por type
sudo ausearch -m avc -ts recent         # denegaciones recientes
sudo audit2why -a                       # por qué se denegó
# crear y cargar un módulo que permite lo denegado (revisa antes el .te)
sudo audit2allow -a -M mymod && sudo semodule -i mymod.pp
sudo semanage login -l; sudo semanage user -l   # qué usuario SELinux tiene cada login; roles de cada uno
sudo semanage login -a -s user_u pepe   # confinar a un usuario
```

Activarlo en Ubuntu: `sudo systemctl disable --now apparmor`, `sudo apt install selinux-basics selinux-policy-default auditd`, `sudo selinux-activate` y reiniciar (arranca en permissive).

## Contenedores (Docker)

```bash
docker pull nginx:1.27; docker images   # descargar una imagen; listar las locales
# crear y arrancar en segundo plano: 8080 del host → 80 del contenedor
docker run -d --name web -p 8080:80 --restart unless-stopped nginx
# bind mount: monta un directorio del host en solo lectura
docker run -d --name web2 -v /srv/html:/usr/share/nginx/html:ro nginx
docker ps -a                            # contenedores, también los parados
docker logs -f web; docker exec -it web bash   # seguir sus logs; abrir una shell dentro
docker stop web; docker start web       # parar; volver a arrancar
docker rm -f web; docker rmi nginx:1.27 # borrar el contenedor (aunque corra); luego la imagen
docker build -t me/web:1.0 .            # construir una imagen con el Dockerfile de este directorio
docker inspect web; docker volume create data   # configuración completa en JSON; crear un volumen
sudo usermod -aG docker $USER           # docker sin sudo (vuelve a entrar)
sudo systemctl enable --now docker      # arrancar Docker ahora y siempre (config: /etc/docker/daemon.json)
```

## Máquinas virtuales (libvirt)

```bash
virsh list --all                        # todas las VMs, también las apagadas
virsh start vm1; virsh shutdown vm1; virsh reboot vm1   # encender; apagado limpio; reiniciar
virsh destroy vm1                       # apagado forzado (no la borra)
virsh autostart vm1                     # arrancarla con el host (--disable para quitarlo)
virsh dominfo vm1                       # CPU, memoria, estado y autostart
# cambiar CPUs; memoria (desde el próximo arranque, sin pasar del máximo)
virsh setvcpus vm1 2 --config; virsh setmem vm1 2048M --config
virsh console vm1                       # consola serie de la VM (salir con Ctrl+])
virsh edit vm1; virsh define vm1.xml    # editar su XML; registrar una VM desde un XML
virsh undefine vm1 --remove-all-storage # borrar la VM y sus discos
# crear una VM a partir de una imagen de disco ya existente
virt-install --osinfo ubuntu24.04 --name vm1 --memory 1024 --vcpus 1 \
  --import --disk /var/lib/libvirt/images/noble.img --graphics none
```

# 4. Networking (25%)

Detalle en [[LFCS - Course summary#5. Dominio 2 · Networking (25%)|el resumen]].

## IPs y rutas

```bash
ip -c a; ip link; ip route; ip -6 route # IPs; interfaces; rutas IPv4; rutas IPv6
sudo ip link set enp0s8 up              # activar la interfaz
sudo ip addr add 10.0.0.40/24 dev enp0s8   # añadir una IP (temporal)
sudo ip route add 192.168.0.0/24 via 10.0.0.100   # ruta a una red a través de un gateway (temporal)
sudo ip route add default via 10.0.0.1  # gateway por defecto (temporal)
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
sudo netplan apply; sudo netplan get    # aplicar; ver la configuración resultante
```

## DNS, nombre y hora

```bash
resolvectl status; resolvectl query example.com   # DNS en uso; resolver un nombre
sudo vim /etc/systemd/resolved.conf     # DNS=1.1.1.1 → restart systemd-resolved
echo '10.0.0.5 db1' | sudo tee -a /etc/hosts   # nombre local, sin DNS
getent hosts db1                        # resolver como lo hace el sistema (incluye /etc/hosts)
sudo hostnamectl set-hostname srv1      # cambiar el nombre de la máquina
timedatectl                             # hora, zona horaria y si está sincronizada
sudo timedatectl set-timezone Europe/Madrid   # cambiar la zona horaria
sudo timedatectl set-ntp true           # activar la sincronización por NTP
timedatectl timesync-status             # servidor, offset, jitter
# /etc/systemd/timesyncd.conf → [Time] NTP=… → restart systemd-timesyncd
# con chrony: "server X iburst" en /etc/chrony/chrony.conf y chronyc sources
```

## Diagnóstico de red

```bash
ping -c 3 10.0.0.1                      # ¿responde? (3 paquetes)
tracepath 8.8.8.8                       # saltos hasta el destino
sudo ss -ltunp                          # puertos escuchando (TCP y UDP) y qué proceso
nc -zv 10.0.0.5 80                      # ¿puerto remoto abierto?
curl -I http://10.0.0.5                 # solo las cabeceras de la respuesta HTTP
ip -s link                              # errores por interfaz
dig example.com                         # consultar el DNS (paquete dnsutils)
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
ssh-keygen; ssh-copy-id jane@10.0.0.5   # crear un par de claves; copiar la pública al servidor
# permisos correctos: si son demasiado abiertos, SSH puede rechazarlos
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys ~/.ssh/config
ssh-keygen -R 10.0.0.5                  # borrar huella antigua
```

> [!warning] Ubuntu 24.04
> SSH arranca por socket: si cambias `Port` o `ListenAddress`, haz `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`. Revisa también `sshd_config.d/50-cloud-init.conf`, que puede reactivar `PasswordAuthentication`.

## Firewall, NAT y redirección

```bash
sudo ufw allow 22/tcp                   # permitir SSH, antes de activar el firewall
sudo ufw default deny incoming          # bloquear todo lo entrante que no esté permitido
sudo ufw enable; sudo ufw status verbose   # activar (también en el arranque); ver reglas
sudo ufw allow from 10.0.0.0/24 to any port 3306 proto tcp   # abrir un puerto solo a una red
sudo ufw insert 1 deny from 10.0.0.37   # bloquear una IP, la primera para que gane
sudo ufw status numbered; sudo ufw delete 2   # reglas numeradas; borrar la 2
```

```bash
# permitir que la máquina reenvíe paquetes entre redes
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-fwd.conf && sudo sysctl --system
# DNAT: lo que entra por enp1s0 al 8080 va a 192.168.0.5:80
sudo iptables -t nat -A PREROUTING -i enp1s0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.0.5:80
# Redirigir un puerto local: 80 → 8080 en la misma máquina
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
# NAT de salida
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o enp6s0 -j MASQUERADE
sudo iptables -t nat -L -n -v           # ver las reglas NAT con contadores
# guardar las reglas para que sobrevivan al reinicio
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
sudo ln -s /etc/nginx/sites-available/lb.conf /etc/nginx/sites-enabled/   # activar el sitio
sudo nginx -t && sudo systemctl reload nginx   # validar la configuración y recargar
```

# 5. Storage (20%)

Detalle en [[LFCS - Course summary#6. Dominio 3 · Storage (20%)|el resumen]].

## Particiones y sistemas de archivos

```bash
lsblk -f; sudo blkid                    # discos, FS y montaje; UUID y tipo de cada partición
sudo fdisk /dev/sdb                     # particionar: n nueva, t tipo (L lista), p ver, w escribir
sudo cfdisk /dev/sdb                    # lo mismo con menús
sudo partprobe                          # releer la tabla sin reiniciar
sudo mkfs.ext4 -L data /dev/sdb1        # formatear en ext4 con etiqueta (borra lo que haya)
sudo mkfs.xfs -L backup /dev/sdb2       # formatear en XFS (-f para sobrescribir)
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
findmnt /data                           # qué hay montado ahí y con qué opciones
sudo mount -o remount,ro /data          # cambiar opciones sin desmontar (aquí, solo lectura)
sudo mount --bind /srv/data /mnt/data   # el mismo árbol en dos sitios
```

## Swap

```bash
swapon --show                           # swap activa
sudo mkswap /dev/sdb3 && sudo swapon /dev/sdb3   # preparar una partición como swap y activarla
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress   # crear un fichero de 2 GB para swap
# protegerlo, prepararlo como swap y activarlo
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
sudo swapoff /swapfile                  # desactivarla, antes de borrar el fichero
```

## LVM

```bash
sudo pvcreate /dev/sdc /dev/sdd         # marcar los discos para LVM (PV)
sudo vgcreate vg1 /dev/sdc /dev/sdd     # juntarlos en un grupo (VG)
sudo lvcreate -L 2G -n data vg1         # crear un volumen (LV) de 2 GB (-l 100%FREE: todo lo libre)
sudo mkfs.ext4 /dev/vg1/data            # formatear el LV
sudo pvs; sudo vgs; sudo lvs            # listar PVs; VGs; LVs
sudo vgextend vg1 /dev/sde              # crecer el VG con un disco nuevo
sudo lvextend -r -L +1G vg1/data        # añadir 1 GB al LV (-r crece también el FS)
sudo lvreduce -r -L 1G vg1/data         # dejar el LV en 1 GB; solo ext4: XFS no se puede encoger
sudo vgreduce vg1 /dev/sde; sudo pvremove /dev/sde   # sacar un disco del VG; quitarle la marca de LVM
sudo lvremove vg1/data                  # borrar el LV y sus datos
sudo xfs_growfs /data; sudo resize2fs /dev/vg1/data   # crecer el FS a mano
```

## NFS, NBD y autofs

```bash
# Servidor NFS
sudo apt install nfs-kernel-server      # instalar el servidor NFS
# compartir el directorio con esa red en lectura y escritura
echo '/srv/share 10.0.0.0/24(rw,sync,no_subtree_check)' | sudo tee -a /etc/exports
sudo exportfs -r; sudo exportfs -v      # aplicar /etc/exports; ver lo compartido
# Cliente NFS
sudo apt install nfs-common             # instalar el cliente NFS
sudo mount 10.0.0.5:/srv/share /mnt/share   # montar el recurso remoto (temporal)

# NBD (cliente)
sudo modprobe nbd                       # cargar el módulo del kernel
sudo nbd-client -l 10.0.0.5             # exports disponibles
sudo nbd-client 10.0.0.5 -N partition2  # crea /dev/nbd0
sudo nbd-client -d /dev/nbd0            # desconectar (desmonta antes)

# autofs
sudo apt install autofs                 # monta solo al acceder y desmonta si no se usa
# /etc/auto.master:  /nfs  /etc/auto.nfs  --timeout=60
# /etc/auto.nfs:     share  -fstype=nfs4,rw  10.0.0.5:/srv/share
sudo systemctl restart autofs && ls /nfs/share   # aplicar; el ls provoca el montaje
```

## Rendimiento

```bash
sudo apt install sysstat                # trae iostat y pidstat
iostat -dh 1                            # qué disco está ocupado, cada segundo
pidstat -d 1                            # qué proceso lee o escribe
sudo dmsetup info /dev/dm-0             # qué LV es un dm-X
```

# 6. Essential Commands (20%)

Detalle en [[LFCS - Course summary#7. Dominio 4 · Essential Commands (20%)|el resumen]].

## Ficheros, enlaces y permisos

```bash
# copiar (-a conserva permisos y fechas); mover o renombrar; borrar un directorio
cp -a src/ dst/; mv a b; rm -r dir
ln file hard; ln -s /ruta/file soft; readlink -f soft   # enlace duro; simbólico; ver a dónde apunta
chmod 640 f; chmod u+x,g-w,o= f         # permisos en octal; en simbólico
sudo chown -R jane:dev dir/             # cambiar dueño y grupo, recursivo
chmod 4755 bin                          # SUID: se ejecuta como el dueño (s en el dueño)
chmod 2775 shared/                      # SGID: lo nuevo hereda el grupo
chmod 1777 public/                      # sticky: solo el dueño borra lo suyo
umask 027                               # permisos por defecto de lo nuevo
stat f                                  # permisos, dueño, inodo y fechas
```

## find

```bash
find /etc -type f -name '*.conf'        # ficheros por nombre
find / -iname 'felix*'                  # sin distinguir mayúsculas
find / -xdev -size +100M                # más de 100 MB en ese FS
find /var -mmin -5                      # modificado hace menos de 5 min (-mtime en días)
find / -user jane -group dev            # por dueño y grupo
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
cut -d: -f1,7 /etc/passwd               # campos 1 y 7 separados por ":" (usuario y shell)
sort -n -k2 f; sort f | uniq -c | sort -rn    # ordenar; contar repetidos
wc -l f; head -n 20 f; tail -n 20 f; diff a b   # contar líneas; primeras 20; últimas 20; diferencias
# salida y errores por separado; juntos; añadir al final; ver y guardar a la vez
cmd > out 2> err; cmd &> todo; cmd >> append; cmd 2>&1 | tee log
```

## Archivar y copiar

```bash
tar czf backup.tar.gz dir/              # crear: z gzip, j bzip2, J xz
tar tf backup.tar.gz                    # ver el contenido
tar xf backup.tar.gz -C /tmp/           # extraer en otro sitio
gzip -k f; gunzip f.gz; xz f; unxz f.xz # comprimir (-k conserva el original) y descomprimir
zip -r a.zip dir/; unzip a.zip          # comprimir un directorio; extraer
rsync -a dir/ jane@10.0.0.5:/backup/dir/   # sincronizar: solo copia lo que cambió
scp -r dir/ jane@10.0.0.5:/tmp/         # copiar un directorio por SSH
sudo dd if=/dev/sdb of=disk.img bs=1M status=progress   # imagen completa de un disco (if origen, of destino)
```

## Git

```bash
git config --global user.name "Alex"; git config --global user.email "alex@x.com"   # autor de tus commits
git init; git clone URL                 # crear un repo; copiar uno remoto
git status; git add f; git commit -m "msg"   # ver cambios; prepararlos (staging); guardarlos
git log --oneline; git diff; git show HASH   # historial; cambios sin preparar; ver un commit
git branch dev; git checkout dev        # crear rama; cambiar a ella (en un paso: git switch -c dev)
git checkout main && git merge dev      # traer dev a main
git remote add origin URL; git remote -v   # asociar un remoto; ver los que hay
git push -u origin main; git pull       # subir (-u recuerda el destino); bajar y fusionar
git reset f                             # sacar del staging
git rm f                                # borrar del disco y del índice
```

## Certificados SSL

```bash
# Autofirmado + clave sin cifrar, 365 días
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout k.key -out c.crt -subj "/CN=example.com"
# Clave + CSR para una CA
openssl req -newkey rsa:2048 -nodes -keyout k.key -out r.csr -subj "/CN=example.com"
openssl req -in r.csr -noout -text      # leer un CSR
openssl x509 -in c.crt -noout -text     # leer un certificado entero
openssl x509 -in c.crt -noout -subject -issuer -dates   # solo titular, emisor y caducidad
openssl verify -CAfile ca.crt c.crt     # ¿lo firmó esa CA?
# ver el certificado que presenta un servidor
openssl s_client -connect example.com:443 -servername example.com
```

## Disco lleno y servicios que no arrancan

```bash
df -h; df -i                            # ¿espacio o inodos?
sudo du -xh --max-depth=1 / | sort -h   # qué directorio ocupa más
sudo lsof +L1                           # borrados pero abiertos: reinicia ese servicio
sudo journalctl --vacuum-size=200M; sudo apt clean   # reducir los logs a 200 MB; vaciar la caché de apt
systemctl status x; journalctl -u x -e  # por qué falla
sudo ss -ltnp | grep :80                # ¿puerto ocupado?
systemctl show x -p User -p LimitNOFILE -p MemoryMax   # usuario y límites con los que corre
```

# 7. Users and Groups (10%)

Detalle en [[LFCS - Course summary#8. Dominio 5 · Users and Groups (10%)|el resumen]].

## Usuarios y grupos

```bash
# crear con home, shell, grupo extra y UID (adduser jane es interactivo)
sudo useradd -m -s /bin/bash -G dev -u 1500 jane
sudo useradd -r -s /usr/sbin/nologin svc           # cuenta de sistema
sudo passwd jane                        # poner o cambiar su contraseña
sudo usermod -aG docker jane            # añadir a un grupo (sin -a lo saca de los demás)
sudo usermod -g dev jane                # grupo primario
sudo usermod -s /bin/zsh -d /home/j -m jane    # shell; home moviendo el contenido
sudo usermod -l janet jane              # renombrar
sudo usermod -L jane; sudo usermod -U jane     # bloquear / desbloquear
sudo userdel -r jane                    # con su home
sudo chage -l jane                      # ver las caducidades
sudo chage -d 0 jane                    # obligar a cambiar la contraseña al entrar
sudo chage -M 90 -E 2027-12-31 jane     # máx. 90 días; caduca la cuenta
sudo groupadd dev; sudo groupmod -n devs dev; sudo groupdel devs   # crear; renombrar; borrar un grupo
sudo gpasswd -a jane dev; sudo gpasswd -d jane dev   # meter; sacar a un usuario del grupo
# UID y grupos; solo grupos; su línea de passwd; miembros del grupo
id jane; groups jane; getent passwd jane; getent group dev
```

## sudo

```bash
sudo visudo -f /etc/sudoers.d/jane      # editar sudoers validando la sintaxis; líneas de ejemplo:
# jane   ALL=(ALL) ALL
# %dev   ALL=(ALL) NOPASSWD: /usr/bin/systemctl
sudo -l; sudo -iu jane; sudo -u jane cmd   # qué puedes hacer con sudo; shell como jane; un comando como jane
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
setfacl -m g:dev:rx f                   # dar permisos a un grupo
setfacl -R -m u:jane:rwx dir/           # recursivo
setfacl -d -m g:dev:rwx dir/            # por defecto para lo que se cree dentro
setfacl -x u:jane f; setfacl -b f       # quitar una entrada; quitar todas
getfacl f                               # un + en ls -l indica que tiene ACL
sudo chattr +i f; sudo chattr +a log    # inmutable; solo añadir
lsattr f                                # ver los atributos
```

## LDAP

```bash
sudo apt install libnss-ldapd           # el asistente pide URI, base y servicios
# /etc/nslcd.conf:     uri ldap://10.0.0.20/   base dc=example,dc=com
# /etc/nsswitch.conf:  passwd: files systemd ldap   (también group y shadow)
sudo systemctl restart nslcd            # aplicar los cambios de nslcd.conf
getent passwd --service ldap            # solo usuarios de LDAP
sudo pam-auth-update --enable mkhomedir # crear el home al primer login
```
