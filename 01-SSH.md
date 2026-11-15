## 01 Arquitectura y Requisitos
* **Topología:** Cliente Windows (MobaXterm) $\leftrightarrow$ Red Puente (VirtualBox Bridge) $\leftrightarrow$ Servidor CentOS Stream 10.
* **Paquete instalado:** `openssh-server`.
* **Objetivo:** Administrar el servidor de forma remota y cifrada cambiando el puerto estándar `22` al puerto `2222`.

## 02 Despliegue y Configuración
```bash
# Instalación e inicio del servicio SSH
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd

# Cambio de puerto en /etc/ssh/sshd_config ('Port 22' -> 'Port 2222')
sudo sed -i 's/^#Port 22/Port 2222/' /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart sshd