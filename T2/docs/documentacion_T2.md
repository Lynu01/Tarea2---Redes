# Documentación – Tarea Corta II

## Redes (IC 7602) – Verano 2026-2027

**Integrantes:** Evelyn Vanessa Ulate Obando

**Repositorio:** 

## 1. Introducción

En esta tarea se plantea el uso de Ansible para automatizar la instalación y configuración de un servidor VPN usando OpenVPN sobre Ubuntu. La idea principal es entender cómo funcionan los túneles de capa 3 mediante una interfaz TUN, la encapsulación sobre UDP, el reenvío de paquetes IPv4 (IP forwarding) y las reglas de NAT para que los clientes puedan salir a Internet a través del servidor.

**Nota importante:** esta tarea no se logró completar debido a su extensión y a la falta de tiempo. Se intentó empezar y revisar el material, pero no fue posible realizar la Tarea I y la II a la vez en el tiempo disponible. Por esta razón, la presente documentación proviene de lo que se logró extraer y resumir a partir del enunciado de la guía, sin implementación ni pruebas ejecutadas.

De acuerdo con el enunciado, la práctica se dividía principalmente en estas partes:

* Preparar el nodo de control con Ansible y verificar la conexión por SSH hacia la máquina virtual Ubuntu.

* Crear la estructura del proyecto (inventario, variables, playbook, roles, plantillas Jinja2 y handlers) para automatizar la instalación de OpenVPN, Easy-RSA y `nftables`.

* Generar la autoridad certificadora (CA), los certificados del servidor y de los clientes, configurar el firewall/NAT y generar los perfiles `.ovpn` de forma automática.

* Verificar la idempotencia del playbook y probar la conexión desde un cliente OpenVPN.

## 2. Requisitos para ejecutar el proyecto

Según lo indicado en la guía:

* Una computadora con Linux, macOS o Windows con WSL2 (Ubuntu) para correr Ansible.

* Ansible Core, Git y cliente SSH.

* Una máquina virtual con Ubuntu Server 24.04 LTS, acceso a Internet, SSH, Python 3 y permisos de `sudo`.

* Puertos abiertos en la VM o en la nube: `TCP 22` (SSH) y `UDP 1194` (OpenVPN).

* OpenVPN Connect (u otro cliente compatible) en la computadora cliente.

Para comprobar que Ansible quedó instalado:

```
ansible --version

```

## 3. Arquitectura y organización del proyecto

Según el enunciado, Ansible administra el servidor Ubuntu por SSH (puerto 22 TCP). El servidor ejecuta OpenVPN en el puerto 1194 UDP y levanta la interfaz virtual `tun0` con la IP `10.8.0.1`. Cuando un cliente se conecta recibe una IP de la red `10.8.0.0/24`, el tráfico viaja cifrado por el túnel y en el servidor pasa por el enrutamiento y NAT para salir a Internet.

```
[Ansible] --- (SSH / TCP 22) ---> [Servidor Ubuntu / OpenVPN (tun0: 10.8.0.1)] ---> [Forwarding + NAT] ---> [Internet IPv4]
                                                 ^
                                                 |
[Cliente OpenVPN (10.8.0.x)] --- (Túnel UDP 1194)

```

La estructura de carpetas solicitada para el proyecto es la siguiente:

```
T2/
├── .gitignore
├── site.yml
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── vpn.yml
└── roles/
    └── openvpn/
        ├── tasks/
        │   ├── main.yml
        │   ├── install.yml
        │   ├── pki.yml
        │   ├── network.yml
        │   ├── server.yml
        │   ├── clients.yml
        │   └── client.yml
        ├── handlers/
        │   └── main.yml
        └── templates/
            ├── nftables.conf.j2
            ├── server.conf.j2
            └── client.ovpn.j2

```

En el archivo `.gitignore` se deben excluir `/profiles/`, `*.ovpn`, `*.pem`, `*.key`, `*.p12` y `*.retry` para evitar subir llaves privadas o credenciales al repositorio.

**Todos los comandos de Ansible se ejecutan desde la carpeta `T2`.**

## 4. Preparación e inventario (pasos 5.1 y 5.2 de la guía)

### 4.1 Instalación de Ansible y prueba de SSH

En Ubuntu o WSL2 se instala Ansible Core junto con Git y el cliente SSH:

```
sudo apt update
sudo apt install -y ansible-core git openssh-client

```

Antes de usar Ansible hay que comprobar que se puede entrar por SSH a la máquina virtual con la llave privada (con permisos `600`) y que tiene Python 3 y `/dev/net/tun` disponible:

```
chmod 600 ~/.ssh/vpn-lab.pem
ssh -i ~/.ssh/vpn-lab.pem ubuntu@<IP_SERVIDOR>

```

### 4.2 Inventario, variables y playbook

En `inventory/hosts.ini` se define el grupo `[vpn]` con la IP del servidor, el usuario `ubuntu` y la ruta a la llave privada. Para verificar que Ansible conecta bien:

```
ansible-inventory -i inventory/hosts.ini --graph
ansible vpn -i inventory/hosts.ini -m ansible.builtin.ping

```

El módulo `ping` de Ansible no hace un ping ICMP, sino que prueba la conexión SSH y que Python funcione en el servidor remoto.

En `group_vars/vpn.yml` se guardan las variables principales: `vpn_endpoint`, `vpn_port` (1194), `vpn_network` (`10.8.0.0`), `vpn_netmask` (`255.255.255.0`), `vpn_cidr` (`10.8.0.0/24`), `vpn_dns` (`1.1.1.1`), la lista `vpn_clients` y las rutas de la PKI y la llave `tls-crypt`.

El archivo `site.yml` aplica el rol `openvpn` sobre el grupo `vpn` con `become: true`, y `roles/openvpn/tasks/main.yml` importa las tareas en orden (`install.yml`, `pki.yml`, `network.yml`, `server.yml` y `clients.yml`).

## 5. Automatización del servidor y certificados (pasos 5.3 a 5.6 de la guía)

### 5.1 Instalación de paquetes y PKI

En `install.yml` se usa el módulo `ansible.builtin.apt` para instalar `openvpn`, `easy-rsa`, `nftables`, `curl` y `tcpdump`, y se crea el directorio `/etc/openvpn/lab-pki` con permisos `0700`.

En `pki.yml` se automatiza Easy-RSA para inicializar la PKI, crear la autoridad certificadora (`TEC-Lab-CA`), generar el certificado y llave del servidor, crear los certificados individuales de cada cliente con `loop` y generar la llave `tls-crypt`. Se usa `creates` para que no regenere los certificados en ejecuciones futuras y `no_log: true` para no exponer información sensible en la salida.

### 5.2 Red, firewall, NAT y servicio OpenVPN

En `network.yml` se habilita `net.ipv4.ip_forward = 1` de manera persistente en `/etc/sysctl.d/99-vpn-forwarding.conf` y se aplica la plantilla `nftables.conf.j2` en `/etc/nftables.conf` (validando la sintaxis con `nft -c -f`). Las reglas permiten tráfico local, conexiones establecidas, ICMP, SSH en el puerto 22, OpenVPN en UDP 1194, el reenvío desde `tun0` hacia Internet y el `masquerade` en `postrouting`.

En `server.yml` se genera `/etc/openvpn/server/server.conf` a partir de `server.conf.j2` y se habilita el servicio `openvpn-server@server` con `systemd`. En `handlers/main.yml` se definen los handlers para recargar `nftables` y reiniciar OpenVPN solo cuando cambian sus archivos de configuración.

## 6. Perfiles de clientes y ejecución (pasos 5.7 a 5.9 de la guía)

Con `clients.yml` y `client.yml` se crea la carpeta local `profiles/` (con `delegate_to: localhost`), se leen los certificados y llaves del servidor usando el módulo `slurp` y se genera un archivo `.ovpn` autocontenido para cada cliente usando `client.ovpn.j2`.

Para validar sintaxis y correr el playbook:

```
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini site.yml

```

Al correrlo una segunda vez seguida debería dar `changed=0` para comprobar la idempotencia.

Para verificar el estado del servicio y la red desde el nodo de control:

```
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "systemctl is-active openvpn-server@server"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "ip -4 addr show tun0"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "ss -lunp"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "nft list ruleset"

```

Para la prueba del cliente (paso 5.9), se consulta la IP pública antes y después de conectar el perfil `.ovpn` en OpenVPN Connect usando `curl -4 https://api.ipify.org` y se prueba conectividad al servidor con `ping 10.8.0.1`.

*(No se incluyen resultados reales, capturas ni video porque no se logró implementar ni ejecutar la tarea.)*

## 7. Problemas y observaciones

* **Falta de tiempo y extensión de la tarea:** no fue posible completar la Tarea 1 y la Tarea 2 a la vez dentro del tiempo disponible. Aunque se intentó empezar la Tarea 2, por su extensión solo se alcanzó a revisar el enunciado y armar esta documentación base.

* **Ausencia de entorno ejecutado:** al no llegar a levantar la máquina virtual ni correr los playbooks, toda la información descrita aquí se extrajo meramente del enunciado de la tarea.

* **Complejidad de la automatización:** entre configurar la VM, las reglas de `nftables`, Easy-RSA y las plantilas Jinja2 en Ansible, la tarea requiere bastante tiempo de pruebas que no tuvimos.

## 8. Recomendaciones

1. **Probar la conexión SSH antes de usar Ansible.** Si SSH no conecta a mano, Ansible tampoco va a poder entrar al servidor.

2. **Usar `--syntax-check` antes de ejecutar el playbook.** Ahorra bastante tiempo detectando errores de formato o de indentación en YAML.

3. **Configurar el `.gitignore` desde el inicio.** Así se evita subir por accidente llaves `.pem`, `.key` o perfiles `.ovpn` al repositorio.

4. **Revisar los puertos del firewall en la nube.** Si el puerto UDP 1194 no está abierto en el grupo de seguridad de la VM, el cliente nunca se va a poder conectar.
   5.**No dejar la CA en el mismo servidor en producción.** Para la tarea se simplifica así y sin contraseña en las llaves, pero en un entorno real no es seguro.

5. **Verificar los permisos de `sudo` en la VM.** Si el usuario pide contraseña hay que acordarse de agregar `--ask-become-pass` al correr `ansible-playbook`.

6. **Hacer commits después de cada subsección.** Además de ser requisito de la guía, ayuda a devolverse si algo se rompe.

7. **Revisar que la red del VPN no choque con otras redes.** Si se cambia `10.8.0.0/24`, hay que cambiar `vpn_network`, `vpn_netmask` y `vpn_cidr` al mismo tiempo.

8. **Usar `no_log: true` en tareas con llaves o certificados.** Evita que queden expuestos en la consola cuando corre el playbook.

9. **Empezar con suficiente tiempo de anticipación.** Cuando se juntan varias tareas extensas, entre preparar la VM, escribir los roles y grabar el video no alcanza el tiempo.

## 9. Conclusiones

 1. Ansible permite automatizar la configuración de un servidor completo sin tener que repetir comandos manualmente por SSH.

 2. Separar el proyecto en inventario, variables, roles, plantillas y handlers hace que sea mucho más ordenado y fácil de mantener.

 3. La idempotencia asegura que correr el mismo playbook varias veces no dañe la configuración ni regenere certificados que ya existen.

 4. OpenVPN con interfaz TUN trabaja en capa 3 y transporta los paquetes IP cifrados sobre UDP.

 5. Usar certificados X.509 individuales con una CA y `tls-crypt` mejora bastante la seguridad de la autenticación.

 6. Sin habilitar `net.ipv4.ip_forward` y el `masquerade` en `nftables`, el cliente se conecta al túnel pero no puede salir a Internet.

 7. Las plantillas Jinja2 facilitan generar archivos de configuración dinámicos como `server.conf`, `nftables.conf` y los perfiles `.ovpn`.

 8. Los handlers evitan reiniciar servicios innecesariamente cuando no hubo cambios en la configuración.

 9. El módulo `slurp` junto con `delegate_to: localhost` permite traer los certificados y armar los perfiles de cliente de forma automática.

10. Esta tarea requiere una buena planificación del tiempo, ya que combinarla con la Tarea 1 hizo imposible completarla antes de la fecha límite.