# Despliegue automatizado de servidor FTP seguro con Vagrant y Ansible

- **Autor:** Adrián Fernández
- **Repositorio:** [https://github.com/adrifa-210/ftp-vagrant-ansible-nodo-controlador](https://github.com/adrifa-210/ftp-vagrant-ansible-nodo-controlador)
- **Licencia:** [GNU General Public License v3.0 (GPL-3.0)](LICENSE)
- **Memoria:** [Documentación completa del proceso](docs/memoria.md)

## Objetivo del proyecto

Este proyecto tiene como objetivo automatizar el despliegue y la configuración de una infraestructura compuesta por tres máquinas virtuales (`debian/bookworm64`) en una red privada (`192.168.57.0/24`) utilizando **Vagrant** y **Ansible** con un nodo controlador dedicado:

| Máquina | Hostname | Dirección IP | Función |
| :--- | :--- | :--- | :--- |
| `dns` | `dns.adrian.test` | `192.168.57.5` | Servidor DNS (BIND9) con zona directa e inversa |
| `ansible` | `ansible.adrian.test` | `192.168.57.6` | Nodo controlador de Ansible |
| `negocio` | `negocio.adrian.test` | `192.168.57.7` | Servidor Web (Apache2) y servidor FTP seguro (vsftpd con TLS explícito) |

> **Nota:** En la documentación base de la práctica se utiliza `equipo.test` como dominio de referencia, sustituido aquí por `adrian.test`.

El entorno permite:
1. Resolver los nombres de los servicios (`dns`, `negocio`, `www`, `ftp`) mediante BIND9.
2. Servir contenido web con Apache2 en `http://www.adrian.test/`.
3. Transferir archivos de forma segura mediante FTP explícito sobre TLS (`ftpes://ftp.adrian.test`) con `vsftpd`, restringiendo el acceso a usuarios locales autenticados, enjaulando usuarios en su directorio personal y permitiendo la publicación de contenido web en `/var/www/html`.

## Herramientas utilizadas

- **Git y GitHub:** Control de versiones, gestión del repositorio y seguimiento de tareas mediante GitHub Projects e Issues.
- **Vagrant:** Definición de la infraestructura como código (`Vagrantfile`) y gestión del ciclo de vida de las máquinas virtuales.
- **VirtualBox:** Hipervisor encargado de ejecutar las máquinas virtuales Debian Bookworm.
- **Ansible:** Automatización del aprovisionamiento de servicios mediante *playbooks*, inventario YAML (`inventory.yml`), *Ansible Vault* para credenciales y la colección `community.crypto` para certificados autofirmados.
- **BIND9:** Servicio DNS para la resolución directa e inversa de la red privada.
- **Apache2:** Servidor HTTP para la publicación del sitio web.
- **vsftpd:** Servidor FTP configurado en modo independiente (IPv4), con cifrado TLS explícito y control de acceso por usuarios.
- **Cliente FTP (FileZilla / WinSCP):** Para verificar las conexiones seguras (`FTPES`), permisos de enjaulado y subida de archivos.

## Requisitos previos

Para poner en marcha el proyecto en tu equipo local necesitarás tener instalado:

- [Git](https://git-scm.com/)
- [VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://developer.hashicorp.com/vagrant)
- Un cliente FTP compatible con TLS explícito (por ejemplo, [FileZilla](https://filezilla-project.org/) o [WinSCP](https://winscp.net/))

## Instrucciones iniciales de uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/adrifa-210/ftp-vagrant-ansible-nodo-controlador.git
   cd ftp-vagrant-ansible-nodo-controlador
   ```

2. **Levantar la infraestructura con Vagrant:**
   ```bash
   vagrant up
   ```

3. **Comprobar el estado de las máquinas virtuales:**
   ```bash
   vagrant status
   ```
   Deben aparecer las tres máquinas (`dns`, `negocio` y `ansible`) en estado `running`.

4. **Acceder al nodo controlador de Ansible:**
   ```bash
   vagrant ssh ansible
   ```

5. **Verificar la conectividad con Ansible y ejecutar los playbooks:**
   Dentro del nodo `ansible`, comprobar el inventario y la conexión SSH hacia los nodos gestionados:
   ```bash
   ansible-inventory --graph
   ansible all -m ping
   ```
   A continuación, ejecutar los playbooks de aprovisionamiento (DNS, Web y FTP) o aprovisionar mediante `vagrant provision ansible` conforme se vayan incorporando al proyecto.
