README
Catalina Marambio


Parte 1. Personalización de la máquina virtual


# Cambiar nombre del host
sudo hostnamectl set-hostname marambio_catalina
hostname

# Personalizar prompt de la terminal
nano ~/.bashrc
(agregado al final)
PS1='\[\e[1;32m\][\u@\h \W]\$\[\e[0m\] '
source ~/.bashrc


Parte 2. Navegación y archivos


# Listar contenido de /var/log y guardarlo
ls -l /var/log > lista_logs.txt
cat lista_logs.txt

# Crear directorio de respaldo
sudo mkdir /home/backup_marambio
ls /home

# Copiar /etc al directorio backup
sudo cp -r /etc /home/backup_marambio/
ls /home/backup_marambio


Parte 3. Permisos y procesos


# Crear archivo con permisos 750
touch /home/catalina/seguro_catalina.txt
chmod 750 /home/catalina/seguro_catalina.txt
ls -l /home/catalina/seguro_catalina.txt

# Crear grupo y agregar al usuario
sudo groupadd sys_marambio
sudo usermod -aG sys_marambio catalina
groups catalina

Parte 4. Seguridad y Monitorización

# Configuración de firewall
sudo ufw reset
sudo ufw default deny incoming
sudo ufw allow 22
sudo ufw allow 8080
sudo ufw enable
sudo ufw status

# Ejecutar Lynis y guardar log
sudo apt update
sudo apt install lynis -y
sudo lynis audit system > /home/catalina/auditoria_catalina.log
tail -n 10 /home/catalina/auditoria_catalina.log




Archivos generados:
- lista_logs.txt  
- auditoria_catalina.log

------------------------------------------------
Fin del README
