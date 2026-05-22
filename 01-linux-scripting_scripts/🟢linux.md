1- terminal
2- procesos
3- networking
4- permisos
5- logs
6- automatización
7- Shell Commands
8- File System
9- Networking
10- Virtualization
11- POSIX / Scripting

1 - TERMINAL
    🐧 Linux para DevOps Engineer
Guía Teórica + Práctica + Laboratorios Reales
🎯 Objetivo de esta guía

Aprender Linux orientado al trabajo real de:

DevOps
Cloud
Docker
Kubernetes
AWS
CI/CD
Troubleshooting

NO es una guía “académica”.

Es una guía para:
✅ administrar servidores
✅ debuggear problemas
✅ automatizar tareas
✅ entender containers
✅ trabajar en infraestructura real

🧭 Roadmap Linux DevOps
ETAPA 1
Terminal & Shell

Aprender:

navegación
archivos
comandos básicos
pipes
redirecciones
ETAPA 2
File System Linux

Aprender:

estructura Linux
permisos
ownership
logs
discos
ETAPA 3
Networking Linux

Aprender:

IP
DNS
puertos
rutas
testing conectividad
ETAPA 4
Procesos y Servicios

Aprender:

procesos
systemd
monitoreo
logs
ETAPA 5
Bash Scripting

Aprender:

automatización
scripts
loops
validaciones
🥇 ETAPA 1 — Terminal & Shell
📚 TEORÍA
¿Qué es la shell?

Es el intérprete de comandos.

Ejemplos:

bash
zsh
sh

Permite interactuar con Linux desde terminal.

📂 Navegación básica
Ver carpeta actual
pwd
Listar archivos
ls

Más útil:

ls -lah
Opción	Significado
l	formato largo
a	ocultos
h	tamaños legibles
Cambiar carpeta
cd

Ejemplos:

cd /etc
cd ~
cd ..
🧪 PRÁCTICA
Crear laboratorio
mkdir -p ~/labs/linux
cd ~/labs/linux
Crear archivos
touch archivo.txt
Crear carpetas
mkdir scripts
Copiar archivos
cp archivo.txt copia.txt
Mover archivos
mv copia.txt backup.txt
Borrar archivos
rm backup.txt

⚠️ Cuidado:

rm -rf

puede destruir todo.

🔥 Pipes y redirecciones

(IMPORTANTE EN DEVOPS)

Redireccionar salida
echo "hola" > archivo.txt
Agregar contenido
echo "segunda linea" >> archivo.txt
Pipes
cat archivo.txt | grep hola
🥈 ETAPA 2 — File System Linux
📚 Estructura Linux
Carpeta	Uso
/etc	configuraciones
/var/log	logs
/home	usuarios
/tmp	temporales
/bin	binarios
/proc	kernel/procesos
🧪 PRÁCTICA
Ver discos
df -h
Ver tamaño carpetas
du -sh *
Buscar archivos
find /etc -name "*.conf"
Buscar texto
grep ERROR app.log
🔐 Permisos Linux
📚 Conceptos

Tipos:

lectura (r)
escritura (w)
ejecución (x)

Usuarios:

owner
group
others
Ver permisos
ls -l

Ejemplo:

-rwxr-xr--
🧪 Cambiar permisos
Hacer script ejecutable
chmod +x script.sh
Cambiar dueño
sudo chown walter:walter archivo.txt
🥉 ETAPA 3 — Networking Linux

(DEVOPS REAL)

📚 Conceptos importantes
IP

Identidad del host.

DNS

Traduce dominios → IP.

Puerto

Canal de comunicación.

Ejemplos:

80 HTTP
443 HTTPS
22 SSH
🧪 Comandos IMPORTANTES
Ver IP
ip a
Ver rutas
ip route
DNS
dig google.com
Ping
ping google.com
Curl
curl https://google.com
Ver puertos abiertos
ss -tulpn
Ver proceso escuchando
ss -tulpn | grep 80
🧪 Laboratorio DevOps
Levantar servidor Python
python3 -m http.server 8080

Abrir:

curl localhost:8080

Ver puerto:

ss -tulpn | grep 8080
🏗️ ETAPA 4 — Procesos y Servicios
📚 Procesos Linux

Cada programa = proceso.

Ver procesos
ps aux
Monitor real time
top

Mejor:

htop

Instalar:

sudo apt install htop
Matar proceso
kill PID

Forzado:

kill -9 PID
⚙️ Systemd

Administra servicios.

Estado servicio
systemctl status nginx
Iniciar
sudo systemctl start nginx
Reiniciar
sudo systemctl restart nginx
Habilitar boot
sudo systemctl enable nginx
📜 Logs Linux

MUY IMPORTANTE.

Ver logs systemd
journalctl
Logs en tiempo real
journalctl -f
Logs nginx
tail -f /var/log/nginx/access.log
⚙️ ETAPA 5 — Bash Scripting

(ACÁ NACÉS COMO DEVOPS)

📚 Script básico
#!/bin/bash

echo "Hola DevOps"

Guardar:

script.sh

Permiso:

chmod +x script.sh

Ejecutar:

./script.sh
📚 Variables
NAME="Walter"

echo $NAME
📚 Condicionales
if [ -f archivo.txt ]
then
  echo "Existe"
else
  echo "No existe"
fi
📚 Loops
for i in {1..5}
do
  echo $i
done
🧪 Proyecto REAL 1
Monitor proceso nginx
#!/bin/bash

if pgrep nginx
then
  echo "nginx running"
else
  echo "nginx DOWN"
fi
🧪 Proyecto REAL 2
Backup automático
#!/bin/bash

tar -czf backup.tar.gz /home/waly
🧪 Proyecto REAL 3
Health Check API
#!/bin/bash

STATUS=$(curl -o /dev/null -s -w "%{http_code}" https://google.com)

if [ $STATUS -eq 200 ]
then
  echo "API OK"
else
  echo "API DOWN"
fi
🚀 Laboratorio recomendado para VOS
Instalar:
Ubuntu
Docker
Docker Compose
VSCode
Git
🎯 Proyecto final Linux DevOps

Construir:

Flask App
Docker
Nginx
Logs
Monitoring
Bash scripts
GitHub Actions
📚 Lo MÁS importante

NO memorices comandos.

Aprendé:

cuándo usarlos
por qué fallan
cómo debuggear

Eso es DevOps real.

🥇 Comandos que MÁS usa un DevOps
ls -lah
cd
grep
find
tail -f
journalctl
curl
ss -tulpn
docker ps
docker logs
systemctl
htop
chmod
chown
📈 Próximo paso recomendado para vos
Linux
Bash
Docker
Docker Compose
Networking
GitHub Actions
Terraform
Kubernetes

Ese orden tiene muchísimo sentido para tu perfil.