___
#linux #active
____

## Nmap

### Identificación de Puertos

```sh
namp -p- --open -sS -n -Pn -vvv --min-rate 5000 -oG all_ports 10.129.248.117

### Solo detección de puerto 22 y 80
```

### Identificación de Servicios en los puertos escaneados

```sh
nmap -p22,80 -sCV -vvv --min-rate 5000 -oN services 10.129.248.117

PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 10.0p2 Ubuntu 5ubuntu5.4 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    syn-ack ttl 63 nginx 1.28.0 (Ubuntu)
| http-methods: 
|_  Supported Methods: OPTIONS HEAD GET
|_http-title: Intranet | Document Archiving Service
|_http-server-header: nginx/1.28.0 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

### Página Web

Al ingresar por la IP vemos que nos redirige al host paperwork.htb, asi que lo agrego.

```sh
nano /etc/hosts

# agregamos esta linea
10.129.248.117 paperwork.htb
```

y vemos la página web que es un portal de ingreso, pero con un aviso de mantenimiento.

Tiene un link para un archivo, lo descargamos para ver que contiene:

```sh
# Contiene un srcipt en python
server.py -> nos da la pista de 1515 como puerto
```

al googlearlo vemos que corresponde al puerto del servidor LPD, y el portal nos da la 'Target QUEUE: archive_intake', nos conectamos con un script por python
