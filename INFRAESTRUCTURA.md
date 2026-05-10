# INFRAESTRUCTURA.md - SportReserver

## Servidor de Produccion
- Proveedor: AWS EC2 (us-east-1)
- Instancia: t2.micro | ID: i-061a657627e1502df
- SO: Ubuntu Server 22.04 LTS (GNU/Linux 7.0.0-1004-aws x86_64)
- IP Publica: 3.81.91.94
- IP Privada: 172.31.41.63
- Clave SSH: sportreserver-key.pem (RSA)

## Versiones instaladas
- Nginx:    1.24.x   (nginx -v)
- MySQL:    8.0.x    (mysql --version)
- Node.js:  v20.20.2 (node -v)
- npm:      10.8.2   (npm -v)
- PM2:      7.0.1    (pm2 -v)

## Puertos abiertos (UFW)
- 22/tcp    SSH    ALLOW IN
- 80/tcp    HTTP   ALLOW IN
- 443/tcp   HTTPS  ALLOW IN
- Default:  deny incoming / allow outgoing

## Usuarios de servicio
- ubuntu:   usuario por defecto AWS (acceso SSH inicial)
- deployer: usuario despliegue con sudo (sin password SSH)
- www-data: proceso Nginx (automatico)

## Archivos de configuracion
- /etc/nginx/sites-available/default
- /etc/ssh/sshd_config
- /etc/mysql/mysql.conf.d/mysqld.cnf
- /home/ubuntu/.ssh/authorized_keys
