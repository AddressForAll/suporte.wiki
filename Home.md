Welcome to the suporte wiki!

## UBUNTU 20 LTS
basta conferir, depois do reboot, `curl -I 127.0.0.1` qual o server. A instalação default do UBUNTU está com bug, tem Apache não-solicitado. Requer remoção integral do Apache2, ver https://askubuntu.com/a/387793/439867

## Web server NGINX 
Dá pau no reboot, ver [comentário](https://askubuntu.com/questions/176964/permanently-removing-apache2#comment2123176_176966). Enfim, depois do reboot funcionou `sudo service nginx start`. Vale conferir também por `netstat -ntlp`.
