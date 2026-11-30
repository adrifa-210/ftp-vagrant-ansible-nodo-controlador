# Memoria de la Práctica 3: FTP con Vagrant y Ansible

- **Autor:** Adrián Fernández Álvarez
- **Asignatura:** Despliegue de Aplicaciones Web (DAW2)
- **Repositorio:** [https://github.com/adrifa-210/ftp-vagrant-ansible-nodo-controlador](https://github.com/adrifa-210/ftp-vagrant-ansible-nodo-controlador)
- **Fecha:** Noviembre 2026

---

## 1. Objetivo del proyecto

El objetivo de esta práctica es desplegar de forma automatizada una infraestructura compuesta por tres máquinas virtuales Debian Bookworm en una red privada (`192.168.57.0/24`) mediante **Vagrant** y **Ansible**, configurando los servicios de DNS (BIND9), servidor web (Apache2) y servidor FTP seguro (vsftpd con TLS explícito).

| Máquina | Hostname | IP | Función |
|---|---|---|---|
| `dns` | `dns.adrian.test` | `192.168.57.5` | Servidor DNS (BIND9) |
| `ansible` | `ansible.adrian.test` | `192.168.57.6` | Nodo controlador de Ansible |
| `negocio` | `negocio.adrian.test` | `192.168.57.7` | Servidor Web (Apache2) + FTP seguro (vsftpd) |

---

## 2. Licencia

Se ha elegido la licencia **GNU General Public License v3.0 (GPL-3.0)** para el proyecto. El texto completo se encuentra en el fichero `LICENSE` en la raíz del repositorio.

---

## 3. Infraestructura con Vagrant

### 3.1. Vagrantfile

Se ha definido un `Vagrantfile` que crea las tres máquinas virtuales basadas en `debian/bookworm64` en una red privada común:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.equipo.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
  end

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.equipo.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
  end

  config.vm.define "ansible" do |ansible|
    ansible.vm.hostname = "ansible.equipo.test"
    ansible.vm.network "private_network", ip: "192.168.57.6"
    ansible.vm.provision "shell", path: "script/ansible.sh"
  end
end
```

### 3.2. Comprobación: `vagrant status`

Tras ejecutar `vagrant up`, las tres máquinas aparecen en estado `running`:

![vagrant status mostrando las 3 VMs en running](docs/2026-11/powershell_66YknGSiDT.png)

### 3.3. Script de aprovisionamiento del nodo controlador

El fichero `script/ansible.sh` instala Ansible, copia las claves privadas de las VMs gestionadas, copia todos los ficheros de configuración y playbooks, instala las dependencias de Ansible Galaxy (`community.crypto`) y ejecuta los tres playbooks de aprovisionamiento:

```bash
#!/usr/bin/env bash
set -xeu

apt-get update
apt-get install -y ansible ansible-lint whois

mkdir -p ./private_keys/{dns,negocio}
cp -vf /vagrant/.vagrant/machines/dns/virtualbox/private_key ./private_keys/dns.key.rsa
cp -vf /vagrant/.vagrant/machines/negocio/virtualbox/private_key ./private_keys/negocio.key.rsa
chown vagrant:vagrant ./private_keys/*
chmod 600 ./private_keys/*

cp -vf /vagrant/ansible.cfg .
cp -vf /vagrant/inventory.yml .
cp -vf /vagrant/requirements.yml .
cp -vrf /vagrant/dns .
cp -vrf /vagrant/web .
cp -vrf /vagrant/ftp .
cp -vf /vagrant/vault_pass.txt ./.vault_pass.txt
chmod 0600 ./.vault_pass.txt

ansible-galaxy collection install -r requirements.yml
ansible-playbook dns/dns.yml
ansible-playbook web/web.yml
ansible-playbook ftp/ftp.yml --vault-password-file ./.vault_pass.txt
```

### 3.4. Comprobación: `vagrant provision ansible`

La siguiente captura muestra la ejecución completa del aprovisionamiento del nodo controlador, la comprobación del inventario (`ansible-inventory --graph`), el test de conectividad (`ansible all -m ping`) y la ejecución de `uptime` en ambas máquinas gestionadas:

![vagrant provision ansible + ansible-inventory + ping + uptime](docs/2026-11/powershell_CJQ8lVchrN.png)

---

## 4. Configuración de Ansible

### 4.1. Fichero `ansible.cfg`

Define las opciones comunes de Ansible para las conexiones SSH:

```ini
[defaults]
inventory = inventory.yml
remote_user = vagrant
host_key_checking = False
interpreter_python = auto_silent
```

- `inventory`: fichero de inventario por defecto.
- `remote_user`: usuario SSH (`vagrant`).
- `host_key_checking = False`: desactiva la verificación de la identidad del servidor SSH para simplificar las conexiones en esta práctica (no usar en producción).

### 4.2. Inventario `inventory.yml`

```yaml
all:
  hosts:
    dns:
      ansible_host: 192.168.57.5
      ansible_ssh_private_key_file: ./private_keys/dns.key.rsa
    negocio:
      ansible_host: 192.168.57.7
      ansible_ssh_private_key_file: ./private_keys/negocio.key.rsa
```

### 4.3. Dependencias `requirements.yml`

```yaml
collections:
  - name: community.crypto
```

### 4.4. Comprobación: instalación de `community.crypto`

![ansible-galaxy collection install community.crypto](docs/2026-11/Antigravity_IDE_3mMfjouRn3.png)

---

## 5. Provisionamiento del servidor DNS (`dns.adrian.test`)

### 5.1. Estructura del directorio `dns/`

```
dns/
├── dns.yml
└── files/
    ├── db.192.168.57
    ├── db.adrian.test
    ├── named.conf.local
    └── named.conf.options
```

### 5.2. Opciones generales de BIND (`named.conf.options`)

Se define una ACL `red_privada` que incluye `localhost` y la red `192.168.57.0/24`. La recursión se habilita únicamente para los equipos de esa ACL:

```
acl "red_privada" {
    localhost;
    192.168.57.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-recursion { red_privada; };
    allow-query { red_privada; };

    listen-on { 127.0.0.1; 192.168.57.5; };
    listen-on-v6 { none; };

    forwarders {
        8.8.8.8;
        1.1.1.1;
    };

    dnssec-validation auto;
};
```

### 5.3. Declaración de zonas (`named.conf.local`)

Se declaran la zona directa `adrian.test` y la zona inversa `57.168.192.in-addr.arpa`, apuntando a los ficheros en `/var/lib/bind/`:

```
zone "adrian.test" {
    type master;
    file "/var/lib/bind/db.adrian.test";
};

zone "57.168.192.in-addr.arpa" {
    type master;
    file "/var/lib/bind/db.192.168.57";
};
```

### 5.4. Zona directa (`db.adrian.test`)

Contiene el SOA, el NS, los registros A para los tres servidores y los CNAME `www` y `ftp` que apuntan a `negocio`:

```
$TTL    604800
@       IN      SOA     dns.adrian.test. admin.adrian.test. (
                        2026112901      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Negative Cache TTL

@       IN      NS      dns.adrian.test.

dns     IN      A       192.168.57.5
ansible IN      A       192.168.57.6
negocio IN      A       192.168.57.7

www     IN      CNAME   negocio
ftp     IN      CNAME   negocio
```

### 5.5. Zona inversa (`db.192.168.57`)

Cada registro PTR asocia el último octeto de la IP con su nombre FQDN:

```
$TTL    604800
@       IN      SOA     dns.adrian.test. admin.adrian.test. (
                        2026112901      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Negative Cache TTL

@       IN      NS      dns.adrian.test.

5       IN      PTR     dns.adrian.test.
6       IN      PTR     ansible.adrian.test.
7       IN      PTR     negocio.adrian.test.
```

### 5.6. Playbook `dns/dns.yml`

El playbook instala `bind9`, copia las configuraciones a `/etc/bind/` y los ficheros de zona a `/var/lib/bind/` (con propietario `bind:bind`), valida la configuración y ambas zonas con `named-checkconf` y `named-checkzone`, y reinicia el servicio si algo ha cambiado mediante un handler:

```yaml
- name: Provisionar el servidor DNS
  hosts: dns
  become: true

  tasks:
    - name: Instalar BIND
      ansible.builtin.apt:
        name: bind9
        state: present
        update_cache: true

    - name: Copiar opciones de BIND
      ansible.builtin.copy:
        src: files/named.conf.options
        dest: /etc/bind/named.conf.options
        owner: root
        group: bind
        mode: "0644"
      notify: Reiniciar BIND

    - name: Copiar definición de zonas
      ansible.builtin.copy:
        src: files/named.conf.local
        dest: /etc/bind/named.conf.local
        owner: root
        group: bind
        mode: "0644"
      notify: Reiniciar BIND

    - name: Copiar archivos de zona
      ansible.builtin.copy:
        src: "files/{{ item }}"
        dest: "/var/lib/bind/{{ item }}"
        owner: bind
        group: bind
        mode: "0644"
      loop:
        - db.adrian.test
        - db.192.168.57
      notify: Reiniciar BIND

    - name: Validar configuración de BIND
      ansible.builtin.command: named-checkconf
      changed_when: false

    - name: Validar zona directa
      ansible.builtin.command:
        argv:
          - named-checkzone
          - adrian.test
          - /var/lib/bind/db.adrian.test
      changed_when: false

    - name: Validar zona inversa
      ansible.builtin.command:
        argv:
          - named-checkzone
          - 57.168.192.in-addr.arpa
          - /var/lib/bind/db.192.168.57
      changed_when: false

    - name: Habilitar e iniciar BIND
      ansible.builtin.service:
        name: bind9
        enabled: true
        state: started

  handlers:
    - name: Reiniciar BIND
      ansible.builtin.service:
        name: bind9
        state: restarted
```

### 5.7. Comprobación: ejecución del playbook DNS

![ansible-playbook dns/dns.yml ejecutado con éxito](docs/2026-11/Antigravity_IDE_NELcw6Nnk7.png)

Todas las tareas finalizan correctamente: instalación de BIND, copia de los ficheros de configuración y zonas, validación de la configuración (`named-checkconf`), validación de la zona directa e inversa (`named-checkzone`), y reinicio del servicio BIND.

### 5.8. Configuración del DNS en el equipo anfitrión

Se configura la IP `192.168.57.5` como servidor DNS preferido en el adaptador de red de Windows para poder resolver los nombres `www.adrian.test` y `ftp.adrian.test` desde el navegador y el cliente FTP:

![Configuración de red Windows con DNS 192.168.57.5](docs/2026-11/Antigravity_IDE_q81S1JNRI1.png)

### 5.9. Comprobación: resolución de nombres DNS

Mediante `nslookup` se verifica la resolución directa de `www.adrian.test` y `ftp.adrian.test` (ambos apuntan a `negocio.adrian.test` / `192.168.57.7`) y la resolución inversa de `192.168.57.7`:

![nslookup www.adrian.test, ftp.adrian.test y resolución inversa](docs/2026-11/Antigravity_IDE_gk6F29LGgI.png)

También se comprueba desde el equipo anfitrión con PowerShell:

![nslookup www.adrian.test desde Windows](docs/2026-11/Antigravity_IDE_lDZXjgeC4e.png)

---

## 6. Provisionamiento del servidor web (`www.adrian.test`)

### 6.1. Estructura del directorio `web/`

```
web/
├── files/
│   └── index.html
└── web.yml
```

### 6.2. Página de prueba (`index.html`)

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Servidor web del proyecto</title>
  </head>
  <body>
    <h1>Servidor web de equipo.test</h1>
  </body>
</html>
```

### 6.3. Playbook `web/web.yml`

Instala Apache2, copia la página de prueba a `/var/www/html/index.html` y deja el servicio habilitado y activo, con un handler que lo reinicia si el contenido cambia:

```yaml
- name: Provisionar el servidor web
  hosts: negocio
  become: true

  tasks:
    - name: Instalar Apache
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true

    - name: Publicar la página de prueba
      ansible.builtin.copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"
      notify: Reiniciar Apache

    - name: Habilitar e iniciar Apache
      ansible.builtin.service:
        name: apache2
        enabled: true
        state: started

  handlers:
    - name: Reiniciar Apache
      ansible.builtin.service:
        name: apache2
        state: restarted
```

### 6.4. Comprobación: ejecución del playbook web

![ansible-playbook web/web.yml ejecutado con éxito](docs/2026-11/Antigravity_IDE_YilIFAkNZF.png)

### 6.5. Comprobación: página web servida por Apache

Accediendo a `http://www.adrian.test` (antes de modificarla mediante FTP) se muestra la página de prueba:

![Página web inicial en http://www.adrian.test](docs/2026-11/brave_6YjW1Fl3S7.png)

---

## 7. Provisionamiento del servidor FTP (`ftp.adrian.test`)

### 7.1. Estructura del directorio `ftp/`

```
ftp/
├── files/
│   ├── vsftpd.chroot_list
│   └── vsftpd.conf
├── vars/
│   ├── vault.yml
│   └── vault.yml.example
└── ftp.yml
```

### 7.2. Configuración de vsftpd (`vsftpd.conf`)

```ini
listen=YES
listen_ipv6=NO
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd.chroot_list
allow_writeable_chroot=YES

pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=192.168.57.7

xferlog_enable=YES
xferlog_std_format=NO
log_ftp_protocol=YES
vsftpd_log_file=/var/log/vsftpd.log

ssl_enable=YES
allow_anon_ssl=NO
force_local_logins_ssl=YES
force_local_data_ssl=YES
ssl_tlsv1=YES
ssl_sslv2=NO
ssl_sslv3=NO
require_ssl_reuse=NO
ssl_ciphers=HIGH
rsa_cert_file=/etc/ssl/ftp/adrian.test.crt
rsa_private_key_file=/etc/ssl/ftp/adrian.test.key
```

Explicación de las directivas principales:

| Directiva | Valor | Función |
|---|---|---|
| `listen=YES` | Modo independiente (standalone) | El servicio se ejecuta de forma independiente, sin depender de `inetd` |
| `listen_ipv6=NO` | Solo IPv4 | Limita la escucha a conexiones IPv4 |
| `anonymous_enable=NO` | Sin acceso anónimo | Rechaza cualquier intento de acceso anónimo |
| `local_enable=YES` | Usuarios locales | Permite el acceso a usuarios autenticados del sistema |
| `chroot_local_user=YES` | Enjaulado por defecto | Enjaula a todos los usuarios en su directorio personal |
| `chroot_list_enable=YES` | Lista de excepciones | Los usuarios listados en `chroot_list_file` quedan **exentos** del enjaulamiento |
| `allow_writeable_chroot=YES` | Escritura en jaula | Permite que los usuarios enjaulados tengan permisos de escritura en su directorio raíz |
| `ssl_enable=YES` | TLS explícito (FTPES) | Habilita el cifrado TLS para las conexiones FTP |
| `force_local_logins_ssl=YES` | Autenticación cifrada | Obliga a que las credenciales se envíen siempre por canal cifrado |
| `force_local_data_ssl=YES` | Datos cifrados | Obliga a que las transferencias de datos utilicen cifrado TLS |

### 7.3. Lista de usuarios no enjaulados (`vsftpd.chroot_list`)

```
ana
```

La usuaria `ana` aparece en esta lista, por lo que **no está enjaulada** y puede navegar fuera de su directorio personal, en particular a `/var/www/html` para publicar páginas web.

### 7.4. Ansible Vault

Las contraseñas de los usuarios `juan` y `ana` se almacenan como hashes SHA-512 en `ftp/vars/vault.yml`, cifrado con Ansible Vault. El fichero `vault.yml.example` muestra la estructura sin cifrar como referencia:

```yaml
ftp_password_hashes:
  juan: '$6$HASH_SHA512_COMPLETO_DE_JUAN'
  ana: '$6$HASH_SHA512_COMPLETO_DE_ANA'
```

La contraseña del vault se almacena en `vault_pass.txt` y se pasa al playbook con `--vault-password-file`.

### 7.5. Playbook `ftp/ftp.yml`

El playbook realiza las siguientes tareas:

1. Instala `vsftpd` y `python3-cryptography`
2. Crea los grupos `ftpusers` y `webpublish`
3. Crea los usuarios locales `juan` y `ana` con las contraseñas del vault
4. Añade a `ana` al grupo `webpublish`
5. Configura `/var/www/html` con permisos `2775` para el grupo `webpublish` (bit SGID para que los nuevos archivos hereden el grupo)
6. Genera un certificado TLS autofirmado con la colección `community.crypto`:
   - Clave privada RSA de 2048 bits
   - CSR con `common_name: adrian.test` y SANs para `ftp.adrian.test` y `www.adrian.test`
   - Certificado X.509 autofirmado con validez de 1 año
7. Copia la configuración de vsftpd y la lista de usuarios no enjaulados
8. Habilita e inicia el servicio vsftpd

```yaml
---
- name: Provisionar el servidor FTP
  hosts: negocio
  become: true
  vars:
    cert_dir: "/etc/ssl/ftp"
    domain_name: "adrian.test"
  vars_files:
    - vars/vault.yml

  tasks:
    # ... (ver fichero completo en el repositorio)

  handlers:
    - name: Reiniciar vsftpd
      ansible.builtin.service:
        name: vsftpd
        state: restarted
```

---

## 8. Pruebas con cliente FTP (WinSCP)

### 8.1. Conexión de `ana` por FTPES (`ftp.adrian.test`)

Se conecta como `ana` al servidor `ftp.adrian.test` usando el protocolo FTP con **cifrado TLS/SSL explícito** (puerto 21). Se observa que la conexión se establece por nombre de servidor, no por IP:

![WinSCP - Inicio de sesión de ana con FTPES en ftp.adrian.test](docs/2026-11/WinSCP_VcpF3CU9Uh.png)

### 8.2. Subida de `index.html` como `ana` a `/var/www/html`

La usuaria `ana`, al no estar enjaulada, puede navegar a `/var/www/html` y subir un archivo `index.html` modificado. La captura muestra el diálogo de subida y la ruta remota `/var/www/html/`:

![WinSCP - ana subiendo index.html a /var/www/html](docs/2026-11/WinSCP_bkoqhxMxdC.png)

### 8.3. Comprobación: página web modificada

Tras la subida por FTP, al acceder a `http://www.adrian.test` se muestra la página modificada, confirmando que la subida ha tenido éxito:

![Página web modificada en http://www.adrian.test](docs/2026-11/brave_37EYHQlU4W.png)

### 8.4. Conexión de `juan` por FTPES (`ftp.adrian.test`)

Se conecta como `juan` al servidor `ftp.adrian.test` con FTP cifrado TLS/SSL explícito:

![WinSCP - Inicio de sesión de juan con FTPES en ftp.adrian.test](docs/2026-11/WinSCP_hvK1S0yXMS.png)

### 8.5. Comprobación: `juan` enjaulado en su directorio personal

El usuario `juan` queda limitado a su directorio personal (`/`), sin posibilidad de navegar fuera de él. El panel derecho muestra únicamente la raíz de su jaula:

![WinSCP - juan enjaulado en su directorio /](docs/2026-11/WinSCP_QM8BRbxYCs.png)

---

## 9. Conexión SSH al nodo controlador

Desde el equipo anfitrión se accede al nodo controlador mediante `vagrant ssh ansible`:

![vagrant ssh ansible](docs/2026-11/powershell_fR5WPPYcld.png)

---

## 10. Conclusión

Se ha completado el despliegue automatizado de la infraestructura con los siguientes resultados verificados:

- [x] Las tres máquinas virtuales (`dns`, `negocio`, `ansible`) se crean y ejecutan correctamente con `vagrant up`.
- [x] El servidor DNS resuelve las zonas directa e inversa de `adrian.test` correctamente.
- [x] Los CNAME `www` y `ftp` apuntan a `negocio.adrian.test` (`192.168.57.7`).
- [x] Apache sirve la página web en `http://www.adrian.test`.
- [x] vsftpd funciona con FTP explícito sobre TLS (FTPES) con certificado autofirmado.
- [x] El acceso anónimo está deshabilitado; solo los usuarios locales autenticados pueden acceder.
- [x] Los usuarios `juan` y `ana` se autentican correctamente con sus credenciales.
- [x] `juan` queda enjaulado en su directorio personal.
- [x] `ana` puede navegar a `/var/www/html` y subir páginas web que Apache sirve correctamente.
- [x] Todos los cambios están subidos al repositorio de GitHub.
- [x] Clonando el repositorio y ejecutando `vagrant up` todo funciona correctamente.
