# Tarea Corta II

Redes (IC 7602), Tecnológico de Costa Rica, verano 2026 a 2027

Integrantes: Daniel Campos - 2023117952

Este proyecto instala y configura un servidor OpenVPN en Ubuntu Server 24.04 LTS usando Ansible. Con un solo comando se crean los certificados, se configura la red y se generan los perfiles de los clientes.

## 1. Arquitectura

```mermaid
flowchart LR
    A["Nodo de control<br/>Ansible"] -->|"SSH, TCP 22"| S["Servidor Ubuntu<br/>OpenVPN, tun0 10.8.0.1"]
    C["Clientes VPN<br/>10.8.0.x"] <-->|"Túnel cifrado, UDP 1194"| S
    S -->|"Forwarding y NAT"| I["Internet IPv4"]
```

Ansible administra el servidor por SSH. Cada cliente envía sus paquetes IP a una interfaz TUN. OpenVPN los cifra y los manda dentro de datagramas UDP. El servidor los descifra, los reenvía y cambia la IP de origen con NAT.

## 2. Requisitos

1. Una computadora con Linux, macOS o WSL2 con Ansible Core, Git y un cliente SSH.
2. Una máquina virtual dedicada con Ubuntu Server 24.04 LTS, Python 3, un usuario con sudo y sin otro firewall activo.
3. OpenVPN Connect u otro cliente compatible.
4. El puerto TCP 22 abierto para el nodo de control y el puerto UDP 1194 abierto para los clientes.

## 3. Estructura

```
T2/
├── README.md
├── .gitignore
├── site.yml
├── inventory/hosts.ini
├── group_vars/vpn.yml
└── roles/openvpn/
    ├── tasks/       main, install, pki, network, server, clients, client
    ├── handlers/    main.yml
    └── templates/   nftables.conf.j2, server.conf.j2, client.ovpn.j2
```

## 4. Instrucciones

### 4.1 Instalar Ansible

En Ubuntu o WSL

```bash
sudo apt update
sudo apt install -y ansible-core git openssh-client
ansible --version
```

En macOS

```bash
brew install ansible
```

### 4.2 Configurar

En `inventory/hosts.ini` se ponen la IP, el usuario y la llave del servidor. Todo va en una sola línea.

```ini
[vpn]
vpn-server ansible_host=203.0.113.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/vpn-lab.pem
```

En `group_vars/vpn.yml` se cambian `vpn_endpoint` (IP o dominio que ven los clientes) y `vpn_clients`.

### 4.3 Probar la conexión

Desde la carpeta `T2`

```bash
chmod 600 ~/.ssh/vpn-lab.pem
ansible-inventory -i inventory/hosts.ini --graph
ansible vpn -i inventory/hosts.ini -m ansible.builtin.ping
```

### 4.4 Ejecutar

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini site.yml
ls -l profiles/
```

Si sudo pide contraseña, agregue `--ask-become-pass`.

### 4.5 Verificar

```bash
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "systemctl is-active openvpn-server@server"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "ip -4 addr show tun0"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "ss -lunp"
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "nft list ruleset"
```

### 4.6 Conectar un cliente

Importe en OpenVPN Connect un archivo de `profiles/`. Use un perfil distinto en cada dispositivo. Antes y después de conectar, ejecute

```bash
curl -4 https://api.ipify.org
ip -4 route        # en macOS  netstat -rn -f inet
ping 10.8.0.1
```

### 4.7 Problemas comunes

```bash
ansible vpn -i inventory/hosts.ini -b -m ansible.builtin.command -a "journalctl -u openvpn-server@server -n 50 --no-pager"
```

Si el cliente no conecta, revise `vpn_endpoint` y la regla UDP 1194 de la nube o del hipervisor.

## 5. Conclusiones

1. Describir el servidor en archivos permite repetir la instalación sin depender de la memoria de nadie.
2. La idempotencia permite ejecutar el playbook de nuevo sin regenerar certificados, gracias a `creates` en los comandos.
3. Separar inventario, variables y rol deja cambiar de servidor o de clientes sin reescribir las tareas.
4. Los handlers evitan reinicios innecesarios porque solo corren cuando algo cambia.
5. Un túnel TUN trabaja con paquetes IP, así que basta para enrutar tráfico sin transportar tramas Ethernet.
6. UDP evita que dos capas de TCP retransmitan los mismos datos.
7. Un certificado por cliente permite distinguir quién se conecta y deja la puerta abierta a revocar accesos.
8. Sin IP forwarding el servidor recibe los paquetes del túnel pero no los reenvía.
9. NAT permite que clientes con IP privada salgan a Internet usando la dirección del servidor.
10. Cifrar el túnel protege el camino hasta el servidor. Desde ahí hacia Internet la seguridad depende de cada protocolo, como HTTPS.

## 6. Recomendaciones

1. Guardar la CA en una máquina separada del servidor VPN.
2. Proteger las llaves privadas con frase de paso.
3. Definir cómo se revocan y renuevan los certificados.
4. Limitar el puerto SSH a las IP que administran el servidor.
5. Entregar cada perfil por un canal seguro.
6. Cifrar con Ansible Vault cualquier secreto que deba guardarse con el proyecto.
7. Probar los cambios en una máquina de laboratorio antes de aplicarlos.
8. Revisar los registros de OpenVPN y los contadores de nftables con regularidad.
9. Mantener actualizados Ubuntu, OpenVPN y Easy-RSA.
10. Revisar el tráfico IPv6 del cliente, porque esta VPN solo cubre IPv4.
