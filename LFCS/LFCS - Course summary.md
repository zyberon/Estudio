---
tags: [lfcs, linux, sysadmin, summary]
---

# Linux Foundation Certified System Administrator (LFCS)

Resumen del Prep Course de KodeKloud ordenado por los dominios del examen y completado con el temario oficial de la Linux Foundation y las man pages en lo que el curso no cubre.

[[#1. Qué es el LFCS|Qué es]] · [[#2. Formato y entorno del examen|Formato]] · [[#3. Dominios y pesos|Dominios]] · [[#4. Dominio 1 · Operations Deployment (25%)|Operations]] · [[#5. Dominio 2 · Networking (25%)|Networking]] · [[#6. Dominio 3 · Storage (20%)|Storage]] · [[#7. Dominio 4 · Essential Commands (20%)|Essential Commands]] · [[#8. Dominio 5 · Users and Groups (10%)|Users and Groups]] · [[#9. Estructura del curso de KodeKloud|Curso]] · [[#10. Plan de estudio|Plan]]

Notas propias basadas en las notas públicas de las lecciones del curso (notes.kodekloud.com), en la ficha y las instrucciones oficiales del examen y en las man pages. Los comandos son los de Ubuntu (`apt`, `netplan`, `ufw`), que es la distro que usa el curso. Las secciones marcadas con *(no está en el curso)* salen de la documentación oficial. Diagramas hechos para este resumen.

# 1. Qué es el LFCS

El LFCS es la certificación de administración de sistemas Linux de la Linux Foundation. Demuestra que sabes gestionar un servidor desde la terminal: servicios, red, almacenamiento, usuarios y seguridad. No tiene requisitos previos.

Es un examen práctico: no hay preguntas tipo test, sino tareas que resuelves en máquinas reales y que se corrigen por cómo queda el sistema al final.

Este resumen sigue el [Prep Course - Linux Foundation Certified System Administrator (LFCS) de KodeKloud](https://kodekloud.com/courses/linux-foundation-certified-system-administrator-lfcs), impartido por Jeremy Morgan y Alexandru Andrei: 73 lecciones en 7 secciones. Según [Course Structure](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Introduction/Course-Structure/page.md), el curso es un 30% de vídeo, un 60% de labs y un 10% de exámenes de prueba, con unas 30 horas de labs.

# 2. Formato y entorno del examen

Datos de la [ficha oficial](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/) y de las [instrucciones del examen](https://docs.linuxfoundation.org/tc-docs/certification/instructions-lfcs-and-lfce).

| Dato | Valor |
| --- | --- |
| Duración | 2 horas |
| Tareas | Entre 17 y 20, todas prácticas en la línea de comandos |
| Nota de corte | 67% |
| Modalidad | Online y supervisado (plataforma Bridge y Secure Browser de PSI) |
| Distribución | La Linux Foundation no la indica; el curso trabaja con Ubuntu 24.04 |
| Recursos permitidos | Man pages, la documentación instalada en `/usr/share` (incluida `/usr/share/doc`) y los paquetes de la distro |
| Validez | 2 años |
| Precio | 445 $, con una repetición y dos simulacros de Killer.sh de 36 h incluidos |
| Plazo | 12 meses desde la compra para hacerlo |

El curso indica 395 $, que es el precio antiguo; el de la ficha oficial es 445 $.

## Cómo se trabaja en el examen

- Cada tarea indica en qué host hacerla. Entras con `ssh <host>`, trabajas allí y vuelves a la máquina base con `exit`. No se puede encadenar un ssh dentro de otro.
- Con `sudo -i` tienes root en cualquier host; también puedes usar `sudo` en cada comando.
- Los hosts traen vim, nano, emacs, git y sudo. La máquina base no.
- Copiar y pegar en la terminal: Ctrl+Shift+C y Ctrl+Shift+V (o botón derecho).
- Usa Ctrl+Alt+W en lugar de Ctrl+W, que cierra la pestaña de Chrome.
- La tecla Insert está desactivada: en vim entra en modo inserción con `i`.

> [!warning] Lo que te puede costar el examen
> No reinicies la máquina `base` (no reinicia el entorno), no mates el proceso `certerminal` y no bloquees los puertos 8080/tcp, 4505/tcp ni 4506/tcp con el firewall.

> [!tip] Consejo práctico
> Como se corrige el estado final, deja los cambios persistentes salvo que la tarea diga lo contrario: `systemctl enable`, fstab, netplan, `/etc/sysctl.d/`, `setsebool -P`… Un cambio que solo vive hasta el siguiente reinicio puede no contar.

# 3. Dominios y pesos

Operations Deployment y Networking pesan lo mismo (25%) y juntos son la mitad del examen. Competencias de la ficha oficial.

| Dominio | Peso | Competencias oficiales | Sección del curso |
| --- | --- | --- | --- |
| Operations Deployment | 25% | Parámetros del kernel (persistentes y no); diagnosticar y gestionar procesos y servicios; programar tareas; buscar, instalar, validar y mantener paquetes y repositorios; recuperarse de fallos de hardware, sistema o sistema de archivos; VMs con libvirt; motores de contenedores; MAC con SELinux | Operations Deployment |
| Networking | 25% | IPv4, IPv6 y resolución de nombres; hora con servidores NTP; monitorizar y diagnosticar la red; servidor y cliente OpenSSH; filtrado de paquetes, redirección de puertos y NAT; rutas estáticas; bridge y bonding; reverse proxies y balanceadores | Networking |
| Storage | 20% | LVM; sistema de archivos virtual; crear, gestionar y reparar sistemas de archivos; sistemas de archivos remotos y dispositivos de bloque en red; swap; automontaje; rendimiento del almacenamiento | Storage |
| Essential Commands | 20% | Git básico; crear, configurar y diagnosticar servicios; rendimiento del sistema y servicios; restricciones de aplicaciones y servicios; problemas de espacio en disco; certificados SSL | Essential Commands (los servicios, en Operations Deployment) |
| Users and Groups | 10% | Cuentas y grupos locales; perfiles de entorno personales y del sistema; límites de recursos; ACLs; cuentas de LDAP | Users and Groups (las ACLs, en Storage) |

El curso cubre casi todo el temario. Lo que no tiene lección propia (rutas estáticas, diagnóstico de red, automontaje, sistema de archivos virtual, espacio en disco, restricciones de servicios y timers de systemd) lo he completado con las man pages y va marcado como *(no está en el curso)*.

# 4. Dominio 1 · Operations Deployment (25%)

Es el dominio más amplio: arranque, servicios, procesos, logs, tareas programadas, paquetes, kernel, SELinux, contenedores y máquinas virtuales. Basado en la sección Operations Deployment del curso.

## Arrancar, reiniciar y apagar

Lección: [Boot Reboot and Shutdown a System Safely](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Boot-Reboot-and-Shutdown-a-System-Safely/page.md).

```bash
sudo systemctl reboot
sudo systemctl poweroff
sudo systemctl reboot --force      # como pulsar reset: último recurso
sudo shutdown 02:00                # apagar a las 02:00
sudo shutdown +15                  # apagar dentro de 15 minutos
sudo shutdown -r 02:00             # reiniciar a las 02:00
sudo shutdown -r +1 'Reinicio para actualizar el kernel'   # avisa a los usuarios conectados
sudo shutdown -c                   # cancelar un apagado programado
```

- `--force` no cierra los programas de forma ordenada y puede perder datos; si uno no basta, se puede repetir.
- En servidores, programa el reinicio fuera de horas punta y usa el mensaje para que los usuarios guarden su trabajo.

## Targets (modos de arranque)

Lección: [Boot or Change System Into Different Operating Modes](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Boot-or-Change-System-Into-Different-Operating-Modes-Optional/page.md).

| Target | Qué arranca |
| --- | --- |
| `graphical.target` | Escritorio con login gráfico |
| `multi-user.target` | Consola de texto con red y varios usuarios; lo normal en servidores |
| `rescue.target` | Servicios esenciales y una shell de root, para mantenimiento |
| `emergency.target` | Lo mínimo, con la raíz en solo lectura, para cuando lo demás falla |

```bash
systemctl get-default                            # target por defecto
sudo systemctl set-default multi-user.target     # se aplica en el próximo arranque
sudo systemctl isolate graphical.target          # cambia ahora, sin tocar el default
```

El default es el enlace simbólico `/etc/systemd/system/default.target`, que `set-default` reescribe.

> [!important] Punto de examen
> Para entrar en `rescue` o `emergency` root tiene que tener contraseña. Si el sistema no arranca, desde GRUB puedes añadir `systemd.unit=rescue.target` a la línea del kernel *(no está en el curso)*.

## Servicios con systemd

Lección: [Manage Startup Process and Services](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Manage-Startup-Process-and-Services-In-Services-Configuration/page.md).

systemd arranca y vigila los servicios. Cada componente se describe en una *unit* (service, socket, timer, mount…).

| Comando | Qué hace |
| --- | --- |
| `systemctl status ssh` | Estado, si está habilitado, PID y últimas líneas de log |
| `systemctl cat ssh` | Muestra el fichero de la unit |
| `sudo systemctl start` / `stop ssh` | Arranca o para ahora |
| `sudo systemctl restart ssh` | Para y arranca (aplica la configuración) |
| `sudo systemctl reload ssh` | Relee la configuración sin cortar sesiones |
| `sudo systemctl enable --now ssh` | Lo habilita al arrancar y lo arranca ya |
| `sudo systemctl disable --now ssh` | Lo para y lo quita del arranque |
| `systemctl is-enabled ssh` | ¿Arranca con el sistema? |
| `sudo systemctl mask` / `unmask atd` | Bloquea cualquier arranque, incluso por dependencia |
| `systemctl list-units --type service --all` | Lista todos los servicios |
| `systemctl list-dependencies` | Árbol de dependencias |

- Las units del paquete están en `/lib/systemd/system/`; las tuyas y las modificaciones, en `/etc/systemd/system/`.
- El nombre cambia según la distro (`ssh` en Ubuntu, `sshd` en Red Hat; `apache2` frente a `httpd`). Si dudas, usa `list-units`.

> [!important] Punto de examen
> `stop` no sobrevive a un reinicio si el servicio está `enabled`, y `enable` no lo arranca ahora. Para "que funcione y siga funcionando", `enable --now`.

## Crear un servicio

Lección: [Create systemd Services](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Create-systemd-Services/page.md).

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target auditd.service

[Service]
ExecStartPre=/bin/echo "Systemd is preparing to start MyApp"
ExecStart=/usr/local/bin/myapp.sh
KillMode=process
Restart=always
RestartSec=1
Type=simple

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload          # después de cada cambio en una unit
sudo systemctl enable --now myapp.service
journalctl -u myapp.service -f        # seguir sus logs
```

- `After=` ordena el arranque; `ExecStartPre` se ejecuta antes de `ExecStart`.
- `Restart=always` lo reinicia aunque salga bien; `on-failure`, solo si falla. `RestartSec` evita bucles de reinicio muy rápidos.
- `WantedBy=multi-user.target` es lo que hace que `enable` lo meta en el arranque.
- Más opciones en `man systemd.service`, `man systemd.unit`, `man systemd.exec` y `man systemd.kill`.

## Procesos

Lección: [Diagnose and Manage Processes](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Diagnose-and-Manage-Processes/page.md).

```bash
ps aux                  # todos los procesos con %CPU, %MEM y comando
ps l                    # formato largo, incluye la columna NI (niceness)
ps u -U jeremy          # procesos de un usuario
top                     # vista en vivo (q para salir)
pgrep -a syslog         # PID y línea de comando por nombre
nice -n 11 bash         # arrancar con niceness 11
sudo renice 7 12238     # cambiar la niceness de un PID
kill -l                 # lista de señales
kill -s SIGHUP 1457     # enviar una señal
pkill -KILL bash        # señal por nombre (comprueba antes con pgrep -a)
sudo lsof -p 679        # ficheros y sockets abiertos por un PID
```

- La niceness va de -20 (más prioridad) a 19 (menos). Un usuario normal solo puede subirla; bajarla requiere root.
- Trabajos de la shell: `comando &` lo lanza en segundo plano, Ctrl+Z lo suspende, `jobs` los lista, `fg` lo trae al frente y `bg` lo reanuda detrás.

| Señal | Efecto |
| --- | --- |
| `SIGHUP` (1) | Muchos demonios recargan su configuración |
| `SIGTERM` (15) | Parada ordenada; es la que envía `kill` por defecto |
| `SIGKILL` (9) | Mata sin dejar limpiar; no se puede capturar |
| `SIGSTOP` / `SIGCONT` | Pausa y reanuda; `SIGSTOP` tampoco se puede capturar |

Primero `SIGTERM` y solo si no responde `SIGKILL`.

## Logs

Lección: [Locate and Analyze System Log Files](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Locate-and-Analyze-System-Log-Files/page.md).

| Fichero | Contenido |
| --- | --- |
| `/var/log/auth.log` | Logins por SSH, uso de sudo, cambios de contraseña |
| `/var/log/syslog` | Mensajes generales del sistema, cron, systemd |
| `/var/log/kern.log` | Mensajes del kernel (también `dmesg`) |
| `/var/log/journal/` | Journal persistente; si no existe, `sudo mkdir /var/log/journal` |

```bash
tail -F /var/log/auth.log | grep sudo   # seguir un log filtrando (-F sigue tras la rotación)
journalctl -u ssh.service               # logs de un servicio
journalctl -e                           # salta al final
journalctl -f                           # en vivo
journalctl -p err                       # prioridad err o más grave
journalctl -p info -g '^b'              # prioridad + regex en el mensaje
journalctl -S 01:00 -U 02:00            # ventana de tiempo (since/until)
journalctl -b 0                         # arranque actual; -b -1 el anterior
journalctl /usr/bin/sudo                # entradas de un ejecutable concreto
last                                    # historial de logins
lastlog                                 # último login de cada usuario
```

Prioridades, de más a menos grave: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`. Los logs rotados acaban en `.1`, `.2.gz`…; para buscar en los comprimidos, `zgrep`.

## Tareas programadas

Lección: [Schedule Tasks to Run at a Set Date and Time](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Schedule-Tasks-to-Run-at-a-Set-Date-and-Time/page.md).

**cron**, para tareas que se repiten:

```text
┌───────── minuto (0-59)
│ ┌─────── hora (0-23)
│ │ ┌───── día del mes (1-31)
│ │ │ ┌─── mes (1-12)
│ │ │ │ ┌─ día de la semana (0-6, domingo = 0 o 7)
│ │ │ │ │
35 6 * * *   /usr/bin/backup.sh     # todos los días a las 6:35
0 3 * * 0    /usr/bin/backup.sh     # domingos a las 3:00
0 3 15 * *   /usr/bin/backup.sh     # el día 15 de cada mes a las 3:00
0 */4 * * *  /usr/bin/backup.sh     # cada 4 horas
```

- `*` cualquiera, `,` lista, `-` rango, `/` paso. Valida expresiones en crontab.guru.
- `crontab -e`, `-l` y `-r` editan, listan y borran las tuyas; `sudo crontab -e -u jane` gestiona las de otro usuario.
- `/etc/crontab` lleva un campo extra con el usuario. Mejor no tocarlo: las actualizaciones pueden sobrescribirlo.
- También vale dejar un script ejecutable en `/etc/cron.hourly`, `cron.daily`, `cron.weekly` o `cron.monthly`.
- cron tiene un entorno mínimo: usa rutas completas a los comandos (las sacas con `which`).

**anacron**, para equipos que no están siempre encendidos: si se apagó y no ejecutó una tarea, la hace al volver.

```text
# /etc/anacrontab:  periodo(días)  retraso(min)  id  comando
1          10   test_job    /usr/bin/touch /root/anacron_ran
@monthly   15   month_job   /usr/bin/backup.sh
```

Comprueba la sintaxis con `anacron -T`. Referencia: `man 5 anacrontab`.

**at**, para tareas de una sola vez (`sudo apt install at`):

```bash
at '15:00'                # escribes los comandos y terminas con Ctrl+D
at 'now + 30 minutes'
at 'August 20 2024'
atq                       # lista
at -c 3                   # ver qué hará el trabajo 3
atrm 3                    # borrarlo
```

**Timers de systemd** *(no está en el curso)*: la alternativa moderna a cron. El timer activa el servicio del mismo nombre.

```ini
# /etc/systemd/system/backup.timer   (lanza backup.service)
[Timer]
OnCalendar=*-*-* 03:00
Persistent=true

[Install]
WantedBy=timers.target
```

Se activa con `sudo systemctl enable --now backup.timer` y se revisa con `systemctl list-timers`.

## Paquetes y repositorios

Lecciones: [Manage Software with the Package Manager](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Manage-Software-with-the-Package-Manager/page.md), [Configure the Repositories of Package Manager](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Configure-the-Repositories-of-Package-Manager/page.md) e [Install Software by Compiling Source Code](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Install-Software-by-Compiling-Source-Code/page.md).

```bash
sudo apt update                      # refresca el índice; no instala nada
sudo apt upgrade                     # actualiza lo instalado
sudo apt install nginx
apt show nginx                       # versión, dependencias, descripción
apt search --names-only nginx        # con varios términos, deben cumplirse todos
sudo apt remove nginx                # deja las dependencias
sudo apt autoremove nginx            # se lleva también las que sobran
dpkg --listfiles nginx               # (-L) ficheros que instaló un paquete
dpkg --search /usr/sbin/nginx        # (-S) a qué paquete pertenece un fichero
```

**Repositorios.** En Ubuntu 24.04 los oficiales están en `/etc/apt/sources.list.d/ubuntu.sources`, con formato DEB822:

| Campo | Significado |
| --- | --- |
| `Types` | `deb` (paquetes binarios) |
| `URIs` | Mirror desde el que se descarga |
| `Suites` | Versión: `noble`, `noble-updates`, `noble-backports`, `noble-security` |
| `Components` | `main` (libre, con soporte), `restricted`, `universe` (libre, de la comunidad), `multiverse` (no libre) |
| `Signed-By` | Keyring con el que se verifican los paquetes |

Añadir un repositorio de terceros (ejemplo de Docker):

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o docker.key
gpg --dearmor docker.key                       # genera docker.key.gpg (binario)
sudo mv docker.key.gpg /etc/apt/keyrings/
echo "deb [signed-by=/etc/apt/keyrings/docker.key.gpg] https://download.docker.com/linux/ubuntu noble stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
```

PPAs: `sudo add-apt-repository ppa:graphics-drivers/ppa`; `--list` las muestra y `--remove ppa:…` las quita. Se encarga de la clave y del `apt update`.

> [!tip] Un repositorio por fichero
> Cada repo de terceros en su propio fichero de `sources.list.d/`: para desactivarlo basta con borrarlo o renombrarlo. Tras cualquier cambio, `sudo apt update`. Si da error de firma, revisa que la clave exista en la ruta de `signed-by`.

**Compilar desde el código fuente** (ejemplo de htop): lee el README para saber las dependencias.

```bash
git clone https://github.com/htop-dev/htop.git && cd htop
sudo apt install libncursesw5-dev autotools-dev autoconf automake build-essential
./autogen.sh           # genera el script configure
./configure            # --help muestra las opciones
make                   # compila; make clean para empezar de cero
sudo make install      # lo copia a /usr/local/bin, que ya está en el PATH
```

Lo compilado no lo gestiona apt: las actualizaciones corren de tu cuenta.

## Parámetros del kernel

Lección: [Change Kernel Runtime Parameters](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Change-Kernel-Runtime-Parameters-Persistent-and-Non-Persistent/page.md).

```bash
sudo sysctl -a | grep vm                                   # ver parámetros (vm., net., fs.)
sudo sysctl vm.swappiness                                  # ver uno
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1        # cambiarlo ahora (no persistente)
echo 'vm.swappiness=20' | sudo tee /etc/sysctl.d/swap-less.conf   # persistente
sudo sysctl -p /etc/sysctl.d/swap-less.conf                # aplicar ese fichero ya
sudo sysctl --system                                       # aplicar todos los ficheros
```

- Persistente: un fichero `.conf` en `/etc/sysctl.d/` con líneas `clave=valor`. `/etc/sysctl.conf` también funciona, pero las actualizaciones pueden sobrescribirlo.
- El fichero se aplica en el arranque; para que afecte a la sesión actual hay que cargarlo con `sysctl -p` o `--system`.
- Formato de los ficheros en `man sysctl.d`.

> [!important] Punto de examen
> "Persistente" significa que sobrevive a un reinicio, así que va en `/etc/sysctl.d/`. "No persistente" significa `sysctl -w`. Si te piden las dos cosas, haz ambas.

## Verificar recursos y recuperarse de fallos

Lección: [Verify Integrity and Availability of Resources and Processes](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Verify-Integrity-and-Availability-of-Resources-and-Processes/page.md).

```bash
df -h                               # espacio por sistema de archivos (tmpfs vive en memoria)
du -sh /usr/                        # tamaño total de un directorio
free -h                             # memoria: mira "available", no "free"
uptime                              # carga a 1, 5 y 15 min; compárala con el número de cores
sudo xfs_repair -v /dev/vdb1        # reparar XFS (el habitual en Red Hat)
sudo fsck.ext4 -v -f -p /dev/vdb2   # reparar ext4 (el habitual en Ubuntu)
systemctl list-dependencies         # árbol de units: verde activo, blanco inactivo
journalctl -u atd.service           # por qué falló un servicio
```

- `fsck.ext4`: `-f` fuerza la comprobación aunque esté limpio y `-p` arregla solo lo seguro.
- La memoria en caché se libera cuando hace falta: poco `free` y mucho `available` es normal.

> [!warning] Desmonta antes de reparar
> `fsck` y `xfs_repair` se ejecutan con el sistema de archivos desmontado; sobre uno montado lo puedes corromper. Comprueba bien el dispositivo antes.

## SELinux

Lecciones: [List and Identify SELinux File and Process Contexts](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/List-and-Identify-SELinux-File-and-Process-Contexts/page.md) y [Create and Enforce MAC Using SELinux](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Create-and-Enforce-MAC-Using-SELinux/page.md).

SELinux añade control de acceso obligatorio (MAC) sobre los permisos normales: cada fichero y proceso lleva una etiqueta `usuario:rol:tipo:nivel`, como `unconfined_u:object_r:user_home_t:s0`. Lo que más importa es el **tipo**: un proceso en el dominio `sshd_t` solo puede tocar lo que la política le permite, así que si lo comprometen el daño queda contenido.

```bash
ls -Z /usr/sbin/sshd            # contexto de un fichero (sshd_exec_t)
ps -eZ | grep sshd_t            # contexto de los procesos (también ps axZ)
id -Z                           # tu contexto
getenforce                      # Enforcing, Permissive o Disabled
sestatus                        # estado completo
sudo semanage login -l          # usuario de Linux → usuario de SELinux
```

| Modo | Qué hace |
| --- | --- |
| Enforcing | Bloquea lo que la política no permite y lo registra |
| Permissive | Solo registra (útil para preparar políticas) |
| Disabled | Apagado |

**Activarlo en Ubuntu**, que trae AppArmor por defecto:

```bash
sudo systemctl disable --now apparmor.service
sudo apt install policycoreutils selinux-utils selinux-basics selinux-policy-default auditd
sudo selinux-activate      # añade security=selinux a GRUB y crea /.autorelabel
sudo reboot                # el primer arranque reetiqueta todo el disco
sestatus                   # arranca en permissive
```

**Cambiar etiquetas:**

```bash
sudo chcon -t httpd_sys_content_t /var/www/index.html      # temporal: un relabel lo deshace
sudo chcon --reference=/var/log/dmesg /var/log/auth.log    # copiar la etiqueta de otro fichero
sudo semanage fcontext --add --type httpd_sys_content_t '/var/www(/.*)?'   # regla persistente
sudo restorecon -Rv /var/www/                              # aplicar las reglas por defecto
```

**Booleans, puertos y políticas:**

```bash
getsebool -a | grep virt_use_nfs
sudo setsebool -P virt_use_nfs 1                            # -P lo hace persistente
sudo semanage port --list
sudo semanage port --add --type ssh_port_t --proto tcp 2222    # sshd en el 2222
sudo audit2why --all | less                                 # explicar las denegaciones (AVC)
sudo audit2allow --all -M mymodule                          # genera mymodule.te y mymodule.pp
sudo semodule -i mymodule.pp                                # cargar el módulo
sudo setenforce 1                                           # enforcing hasta el reinicio
```

Para que sea permanente, `SELINUX=enforcing` en `/etc/selinux/config`.

> [!important] Punto de examen
> `chcon` no sobrevive a un relabel: para que dure, `semanage fcontext` + `restorecon`. `setsebool` sin `-P` se pierde al reiniciar. Y si un servicio no arranca en un puerto nuevo, falta `semanage port --add`.

## Contenedores (Docker)

Lección: [Create and Manage Containers](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Create-and-Manage-Containers/page.md).

| Comando | Para qué |
| --- | --- |
| `docker pull nginx:1.22.1` | Descargar una imagen |
| `docker images` | Imágenes locales |
| `docker run -d -p 8080:80 --name mywebserver nginx` | Crear y arrancar un contenedor (puerto 8080 del host → 80 del contenedor) |
| `docker ps` / `docker ps --all` | Contenedores en marcha / todos |
| `docker start` / `stop mywebserver` | Arrancar o parar uno existente |
| `docker rm mywebserver` | Borrar un contenedor |
| `docker rmi nginx:1.22.1` | Borrar una imagen |
| `docker build -t jeremy/customnginx:1.0 .` | Construir una imagen desde un Dockerfile |
| `docker logs` / `docker exec -it mywebserver bash` | Ver logs / entrar en el contenedor *(no está en el curso)* |

Políticas de reinicio con `--restart`: `no` (por defecto), `on-failure`, `always` y `unless-stopped`.

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

`RUN` ejecuta comandos al construir; `CMD` fija el comando por defecto (se puede sustituir); `ENTRYPOINT`, el que se ejecuta siempre.

- "Permission denied" en el socket de Docker: usa `sudo` o mete al usuario en el grupo `docker` y vuelve a iniciar sesión.
- No puedes borrar una imagen que usa un contenedor: primero `docker rm`. Indica el tag para no borrar otra.
- Para que el motor arranque con el sistema: `sudo systemctl enable --now docker`.

## Máquinas virtuales (libvirt)

Lecciones: [Manage and Configure Virtual Machines](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Manage-and-Configure-Virtual-Machines/page.md), [Create and Boot a Virtual Machine](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Create-and-Boot-a-Virtual-Machine/page.md) e [Installing an Operating System on a Virtual Machine](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Installing-an-Operating-System-on-a-Virtual-Machine/page.md).

QEMU emula el hardware, KVM lo acelera desde el kernel y libvirt lo gestiona; `virsh` es su herramienta de terminal. En libvirt una VM se llama *dominio*. Se instala todo con `sudo apt install virt-manager`.

| Comando | Qué hace |
| --- | --- |
| `virsh define testmachine.xml` | Crea o actualiza un dominio desde XML |
| `virsh list --all` | Todas las VMs, también las apagadas |
| `virsh start` / `reboot` / `shutdown NAME` | Arrancar, reiniciar o apagar de forma ordenada |
| `virsh reset NAME` | Reset en caliente |
| `virsh destroy NAME` | Apagado forzado (no borra la VM) |
| `virsh undefine NAME --remove-all-storage` | Borra la definición y sus discos |
| `virsh autostart NAME` / `--disable` | Arrancar con el host |
| `virsh dominfo NAME` | CPUs, memoria, estado, autostart |
| `virsh setvcpus NAME 2 --config` | vCPUs para el próximo arranque (`--maximum` sube el tope) |
| `virsh setmem NAME 2048M --config` | Memoria para el próximo arranque |
| `virsh console NAME` | Consola de texto (salir con Ctrl+]) |
| `virsh edit NAME` | Editar el XML *(no está en el curso)* |

Crear una VM desde una imagen cloud (ya trae el sistema):

```bash
qemu-img info noble.img                 # formato y tamaño
qemu-img resize noble.img 10G           # luego hay que crecer el FS dentro del invitado
sudo cp noble.img /var/lib/libvirt/images/
virt-install --osinfo list              # identificadores de SO (ubuntu24.04…)
virt-install --osinfo ubuntu24.04 --name ubuntu1 --memory 1024 --vcpus 1 \
  --import --disk /var/lib/libvirt/images/noble.img \
  --graphics none --cloud-init root-password-generate=on
```

Instalar un sistema desde cero: sin `--import`, con un disco nuevo y el instalador en `--location`.

```bash
virt-install --osinfo debian12 --name debian1 --memory 1024 --vcpus 1 \
  --disk size=10 --location /var/lib/libvirt/boot/debian12-netinst.iso \
  --graphics none --extra-args "console=ttyS0"
```

- `--location` acepta una ISO o una URL del mirror. `console=ttyS0` saca el instalador por la consola serie.
- La contraseña generada por cloud-init solo aparece una vez en la salida: apúntala.
- Si no reconoce el SO: `--osinfo detect=on,require=off` o el genérico `linux2022`.

## Scripts de mantenimiento

Lección: [Use Scripting to Automate System Maintenance Tasks](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Operations-Deployment/Use-Scripting-to-Automate-System-Maintenance-Tasks/page.md).

```bash
#!/bin/bash
# Archiva /etc/apt y conserva la copia anterior
if test -f /tmp/archive.tar.gz; then
    mv /tmp/archive.tar.gz /tmp/archive.tar.gz.OLD
fi
tar acf /tmp/archive.tar.gz /etc/apt/

if grep -q '^GRUB_TIMEOUT=5' /etc/default/grub; then
    echo 'match'
else
    echo 'no match'
fi
```

- El shebang `#!/bin/bash` va en la primera línea, sin espacios delante. Antes de ejecutarlo: `chmod +x script.sh`.
- Un código de salida 0 es éxito y cualquier otro, fallo: `grep` devuelve 0 si encuentra algo, así que sirve como condición de `if`.
- `help` lista los built-ins de bash (`if`, `test`, `for`…). Entrecomilla las variables y las rutas.
- Buenos ejemplos de scripts reales en `/etc/cron.daily/`.

# 5. Dominio 2 · Networking (25%)

Configurar interfaces, DNS, rutas, bridges y bonds con netplan, filtrar tráfico, hacer NAT, montar un proxy con Nginx, sincronizar la hora y configurar SSH. Basado en la sección Networking del curso.

## Direcciones IPv4, IPv6 y CIDR

Lección: [Configure IPv4 and IPv6 Networking and Hostname Resolution (Theory)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-IPv4-and-IPv6-Networking-and-Hostname-Resolution-Theory/page.md).

- IPv4: cuatro octetos de 0 a 255. El sufijo CIDR dice cuántos bits son de red: `192.168.1.101/24` está en la red 192.168.1.0–192.168.1.255; con `/16`, en 192.168.0.0–192.168.255.255.
- Para prefijos que no son múltiplos de 8 (`/20`), usa una calculadora de subredes.
- IPv6: 128 bits en 8 grupos hexadecimales. Se quitan los ceros a la izquierda de cada grupo y una sola secuencia de grupos a cero se cambia por `::`. Ejemplo: `2001:db8::ff00:42:8329/64`.

## Configurar la red: ip (temporal) y netplan (persistente)

Lección: [Configure IPv4 and IPv6 Networking and Hostname Resolution (Demo)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-IPv4-and-IPv6-Networking-and-Hostname-Resolution-Demo/page.md).

```bash
ip link                                   # interfaces
ip a                                      # direcciones (ip -c a, en color)
sudo ip link set dev enp0s8 up            # activar (down para desactivar)
sudo ip addr add 10.0.0.40/24 dev enp0s8  # añadir una dirección
sudo ip addr delete 10.0.0.40/24 dev enp0s8
ip route                                  # tabla de rutas
```

Lo que haces con `ip` se pierde al reiniciar. Lo persistente va en netplan:

```yaml
# /etc/netplan/99-mysettings.yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
        - fe80::921b:eff:fe3d:abcd/64
      nameservers:
        addresses: [8.8.4.4, 8.8.8.8]
      routes:
        - to: 192.168.0.0/24
          via: 10.0.0.100
        - to: default
          via: 10.0.0.1
```

```bash
sudo chmod 600 /etc/netplan/99-mysettings.yaml   # si no, avisa de permisos demasiado abiertos
sudo netplan try                                  # aplica y revierte si no confirmas con Enter
sudo netplan apply                                # aplica sin red de seguridad
sudo netplan get                                  # configuración resultante
```

- Los ficheros de `/etc/netplan/` se leen en orden alfabético: el prefijo `99-` hace que el tuyo se aplique el último.
- Ejemplos listos para copiar en `/usr/share/doc/netplan/examples/`. Manual: `man netplan`.
- YAML es sensible a la sangría; un guion marca un elemento de lista.

## DNS y nombres de host

```bash
resolvectl status                              # DNS por interfaz y global
resolvectl dns
sudo vim /etc/systemd/resolved.conf            # DNS global: DNS=1.1.1.1 9.9.9.9
sudo systemctl restart systemd-resolved.service
echo '127.0.123.123 dbserver' | sudo tee -a /etc/hosts   # resolución local
ping dbserver
sudo hostnamectl set-hostname srv1             # nombre del host (no está en el curso)
```

`/etc/hosts` se consulta antes que el DNS porque en la línea `hosts:` de `/etc/nsswitch.conf` va `files` antes que `dns`.

## Rutas estáticas *(no está en el curso)*

El curso solo las ve dentro de netplan (`routes:` del ejemplo anterior). Con `ip`, de forma temporal:

```bash
sudo ip route add 192.168.0.0/24 via 10.0.0.100 dev enp0s8   # ruta a una red
sudo ip route add default via 10.0.0.1                       # puerta de enlace por defecto
sudo ip route del 192.168.0.0/24
ip route get 192.168.0.5                                     # qué ruta usaría para ese destino
```

Para que duren, al bloque `routes:` de netplan y `netplan apply`.

## Servicios de red y diagnóstico

Lección: [Start Stop and Check Status of Network Services](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Start-Stop-and-Check-Status-of-Network-Services/page.md).

```bash
sudo ss -ltunp     # sockets escuchando: l listen, t tcp, u udp, n numérico, p proceso
sudo lsof -p 679   # qué tiene abierto ese PID
ps 679
```

- `127.0.0.1:3306` solo acepta conexiones locales; `0.0.0.0:22` o `[::]:22`, desde cualquier interfaz.
- `netstat -ltunp` hace lo mismo, pero es antiguo y puede no estar instalado.

Herramientas de diagnóstico *(no está en el curso)*:

| Comando | Para qué |
| --- | --- |
| `ping -c 3 10.0.0.1` | ¿Hay conectividad? |
| `tracepath 8.8.8.8` | Por qué saltos pasa (o `traceroute`) |
| `resolvectl query example.com` | ¿Resuelve el DNS? (o `dig`, del paquete `dnsutils`) |
| `ip -s link` | Errores y paquetes por interfaz |
| `nc -zv 10.0.0.5 80` | ¿Está abierto un puerto remoto? |
| `curl -I http://10.0.0.5` | ¿Responde el servicio web? |

## Bridge y bonding

Lecciones: [Configure Bridge and Bonding Devices (Theory)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-Bridge-and-Bonding-Devices-Theory/page.md) y [Demo](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-Bridge-and-Bonding-Devices-Demo/page.md).

- **Bridge**: une varias interfaces (*puertos*) para que los equipos de cada lado se vean como si estuvieran en la misma red.
- **Bond**: junta varias tarjetas en una sola interfaz lógica, para tener redundancia, más ancho de banda o ambas cosas.

| Modo | Nombre en netplan | Qué hace |
| --- | --- | --- |
| 0 | `balance-rr` | Reparte los paquetes por turnos |
| 1 | `active-backup` | Una activa; otra toma el relevo si falla |
| 2 | `balance-xor` | Elige la interfaz según origen y destino: cada conexión siempre por la misma |
| 3 | `broadcast` | Envía todo por todas |
| 4 | `802.3ad` | Agregación dinámica (LACP) |
| 5 | `balance-tlb` | Sale por la interfaz menos cargada |
| 6 | `balance-alb` | Balancea entrada y salida |

```yaml
# /etc/netplan/99-bond.yaml   (bridge: igual, con "bridges: br0:" y sin parameters)
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      dhcp4: no
    enp0s9:
      dhcp4: no
  bonds:
    bond0:
      dhcp4: yes
      interfaces: [enp0s8, enp0s9]
      parameters:
        mode: active-backup
        primary: enp0s8
        mii-monitor-interval: 100
```

```bash
sudo cp /usr/share/doc/netplan/examples/bonding.yaml /etc/netplan/99-bond.yaml   # o bridge.yaml
sudo chmod 600 /etc/netplan/99-bond.yaml
sudo netplan apply
ip -c link
cat /proc/net/bonding/bond0          # estado del bond y de cada miembro
sudo ip link delete br0              # quitar un bridge en caliente
```

Las interfaces miembro llevan `dhcp4: no`; la IP la recibe el bridge o el bond. Deja fuera la interfaz por la que entras por SSH para no perder la conexión.

## Firewall con UFW

Lección: [Configure Packet Filtering Firewall](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-Packet-Filtering-Firewall/page.md).

Por defecto UFW deniega lo que entra, permite lo que sale y no enruta. Las reglas se evalúan de arriba abajo y gana la primera que encaja.

```bash
sudo ufw allow 22                       # ¡antes de activarlo! (22/tcp para solo TCP)
sudo ufw enable
sudo ufw status verbose                 # reglas y políticas por defecto
sudo ufw allow from 10.0.0.0/24 to any port 22
sudo ufw deny from 10.0.0.37
sudo ufw insert 1 deny from 10.0.0.37   # arriba del todo, para que gane a un allow más general
sudo ufw status numbered
sudo ufw delete 1                       # por número (los números cambian tras borrar)
sudo ufw delete allow 22                # o por la regla
sudo ufw deny out on enp0s3 to 8.8.8.8  # tráfico saliente
sudo ufw allow in on enp0s3 from 10.0.0.192 to 10.0.0.100 proto tcp
```

> [!warning] No te dejes fuera
> Permite SSH antes de `ufw enable`, y al restringirlo a una IP añade la regla nueva antes de borrar la general. En reglas de salida, `from` es tu máquina y `to` el destino. Y en el examen no bloquees los puertos 8080, 4505 y 4506.

## Port forwarding y NAT

Lección: [Port Redirection and Network Address Translation (NAT)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Port-Redirection-and-Network-Address-Translation-NAT/page.md).

![[lfcs-diagram-02.svg]]

*El servidor público cambia el destino de lo que entra (DNAT) y el origen de lo que sale (MASQUERADE), y el kernel reenvía entre interfaces.*

1. Activar el reenvío de paquetes, que viene apagado:

```bash
# /etc/sysctl.d/99-sysctl.conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1      # opcional
```

```bash
sudo sysctl --system
sysctl net.ipv4.ip_forward          # debe dar 1
```

2. Reglas con iptables:

```bash
# Lo que llega por enp1s0 desde 10.0.0.0/24 al 8080 se manda a 192.168.0.5:80
sudo iptables -t nat -A PREROUTING -i enp1s0 -s 10.0.0.0/24 -p tcp --dport 8080 \
  -j DNAT --to-destination 192.168.0.5:80
# Lo que sale por enp6s0 lleva como origen la IP del servidor, para que vuelva por él
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o enp6s0 -j MASQUERADE
sudo iptables -t nat -L -n -v        # ver las reglas de NAT
sudo nft list ruleset                # Ubuntu las traduce a nftables
```

3. Hacerlas persistentes, porque se pierden al reiniciar:

```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save       # se guardan en /etc/iptables/rules.v4
```

Si además usas UFW, el reenvío está denegado por defecto: hace falta `sudo ufw route allow from 10.0.0.0/24 to 192.168.0.5` (más detalle en `man ufw-framework`).

## Reverse proxy y balanceo con Nginx

Lección: [Implement Reverse Proxies and Load Balancers](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Implement-Reverse-Proxies-and-Load-Balancers/page.md).

```nginx
# /etc/nginx/sites-available/proxy.conf
server {
    listen 80;
    location /images {
        proxy_pass http://1.1.1.1:8081;
        include proxy_params;     # Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto
    }
}
```

```nginx
# /etc/nginx/sites-available/lb.conf
upstream mywebservers {
    least_conn;                   # sin esta línea: round-robin
    server 1.2.3.4 weight=3;      # recibe más tráfico
    server 5.6.7.8:8081;
    server 9.9.9.9 down;          # fuera de servicio (mantenimiento)
    server 10.20.30.40 backup;    # solo si caen los demás
}
server {
    listen 80;
    location / {
        proxy_pass http://mywebservers;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/lb.conf /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default    # si no lo necesitas
sudo nginx -t                               # comprobar la sintaxis SIEMPRE antes
sudo systemctl reload nginx
```

- Sin `proxy_params`, el backend ve la IP del proxy en lugar de la del cliente.
- Dos `server` escuchando en el 80 con el mismo nombre chocan: deja solo uno enlazado en `sites-enabled`.

## Hora y NTP

Lección: [Set and Synchronize System Time Using Time Servers](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Set-and-Synchronize-System-Time-Using-Time-Servers/page.md).

```bash
timedatectl                                      # hora local, UTC, zona y si hay NTP
timedatectl list-timezones
sudo timedatectl set-timezone Europe/Madrid
sudo apt install systemd-timesyncd               # si no está
sudo timedatectl set-ntp true
timedatectl show-timesync                        # servidor en uso
timedatectl timesync-status                      # offset, delay, jitter
```

```ini
# /etc/systemd/timesyncd.conf
[Time]
NTP=0.us.pool.ntp.org 1.us.pool.ntp.org
#FallbackNTP=ntp.ubuntu.com
```

Tras cambiarlo, `sudo systemctl restart systemd-timesyncd`. La zona horaria y la sincronización son cosas distintas: compruébalas las dos. NTP usa el puerto 123/udp.

## SSH

Lección: [Configure SSH Servers and Clients](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Networking/Configure-SSH-Servers-and-Clients/page.md).

**Servidor**: `/etc/ssh/sshd_config` (y los `.conf` de `/etc/ssh/sshd_config.d/`, que lo pueden sobrescribir).

```text
Port 2222
AddressFamily inet                 # any (por defecto), inet = solo IPv4, inet6 = solo IPv6
ListenAddress 10.11.12.9
PermitRootLogin no                 # por defecto suele ser prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no    # si no, puede seguir pidiendo contraseña
X11Forwarding no

Match User anoncvs                 # excepciones por usuario, al final del fichero
    PasswordAuthentication yes
```

```bash
sudo sshd -t                     # validar la sintaxis (no está en el curso)
sudo systemctl reload ssh
ls /etc/ssh/sshd_config.d/       # ojo: 50-cloud-init.conf puede reactivar PasswordAuthentication
```

**Cliente**: global en `/etc/ssh/ssh_config` (mejor en `/etc/ssh/ssh_config.d/`) y por usuario en `~/.ssh/config`.

```text
# ~/.ssh/config   (chmod 600)
Host ubuntu-vm
    HostName 10.0.0.186
    User jeremy
    Port 2222
```

```bash
ssh-keygen                       # crea ~/.ssh/id_ed25519 y id_ed25519.pub
ssh-copy-id jeremy@10.0.0.186    # añade la clave pública a ~/.ssh/authorized_keys del servidor
ssh ubuntu-vm
ssh-keygen -R 10.0.0.251         # borra una huella antigua de known_hosts
```

- `~/.ssh` privado para el usuario; `authorized_keys`, `config` y las claves privadas, con `chmod 600`.
- `known_hosts` guarda la huella de cada servidor; si cambia (servidor reinstalado), SSH avisa.

> [!warning] Antes de quitar las contraseñas
> Comprueba en otra sesión que entras con clave antes de poner `PasswordAuthentication no`, y deja la sesión actual abierta mientras pruebas.

# 6. Dominio 3 · Storage (20%)

Particiones, sistemas de archivos, montaje, swap, LVM, almacenamiento en red, automontaje y rendimiento. El curso incluye aquí también las ACLs. Basado en la sección Storage del curso.

## Discos y particiones

Lección: [List Create Delete and Modify Physical Storage Partitions](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/List-Create-Delete-and-Modify-Physical-Storage-Partitions/page.md).

```bash
lsblk                          # árbol de discos, particiones y LVs
sudo fdisk -l /dev/sda         # tabla de particiones (gpt o dos/MBR)
sudo cfdisk /dev/sdb           # editor por menús
```

- `/dev/sda` es el primer disco y `/dev/sda1`, su primera partición. En VMs suelen ser `/dev/vda`, `/dev/vdb`…
- GPT es lo recomendado hoy (más particiones y discos más grandes); MBR aparece como `dos`.
- En `cfdisk` (New, Delete, Resize, Type, Write) no se escribe nada hasta pulsar **Write** y teclear `yes`. Con **Type** marcas, por ejemplo, una partición como Linux swap.
- `fdisk` interactivo *(no está en el curso)*: `n` nueva, `d` borrar, `t` tipo, `p` ver, `w` guardar, `q` salir sin guardar.

## Crear sistemas de archivos

Lección: [Create and Configure File Systems](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Create-and-Configure-File-Systems/page.md).

```bash
sudo mkfs.xfs -L "BackupVolume" -i size=512 /dev/sdb1   # etiqueta (máx. 12 caracteres) e inodos de 512 bytes
sudo mkfs.xfs -f /dev/sdb1                              # -f sobrescribe un FS existente
sudo xfs_admin -l /dev/sdb1                             # ver la etiqueta
sudo xfs_admin -L "FirstFS" /dev/sdb1                   # cambiarla
sudo mkfs.ext4 -L data -N 500000 /dev/sdb2              # -N fija el número de inodos
sudo tune2fs -l /dev/sdb2                               # propiedades
sudo tune2fs -L SecondFS /dev/sdb2                      # cambiar la etiqueta
```

- Red Hat usa XFS por defecto y Ubuntu, ext4.
- ext4 gasta un inodo por fichero: con muchos ficheros pequeños puedes quedarte sin inodos con espacio libre (lo ves con `df -i`).

## Montar y fstab

Lecciones: [Configure Systems to Mount Filesystems at or During Boot](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Configure-Systems-to-Mount-Filesystems-at-or-During-Boot/page.md) y [Filesystem and Mount Options](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Filesystem-and-Mount-Options/page.md).

```bash
sudo mount /dev/vdb1 /mnt/           # el directorio debe existir
sudo umount /mnt/                    # umount, sin n
sudo blkid /dev/vdb1                 # UUID, etiqueta y tipo
ls -l /dev/disk/by-uuid/
findmnt -t xfs,ext4                  # qué está montado y con qué opciones
```

```text
# /etc/fstab
# dispositivo                                  punto de montaje  tipo  opciones          dump  pass
/dev/vda2                                       /boot             ext4  defaults          0     1
UUID=a51d7731-b033-4c07-b171-628ae951ea01       /mybackups        xfs   defaults          0     2
/dev/vdb1                                       /data             xfs   ro,noexec,nosuid  0     2
/dev/vdb3                                       none              swap  defaults          0     0
```

- `pass`: 1 para la raíz, 2 para el resto y 0 para no comprobarlo.
- Mejor por UUID: no cambia aunque cambie el nombre del dispositivo.

| Opción | Efecto |
| --- | --- |
| `ro` / `rw` | Solo lectura / lectura y escritura |
| `noexec` | No se pueden ejecutar programas desde ahí |
| `nosuid` | Ignora el bit SUID |
| `allocsize=32K` | (XFS) Tamaño fijo de preasignación |
| `nofail`, `_netdev` | No bloquear el arranque si falta / esperar a la red *(no está en el curso)* |

```bash
sudo mount -o ro,noexec,nosuid /dev/vdb2 /mnt
sudo mount -o remount,rw,noexec,nosuid /dev/vdb2 /mnt   # cambiar opciones ya montado
```

> [!important] Punto de examen
> Después de editar fstab prueba sin reiniciar *(no está en el curso)*: `sudo findmnt --verify` revisa la sintaxis, `sudo systemctl daemon-reload` avisa a systemd y `sudo mount -a` monta todo lo que falte. Una línea rota en fstab puede dejar el sistema sin arrancar.

## Swap

Lección: [Configure and Manage Swap Space](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Configure-and-Manage-Swap-Space/page.md).

```bash
swapon --show                                   # swap activa
sudo mkswap /dev/vdb3                           # partición
sudo swapon --verbose /dev/vdb3
sudo dd if=/dev/zero of=/swap bs=1M count=2048 status=progress   # fichero de 2 GB
sudo chmod 600 /swap
sudo mkswap /swap
sudo swapon --verbose /swap
sudo swapoff /swap                              # antes de borrarlo o redimensionarlo
```

`swapon` solo dura hasta el reinicio: para que sea fija, una línea en fstab (`/swap none swap defaults 0 0`).

## LVM

Lección: [Manage and Configure LVM Storage](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Manage-and-Configure-LVM-Storage/page.md).

![[lfcs-diagram-01.svg]]

*Los discos se convierten en PV, los PV se juntan en un VG y del VG se recortan LV, que se formatean y montan como cualquier partición.*

- **PV** (Physical Volume): disco o partición que gestiona LVM.
- **VG** (Volume Group): el conjunto de uno o más PV, como un gran disco virtual.
- **LV** (Logical Volume): la "partición" que se crea dentro del VG.
- **PE** (Physical Extent): la unidad mínima de reparto; un LV puede usar extents no contiguos.

```bash
sudo lvmdiskscan                                 # discos y particiones disponibles
sudo pvcreate /dev/sdc /dev/sdd
sudo pvs                                         # PFree = espacio sin asignar
sudo vgcreate my_volume /dev/sdc /dev/sdd
sudo pvcreate /dev/sde && sudo vgextend my_volume /dev/sde   # crecer el VG
sudo vgreduce my_volume /dev/sde                 # sacar un PV (sin LVs encima)
sudo pvremove /dev/sde
sudo lvcreate --size 2G --name partition1 my_volume          # (-L 2G -n partition1)
sudo vgs; sudo lvs; sudo lvdisplay
sudo mkfs.ext4 /dev/my_volume/partition1         # también /dev/mapper/my_volume-partition1
sudo lvresize --extents 100%VG my_volume/partition1          # todo el VG
sudo lvresize --resizefs --size 3G my_volume/partition1      # LV y FS a la vez
sudo lvremove my_volume/partition1               # (no está en el curso)
```

> [!important] Punto de examen
> Cambiar el tamaño del LV no cambia el del sistema de archivos: usa `--resizefs` (`-r`) o hazlo a mano con `resize2fs` (ext4) o `xfs_growfs` (XFS). XFS solo puede crecer, y encoger un ext4 con datos es arriesgado.

## NFS

Lección: [Use Remote Filesystems (NFS)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Use-Remote-Filesystems-NFS/page.md).

**Servidor:**

```bash
sudo apt install nfs-kernel-server
```

```text
# /etc/exports   →   directorio  cliente(opciones)   (sin espacio antes del paréntesis)
/srv/share   10.0.16.0/24(rw,sync,no_subtree_check)
/etc         127.0.0.1(ro,sync,no_subtree_check)
```

```bash
sudo exportfs -r     # releer /etc/exports
sudo exportfs -v     # lo que se exporta y con qué opciones
```

| Opción | Significado |
| --- | --- |
| `rw` / `ro` | Lectura y escritura / solo lectura |
| `sync` / `async` | Confirma tras escribir en disco (seguro) / antes (rápido, puede perder datos) |
| `no_subtree_check` | Evita problemas al mover o renombrar ficheros dentro del export |
| `no_root_squash` | El root del cliente sigue siendo root (por defecto pasa a `nobody`); solo para clientes de confianza |

El cliente puede ser un nombre, un FQDN, una IP, un rango CIDR o un comodín (`*.example.com`). Más en `man exports`.

**Cliente:**

```bash
sudo apt install nfs-common
sudo mount 10.0.16.5:/srv/share /mnt
```

```text
# /etc/fstab
10.0.16.5:/srv/share   /mnt   nfs   defaults   0   0
```

Abre el firewall para NFS en servidor y cliente.

## NBD (Network Block Device)

Lección: [Use Network Block Devices (NBD)](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Use-Network-Block-Devices-NBD/page.md).

NFS comparte ficheros; NBD comparte un dispositivo de bloque entero, que el cliente ve como un disco local.

**Servidor:**

```bash
sudo apt install nbd-server
```

```ini
# /etc/nbd-server/config
[generic]
#    user = nbd           # comentado (o root) para poder abrir /dev/sda1
#    group = nbd
    includedir = /etc/nbd-server/conf.d
    allowlist = true      # que los clientes puedan listar los exports

[partition2]
    exportname = /dev/sda1
```

```bash
sudo systemctl restart nbd-server.service
```

**Cliente:**

```bash
sudo apt install nbd-client
sudo modprobe nbd                      # al arrancar: "nbd" en /etc/modules-load.d/modules.conf
sudo nbd-client -l 10.0.0.5            # exports disponibles
sudo nbd-client 10.0.0.5 -N partition2 # crea /dev/nbd0
sudo mount /dev/nbd0 /mnt
sudo umount /mnt && sudo nbd-client -d /dev/nbd0   # desconectar
```

Usa el puerto 10809 y no cifra: solo en redes de confianza. No exportes una partición que el servidor tenga montada.

## Automontaje con autofs *(no está en el curso)*

Monta un sistema de archivos al acceder a él y lo desmonta tras un rato sin uso. Sacado de la [wiki de Ubuntu](https://help.ubuntu.com/community/Autofs) y de `man auto.master` / `man 5 autofs`.

```bash
sudo apt install autofs
```

```text
# /etc/auto.master   →   punto de montaje   mapa   [opciones]
/nfs   /etc/auto.nfs   --timeout=60
/-     /etc/auto.direct

# /etc/auto.nfs   (mapa indirecto: crea /nfs/share)
share   -fstype=nfs4,rw   10.0.16.5:/srv/share

# /etc/auto.direct   (mapa directo: ruta completa)
/mnt/backups   -fstype=nfs4,ro   10.0.16.5:/srv/backups
```

```bash
sudo systemctl restart autofs
ls /nfs/share        # al entrar, se monta
```

- En un mapa indirecto, cada clave es un subdirectorio del punto de montaje del master; en uno directo (`/-`), la clave es la ruta completa.
- No crees tú los directorios bajo `/nfs`: los gestiona autofs.

## Sistema de archivos virtual *(no está en el curso)*

Linux monta varios sistemas de archivos que no están en disco, sino que los genera el kernel o viven en memoria.

| Montaje | Tipo | Qué contiene |
| --- | --- | --- |
| `/proc` | `proc` | Procesos e información del kernel (`/proc/cpuinfo`, `/proc/sys/` = lo que toca `sysctl`) |
| `/sys` | `sysfs` | Dispositivos y drivers |
| `/dev` | `devtmpfs` | Ficheros de dispositivo |
| `/run`, `/tmp` | `tmpfs` | Datos temporales en RAM |

```bash
findmnt -t proc,sysfs,tmpfs
sudo mount -t tmpfs -o size=100M tmpfs /mnt/ram     # disco en RAM
# fstab:  tmpfs  /mnt/ram  tmpfs  size=100M  0  0
sudo mount --bind /srv/data /mnt/data               # el mismo árbol en dos sitios
```

## Rendimiento del almacenamiento

Lección: [Monitor Storage Performance](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Monitor-Storage-Performance/page.md).

```bash
sudo apt install sysstat          # iostat, pidstat, sar
iostat                            # media desde el arranque
iostat 1                          # cada segundo (lo que pasa ahora)
iostat -d -h                      # solo discos, tamaños legibles
iostat -p sda                     # por partición
pidstat -d 1                      # E/S por proceso: quién está escribiendo
sudo dmsetup info /dev/dm-0       # qué LV es un dm-X
lsblk                             # sobre qué disco está ese LV
```

- `tps` son operaciones por segundo (muchas y pequeñas la disparan); `kB_read/s` y `kB_wrtn/s`, el volumen de datos.
- `iostat` dice qué dispositivo está ocupado; `pidstat`, qué proceso. Si es un servicio, mejor reiniciarlo con systemctl que matarlo.

## ACLs y atributos de ficheros

Lección: [Create Manage and Diagnose Advanced Filesystem Permissions](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Storage/Create-Manage-and-Diagnose-Advanced-Filesystem-Permissions/page.md).

Las ACLs dan permisos a un usuario o grupo concreto sin cambiar el propietario.

```bash
sudo setfacl -m u:jeremy:rw file3            # --modify
sudo setfacl -m g:developers:rx file3
sudo setfacl -m u:jeremy:--- file3           # denegar todo a jeremy
sudo setfacl -x u:jeremy file3               # --remove una entrada
sudo setfacl -b file3                        # --remove-all
sudo setfacl -R -m u:jeremy:rwx dir1/        # recursivo
sudo setfacl -d -m g:developers:rwx dir1/    # ACL por defecto para lo nuevo (no está en el curso)
getfacl file3
```

- Un `+` al final de los permisos (`-rw-rw-r--+`) indica que el fichero tiene ACLs.
- `mask` limita los permisos efectivos de todas las entradas con nombre y se ajusta sola al hacer `chmod`.

```bash
sudo chattr +a log.txt     # solo añadir: no se puede sobrescribir
sudo chattr +i file.txt    # inmutable: ni modificar, ni renombrar, ni borrar (ni root)
lsattr file.txt            # ----i---------
sudo chattr -i file.txt
```

# 7. Dominio 4 · Essential Commands (20%)

La base del día a día: documentación, ficheros, permisos, búsquedas, texto, archivado, redirecciones, certificados y Git. En el examen apenas pesa como teoría, pero lo usarás en todas las tareas. Basado en la sección Essential Commands del curso.

## Consolas y documentación

Lecciones: [Log in to Local, Remote, Graphical and Text Mode Consoles](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Log-in-to-Local-Remote-Graphical-and-Text-Mode-Consoles/page.md) y [Read and Use System Documentation](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Read-and-Use-System-Documentation/page.md).

- Cuatro formas de entrar: consola de texto local (Ctrl+Alt+F2…), entorno gráfico local, texto remoto (SSH) y gráfico remoto (VNC/RDP). Para salir, `exit`.

```bash
ls --help                       # resumen rápido de opciones
man journalctl                  # manual completo (/ para buscar, q para salir)
man 1 printf; man 3 printf      # misma palabra en secciones distintas
apropos director                # buscar comandos por palabra clave
apropos -s 1,8 director         # solo comandos de usuario (1) y de administración (8)
sudo mandb                      # regenerar la base de datos si apropos no da nada
```

Secciones de man: 1 comandos de usuario, 2 llamadas al sistema, 3 funciones de librería, 5 formatos de ficheros (`man 5 crontab`), 8 comandos de administración. El tabulador completa comandos, opciones y rutas.

> [!tip] En el examen
> `man` y `--help` están permitidos y son tu mejor recurso: los ejemplos de `/usr/share/doc/netplan/examples/` o de `man 5 …` te ahorran memorizar sintaxis.

## Ficheros y directorios

Lección: [Create Delete Copy and Move Files and Directories](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Create-Delete-Copy-and-Move-Files-and-Directories/page.md).

```bash
ls -la                          # todo, ocultos incluidos, en formato largo
cd -                            # volver al directorio anterior
touch receipt.pdf; mkdir receipts
cp receipt.pdf receipts/                # la barra final deja claro que es un directorio
cp -r Receipts/ BackupOfReceipts/       # recursivo
mv receipt.pdf old_receipt.pdf          # mover o renombrar (también directorios, sin -r)
rm -r invoices                          # borrar un directorio entero: sin papelera
```

## Enlaces duros y simbólicos

Lecciones: [Create and Manage Hard Links](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Create-and-Manage-Hard-Links/page.md) y [Create and Manage Soft Links](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Create-and-Manage-Soft-Links/page.md).

| | Enlace duro (`ln`) | Enlace simbólico (`ln -s`) |
| --- | --- | --- |
| Apunta a | El mismo inodo (los mismos datos) | Una ruta |
| Directorios | No | Sí |
| Entre sistemas de archivos | No | Sí |
| Si borras el original | Los datos siguen mientras quede un enlace | El enlace se rompe (sale en rojo) |
| Permisos | Compartidos con el original | Los del destino (los `rwx` del enlace no cuentan) |

```bash
ln /home/aaron/Pictures/dog.jpg /home/jane/Pictures/dog.jpg   # duro
stat dog.jpg                                                  # "Links: 2"
ln -s /home/aaron/Pictures/dog.jpg dog_shortcut.jpg           # simbólico
ls -l dog_shortcut.jpg                                        # lrwxrwxrwx … -> /home/aaron/…
readlink dog_shortcut.jpg                                     # ruta completa del destino
```

## Permisos

Lección: [List Set and Change Standard File Permissions](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/List-Set-and-Change-Standard-File-Permissions/page.md).

| Permiso | En un fichero | En un directorio |
| --- | --- | --- |
| `r` (4) | Leerlo | Listar su contenido |
| `w` (2) | Modificarlo | Crear y borrar entradas (necesita también `x`) |
| `x` (1) | Ejecutarlo | Entrar con `cd` |

```bash
chmod u+rw,g=r,o= file          # simbólico: u/g/o con + - =
chmod 640 file                  # octal: 6 = rw-, 4 = r--, 0 = ---
sudo chown jane file            # cambiar propietario (solo root)
sudo chown jane:developers file # propietario y grupo
chgrp developers file           # solo a grupos a los que perteneces
stat file                       # Access: (0640/-rw-r-----)
```

> [!important] Punto de examen
> Linux comprueba en orden propietario → grupo → otros y aplica solo la primera clase que encaja. Si eres el propietario con `r--`, no puedes escribir aunque el grupo tenga `rw-`.

## SUID, SGID y sticky bit

Lección: [SUID SGID and Sticky Bit](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/SUID-SGID-and-Sticky-Bit/page.md).

| Bit | Octal | Símbolo | Efecto |
| --- | --- | --- | --- |
| SUID | 4 | `chmod u+s` → `s` en el propietario | El ejecutable corre con los permisos de su dueño |
| SGID | 2 | `chmod g+s` → `s` en el grupo | En un ejecutable, corre con el grupo del fichero; en un directorio, lo nuevo hereda su grupo |
| Sticky | 1 | `chmod +t` → `t` en otros | En un directorio, solo el dueño del fichero (o del directorio, o root) puede borrarlo, como en `/tmp` |

```bash
chmod 4755 file; chmod 2775 shared/; chmod 1777 public/
find / -perm /4000          # ficheros con SUID
find / -perm /6000          # con SUID o SGID
```

La mayúscula (`S`, `T`) indica que el bit está puesto pero falta la `x` de debajo.

## Buscar ficheros con find

Lección: [Search for Files](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Search-for-Files/page.md).

```bash
find /usr/share/ -name '*.jpg'        # la ruta va primero
find -iname felix                     # sin distinguir mayúsculas
find /lib64/ -size +10M               # más de 10 MB (k, M, G; - menos que)
find /dev/ -mmin -1                   # modificado en el último minuto
find -mtime 0                         # en las últimas 24 h
find -name "f*" -size 512k            # varias condiciones = AND
find -name "f*" -o -name "g*"         # OR
find \! -name "f*"                    # NOT (el ! escapado)
find -perm 664                        # exactamente esos permisos
find -perm -664                       # al menos esos
find -perm /664                       # cualquiera de ellos
find \! -perm -o=r                    # que otros no puedan leer
```

`-mtime`/`-mmin` miran el contenido; el cambio de permisos o propietario es el *change time* (`-ctime`).

## Ver y transformar texto

Lecciones: [Compare and Manipulate File Content](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Compare-and-Manipulate-File-Content/page.md) y [Pagers and VI](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Pagers-and-VI/page.md).

```bash
cat / tac file                       # entero / al revés
head -n 20 file; tail -n 20 file     # primeras / últimas líneas (10 por defecto)
sed 's/old/new/g' file               # previsualizar un reemplazo
sed -i 's/old/new/g' file            # aplicarlo en el fichero
cut -d ',' -f 3 file > out.txt       # tercer campo separado por comas
sort file | uniq                     # uniq solo quita duplicados contiguos: ordena antes
diff file1 file2                     # diferencias (< file1, > file2); -c contexto, -y lado a lado
```

- `less`: `/texto` busca, `n`/`N` siguiente o anterior, `q` sale.
- `vim`: `i` para insertar, Esc para salir de inserción; `:w` guarda, `:wq` guarda y sale, `:q!` sale sin guardar; `yy` copia una línea, `dd` la corta, `p` pega; `:10` va a la línea 10; `/texto\c` busca sin distinguir mayúsculas.

## grep y expresiones regulares

Lecciones: [Search File Using Grep](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Search-File-Using-Grep/page.md), [Analyze Text Using Basic Regular Expressions](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Analyze-Text-Using-Basic-Regular-Expressions/page.md) y [Extended Regular Expressions](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Extended-Regular-Expressions/page.md).

```bash
grep -i 'password' /etc/ssh/sshd_config    # sin distinguir mayúsculas
sudo grep -ri 'password' --color /etc/     # recursivo (--color porque con sudo se pierde)
grep -v '^#' /etc/login.defs               # líneas que NO encajan (quitar comentarios)
grep -w 'password' file                    # palabra completa
grep -o 'password' file                    # solo el trozo que encaja
grep -c 'error' file                       # contar líneas
grep -E '0{3,}' file                       # extendida (= egrep)
```

| Operador | Significado | Ejemplo |
| --- | --- | --- |
| `^` / `$` | Inicio / fin de línea | `'^#'`, `'mail$'` |
| `.` | Un carácter cualquiera | `'c.t'` |
| `*` | 0 o más del anterior | `'let*'` (ojo: `0*` encaja con todo) |
| `+` | 1 o más (en básica, `\+`) | `-E '0+'` |
| `{n}` / `{n,}` / `{,m}` | Exactamente n / al menos n / hasta m | `-E '0{3}'` |
| `?` | Opcional | `-E 'disabled?'` |
| `\|` | Alternativa | `-E 'enabled\|disabled'` |
| `[au]`, `[a-z]`, `[^a-z]` | Uno de la lista / rango / ninguno de la lista | `'c[au]t'` |
| `( )` | Agrupar | `-E '/dev/([a-z]*[0-9]?)+'` |

Con `-E` no hay que escapar `+`, `?`, `{}`, `|` ni `()`. Entrecomilla siempre el patrón con comillas simples.

## Archivar, comprimir y copias remotas

Lecciones: [Archive, Back Up, Compress, Unpack and Uncompress Files](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Archive-Back-Up-Compress-Unpack-and-Uncompress-Files-Optional/page.md), [Compress and Uncompress Files](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Compress-and-Uncompress-Files-Optional/page.md) y [Back Up Files to a Remote System](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Back-Up-Files-to-a-Remote-System-Optional/page.md).

```bash
tar cf archive.tar Pictures/             # crear (--create --file)
tar rf archive.tar file2                 # añadir (--append)
tar tf archive.tar                       # ver el contenido (--list), antes de extraer
tar xf archive.tar -C /tmp/              # extraer en otro directorio (--directory)
tar czf archive.tar.gz dir/              # z gzip, j bzip2, J xz, a según la extensión
tar xf archive.tar.gz                    # al extraer detecta la compresión solo
gzip -k file1      / gunzip file1.gz     # -k conserva el original
bzip2 file2        / bunzip2 file2.bz2
xz file3           / unxz file3.xz
gzip -l file1.gz                         # tamaños y ratio
zip -r archive.zip Pictures/ ; unzip archive.zip
rsync -a /local/pictures/ aaron@9.9.9.9:/remote/pictures/   # por SSH; solo copia cambios
sudo dd if=/dev/vda of=disk.raw bs=1M status=progress       # imagen bit a bit (desmonta antes)
```

- `gzip`, `bzip2` y `xz` sustituyen el fichero original salvo con `-k`, y solo comprimen ficheros sueltos: para varios, primero `tar`.
- `-f` va justo antes del nombre del archivo. tar guarda permisos y propietario (para restaurarlos, `sudo`).
- En rsync, la barra final del origen copia el contenido del directorio y no el directorio en sí.
- Con `dd` revisa dos veces `if=` y `of=`: invertirlos borra el disco.

## Redirecciones y tuberías

Lección: [Use Input-Output Redirection](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Use-Input-Output-Redirection-eg-2/page.md).

| Operador | Qué hace | Ejemplo |
| --- | --- | --- |
| `>` / `>>` | stdout (1) a fichero: sobrescribe / añade | `date >> file.txt` |
| `2>` / `2>>` | stderr (2) a fichero | `grep -r '^The' /etc/ 2>/dev/null` |
| `> f 2>&1` | stdout y stderr al mismo fichero | `cmd > all.txt 2>&1` |
| `<` | Fichero como stdin (0) | `sort < list.txt` |
| `<<EOF … EOF` | Here-doc: varias líneas como stdin | `sort <<EOF` |
| `<<<` | Here-string: una línea como stdin | `bc <<< "5*(2+3)"` |
| `\|` | stdout de un comando a stdin del siguiente | `grep -v '^#' f \| sort \| column -t` |

El orden importa: `2>&1 > file` deja los errores en la pantalla; lo correcto es `> file 2>&1`.

## Certificados SSL con OpenSSL

Lección: [Work With SSL Certificates](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Work-With-SSL-Certificates/page.md).

```bash
# Clave privada + CSR para enviar a una CA
openssl req -newkey rsa:2048 -keyout key.pem -out req.pem
# Certificado autofirmado + clave sin cifrar, válido 365 días
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout myprivate.key -out mycertificate.crt
# Leer un certificado
openssl x509 -in mycertificate.crt -text -noout
openssl x509 -in mycertificate.crt -noout -subject -issuer -dates -fingerprint
```

- `-x509` genera un certificado en vez de una petición; `-nodes` deja la clave sin cifrar (protégela con `chmod 600`).
- `openssl req` pregunta los datos del sujeto (país, organización, Common Name…). Para no responder, `-subj "/CN=example.com"` *(no está en el curso)*.
- Los clientes actuales validan el nombre con el SAN, no con el CN.
- Probar el certificado de un servidor *(no está en el curso)*: `openssl s_client -connect example.com:443 -servername example.com`.
- Ayuda: `openssl req -help`, `man openssl-req`, `man openssl-x509`.

## Git

Lecciones: [Git Basic Operations](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Git-Basic-Operations/page.md), [Git Staging and Committing Changes](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Git-Staging-and-Committing-Changes/page.md) y [Git Branches and Remote Repositories](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Essential-Commands/Git-Branches-and-Remote-Repositories/page.md).

```bash
git config --global user.name "jeremy"        # sin --global, solo para ese repo
git config --global user.email "jeremy@kodekloud.com"
git init                                      # crea .git en el directorio actual
git status                                    # úsalo antes de cada commit
git add file1 "*.html" products/              # al staging (comillas en los patrones)
git reset file2                               # sacarlo del staging (no toca el fichero)
git commit -m "Mensaje"
git rm file3                                  # lo borra del disco y del índice; luego commit
git log --raw                                 # historial con A/D/M por fichero
git show 34a562
git branch 1.1-testing; git branch --list
git checkout 1.1-testing
git checkout master && git merge 1.1-testing  # fast-forward si master no tiene commits nuevos
git remote add origin git@github.com:user/repo.git
git remote -v
git push origin master
git clone https://github.com/user/repo.git
```

Flujo: directorio de trabajo → `git add` (staging) → `git commit` (snapshot) → `git push` (remoto).

## Espacio en disco y restricciones de servicios *(no está en el curso)*

Dos competencias oficiales de este dominio sin lección propia; comandos de las man pages.

**Falta de espacio:**

```bash
df -h                                            # qué sistema de archivos está lleno
df -i                                            # ¿sin inodos aunque haya espacio?
sudo du -xh --max-depth=1 / | sort -h            # qué directorio ocupa más
sudo find / -xdev -size +100M -exec ls -lh {} \; # ficheros grandes
sudo lsof +L1                                    # borrados pero aún abiertos (no liberan espacio)
sudo journalctl --vacuum-size=200M               # recortar el journal
sudo apt clean                                   # vaciar la caché de paquetes
```

Si `df` dice lleno y `du` no encuentra nada, suele ser un fichero borrado que un proceso mantiene abierto: reinicia ese servicio.

**Qué limita a un servicio**: si un servicio no arranca o se queda corto, revisa:

- Sus dependencias y su orden: `systemctl list-dependencies nginx` y `After=` / `Requires=` en la unit.
- Puertos ocupados: `sudo ss -ltnp` (dos servicios no pueden escuchar en el mismo puerto).
- Límites de recursos: `systemctl show nginx -p LimitNOFILE` y directivas como `LimitNOFILE=`, `MemoryMax=` o `CPUQuota=` en la unit (`man systemd.resource-control`), o los de `/etc/security/limits.conf` para usuarios.
- Permisos y SELinux: el usuario con el que corre (`User=`), los permisos de sus ficheros y las denegaciones (`audit2why`).
- Los logs: `journalctl -u nginx -e`.

# 8. Dominio 5 · Users and Groups (10%)

Cuentas y grupos locales, entorno de los usuarios, límites, sudo y LDAP. Las ACLs del temario oficial están en [[#ACLs y atributos de ficheros]]. Basado en la sección Users and Groups del curso.

## Usuarios

Lección: [Create Delete and Modify Local User Accounts](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Create-Delete-and-Modify-Local-User-Accounts/page.md).

```bash
sudo adduser john                              # usuario, grupo john, /home/john, copia /etc/skel
sudo adduser --uid 1100 smith
sudo adduser --system --no-create-home sysacc  # cuenta de sistema
sudo passwd john
sudo deluser john                              # conserva el home
sudo deluser --remove-home john                # y lo borra
sudo usermod -l jane john                      # renombrar
sudo usermod --home /home/otherdir --move-home jane
sudo usermod -s /bin/zsh jane                  # shell
sudo usermod --lock jane                       # bloquear la contraseña (--unlock)
sudo usermod --expiredate 2028-12-10 jane      # caducidad de la cuenta
sudo chage -d 0 jane                           # obligar a cambiar la contraseña al entrar
sudo chage --maxdays 30 jane                   # cambiarla cada 30 días (-1 lo desactiva)
sudo chage --list jane
id jane; whoami
```

Equivalentes de bajo nivel *(no están en el curso)*: `sudo useradd -m -s /bin/bash -G sudo jane` (`-m` crea el home) y `sudo userdel -r jane`.

| Fichero | Formato |
| --- | --- |
| `/etc/passwd` | `usuario:x:UID:GID:comentario:home:shell` |
| `/etc/shadow` | `usuario:hash:último cambio:mín:máx:aviso:inactivo:caducidad` *(no está en el curso)* |
| `/etc/group` | `grupo:x:GID:miembros` *(no está en el curso)* |
| `/etc/skel/` | Plantilla que se copia al home de cada usuario nuevo |

Los usuarios normales empiezan en el UID 1000; las cuentas de sistema van por debajo.

## Grupos

Lección: [Create Delete and Modify Local Groups and Group Memberships](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Create-Delete-and-Modify-Local-Groups-and-Group-Memberships/page.md).

- **Grupo primario**: el de los ficheros que crea el usuario.
- **Grupos secundarios**: dan acceso extra, como `sudo` (o `wheel` en Red Hat) o `docker`.

```bash
sudo groupadd developers
sudo gpasswd --add john developers         # usuario y luego grupo
sudo gpasswd -d john developers
sudo usermod -aG developers john           # grupo y luego usuario (no está en el curso)
sudo usermod -g developers john            # cambiar el grupo PRIMARIO
sudo groupmod -n programmers developers    # renombrar
sudo groupdel programmers                  # falla si es el primario de alguien
groups john
```

> [!important] Punto de examen
> `usermod -G grupo` sin `-a` sustituye todos los grupos secundarios del usuario. Para añadir uno, `-aG` o `gpasswd -a`. Y `-g` (minúscula) cambia el primario. Los cambios de grupo se aplican en el siguiente login.

## Entorno de los usuarios

Lecciones: [Manage System Wide Environment Profiles](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Manage-System-Wide-Environment-Profiles/page.md) y [Manage Template User Environment](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Manage-Template-User-Environment/page.md).

| Fichero | Para qué |
| --- | --- |
| `~/.bashrc` | Ajustes de un usuario (PATH, alias, variables) |
| `/etc/environment` | Variables `CLAVE=valor` para todos; no es un script |
| `/etc/profile.d/*.sh` | Scripts que se ejecutan en el login de todos |
| `/etc/skel/` | Lo que reciben los usuarios nuevos en su home |

```bash
printenv; echo $HOME
echo 'HISTSIZE=2000' | sudo tee -a /etc/environment
sudo tee /etc/profile.d/lastlogin.sh <<'EOF'
echo "Your last login was: " > $HOME/lastlogin
date >> $HOME/lastlogin
EOF
sudo vim /etc/skel/README                                    # aparecerá en los homes nuevos
# en /etc/skel/.bashrc:  PATH="$HOME/.local/bin:$HOME/bin:/opt/bin:$PATH"
```

- Los cambios se ven en el siguiente login, no en las sesiones abiertas.
- `/etc/skel` solo afecta a las cuentas creadas después: a los usuarios existentes hay que cambiárselo a mano.

## Límites de recursos

Lección: [Configure User Resource Limits](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Configure-User-Resource-Limits/page.md).

```text
# /etc/security/limits.conf   →   dominio  tipo  recurso  valor
trinity      hard   nproc    10      # máximo 10 procesos
@developers  soft   nproc    20      # grupo
*            soft   cpu      5       # todos: 5 minutos de CPU
trinity      -      nproc    3       # soft y hard a la vez
trinity      hard   fsize    1024    # ficheros de hasta 1024 KB
```

- **hard**: el máximo absoluto. **soft**: el valor al entrar; el usuario puede subirlo hasta el hard.
- Recursos habituales: `nproc`, `fsize` (KB), `cpu` (minutos), `maxlogins`, `nofile`. Lista completa en `man limits.conf`.
- Lo específico de un usuario o grupo gana al `*`.

```bash
ulimit -a            # límites de la sesión actual
ulimit -u 5000       # procesos para esta shell (no persiste)
sudo -iu trinity     # probar como ese usuario
```

## sudo y acceso a root

Lecciones: [Manage User Privileges](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Manage-User-Privileges/page.md) y [Manage Access to Root Account](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Manage-Access-to-Root-Account/page.md).

```bash
sudo gpasswd -a trinity sudo        # acceso completo por el grupo sudo
sudo visudo                         # editar /etc/sudoers comprobando la sintaxis
sudo visudo -f /etc/sudoers.d/trinity   # mejor en un fichero aparte (no está en el curso)
```

```text
# usuario/%grupo  host=(como_usuario:como_grupo)  comandos
%sudo        ALL=(ALL:ALL) ALL
trinity      ALL=(ALL) ALL
%developers  ALL=(ALL) ALL
trinity      ALL=(ALL) /usr/bin/ls, /usr/bin/stat          # solo esos comandos
trinity      ALL=(ALL) NOPASSWD: /usr/bin/systemctl        # sin pedir contraseña
```

```bash
sudo -u trinity ls /home/trinity     # ejecutar como otro usuario
sudo -l                              # qué puedo ejecutar
sudo -i                              # shell de root con tu contraseña (= sudo --login)
su -                                 # shell de root con la contraseña de root (= su -l)
sudo passwd root                     # ponerle contraseña a root
sudo passwd --lock root              # bloquear el login con contraseña (-u desbloquea)
```

> [!warning] No te quedes sin root
> Edita sudoers siempre con `visudo`: un error de sintaxis puede dejarte sin sudo. Antes de bloquear root, comprueba que tu usuario tiene sudo. Y si das reglas concretas a alguien, sácalo antes del grupo `sudo` o seguirá teniendo acceso completo.

## LDAP

Lección: [Configure the System to Use LDAP User and Group Accounts](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Users-and-Groups/Configure-the-System-to-Use-LDAP-User-and-Group-Accounts/page.md).

LDAP centraliza las cuentas. NSS (`/etc/nsswitch.conf`) decide dónde se buscan los usuarios, y `libnss-ldapd` añade LDAP a través del demonio `nslcd`.

```bash
sudo apt install libnss-ldapd     # el asistente pide URI, base de búsqueda y servicios
```

```text
# /etc/nslcd.conf
uri ldap://10.0.142.218/          # con barra final
base dc=kodekloud,dc=com
tls_cacertfile /etc/ssl/certs/ca-certificates.crt

# /etc/nsswitch.conf
passwd:  files systemd ldap
group:   files systemd ldap
shadow:  files systemd ldap
```

```bash
sudo systemctl restart nslcd           # tras cambiar nslcd.conf
id john                                # ahora encuentra al usuario de LDAP
getent passwd --service ldap           # solo los de LDAP
getent passwd                          # locales y de LDAP
sudo pam-auth-update                   # marcar "Create home directory on login"
```

Los usuarios de LDAP no aparecen en `/etc/passwd`: compruébalos con `getent`. El home se crea al hacer login, no al consultarlos.

# 9. Estructura del curso de KodeKloud

73 lecciones en 7 secciones ([índice de notas](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification.md)). El curso empieza por Essential Commands; este resumen sigue el orden y los pesos del examen.

| Sección del curso | Lecciones | Qué cubre | Dominio del examen |
| --- | --- | --- | --- |
| 1. Introduction | 3 | Presentación, estructura y datos del examen | — |
| 2. Essential Commands | 22 | Login, documentación, ficheros, enlaces, permisos, find, texto, vim, grep y regex, tar y compresión, rsync y dd, redirecciones, SSL, Git | Essential Commands |
| 3. Operations Deployment | 19 | Arranque y targets, scripts, systemd, procesos, logs, cron/anacron/at, apt y repos, compilar, verificar recursos, sysctl, SELinux, Docker, libvirt | Operations Deployment |
| 4. Users and Groups | 8 | Usuarios, grupos, entorno, `/etc/skel`, límites, sudo, root, LDAP | Users and Groups |
| 5. Networking | 10 | IPv4/IPv6 y netplan, servicios de red, bridge y bond, UFW, NAT, Nginx, NTP, SSH | Networking |
| 6. Storage | 10 | Particiones, swap, mkfs, fstab y opciones, NFS, NBD, LVM, rendimiento, ACLs | Storage (y ACLs de Users and Groups) |
| 7. Conclusion | 1 | Cierre | — |

En el índice, la primera lección de Essential Commands aparece dos veces; son 21 lecciones distintas. Las marcadas como *Optional* (modos de arranque, archivado, compresión y copias remotas) siguen siendo útiles para el examen.

# 10. Plan de estudio

El curso insiste en practicar mucho con los labs y repetirlos: en el examen no hay tiempo de buscar cada sintaxis. Reparte el tiempo según el peso de cada dominio y acostúmbrate a dejar cada cambio persistente y comprobado.

Checklist de práctica:

- [ ] Cambiar el target por defecto y entrar en `rescue.target`
- [ ] Crear un servicio systemd propio con reinicio automático y habilitarlo
- [ ] Encontrar un proceso por nombre, cambiarle la niceness y matarlo con la señal adecuada
- [ ] Filtrar el journal por servicio, prioridad y ventana de tiempo
- [ ] Programar una tarea con cron, otra con anacron y otra con at
- [ ] Añadir un repositorio de terceros con su clave en `/etc/apt/keyrings/`
- [ ] Cambiar un parámetro con `sysctl -w` y hacerlo persistente en `/etc/sysctl.d/`
- [ ] Activar SELinux, poner una etiqueta persistente, un boolean con `-P` y un puerto con `semanage`
- [ ] Lanzar un contenedor con puerto publicado y `--restart always`, y construir una imagen
- [ ] Crear una VM con `virt-install`, cambiarle vCPUs y memoria y activar autostart
- [ ] Configurar IP estática, DNS y rutas con netplan usando `netplan try`
- [ ] Montar un bond `active-backup` y revisar `/proc/net/bonding/bond0`
- [ ] Reglas de UFW con orden (`insert`) y borrado por número
- [ ] Port forwarding con DNAT + MASQUERADE y dejarlo persistente
- [ ] Reverse proxy y balanceador con Nginx (`nginx -t` antes de recargar)
- [ ] Zona horaria y servidores NTP propios en timesyncd
- [ ] SSH solo con clave, sin root y en otro puerto
- [ ] Particionar, formatear con etiqueta y montar por UUID en fstab
- [ ] Swap en partición y en fichero, persistentes
- [ ] VG con dos discos, LV, ampliarlo con `--resizefs`
- [ ] Exportar por NFS, montarlo en el cliente y automontarlo con autofs
- [ ] Exportar y conectar un dispositivo con NBD
- [ ] ACLs (también por defecto) y `chattr +i`
- [ ] find por tamaño, fecha y permisos; grep con regex extendidas
- [ ] tar con compresión, rsync a otra máquina
- [ ] Certificado autofirmado con OpenSSL y leer sus fechas
- [ ] Repo Git con rama, merge y push a un remoto
- [ ] Usuario con caducidad, grupo secundario con `-aG`, límites en `limits.conf` y regla en sudoers
- [ ] Cliente LDAP con nslcd y creación de home en el login

# Recursos

Oficiales de la Linux Foundation:

- [Ficha del LFCS (dominios, precio, condiciones)](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/)
- [Important Instructions: LFCS](https://docs.linuxfoundation.org/tc-docs/certification/instructions-lfcs-and-lfce)
- [Candidate Handbook](https://docs.linuxfoundation.org/tc-docs/certification/lf-candidate-handbook)

Del curso de KodeKloud:

- [Prep Course - LFCS](https://kodekloud.com/courses/linux-foundation-certified-system-administrator-lfcs)
- [Índice de notas del curso](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification.md)
- [Prerequisites, Exam Objectives and Details](https://notes.kodekloud.com/docs/Prep-Course-Linux-Foundation-Certified-System-Administrator-LFCS-Certification/Introduction/Prerequisites-Exam-Objectives-and-Details/page.md)

Documentación de referencia:

- [Man pages de Ubuntu](https://manpages.ubuntu.com/)
- [Netplan](https://netplan.readthedocs.io/)
- [Autofs en la wiki de Ubuntu](https://help.ubuntu.com/community/Autofs)
- [Documentación de systemd](https://systemd.io/)
