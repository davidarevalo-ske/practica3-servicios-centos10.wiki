<html>
<body>
<!--StartFragment--><html><head></head><body>
Capa de Seguridad | Regla Aplicada | Propósito Técnico
-- | -- | --
SELinux | ssh_port_t $\rightarrow$ 2222/tcp | Autoriza al demonio SSH a usar el puerto 2222 bajo modo Enforcing.
Firewalld | 2222/tcp abierto / ssh cerrado | Permite conexiones entrantes por el puerto nuevo y cierra el puerto 22.

</body></html><!--EndFragment-->
</body>
</html>


sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --reload