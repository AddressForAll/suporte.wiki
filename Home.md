Welcome to the suporte wiki!

* instalado o Frictionlessdata Tabulator com `pip3 install tabulator[ods]`, ver https://github.com/frictionlessdata/tabulator-py#running-on-cli

## UBUNTU 20 LTS
basta conferir, depois do reboot, `curl -I 127.0.0.1` qual o server. A instalação default do UBUNTU está com bug, tem Apache não-solicitado. Requer remoção integral do Apache2, ver https://askubuntu.com/a/387793/439867

## Web server NGINX 
Dá pau no reboot, ver [comentário](https://askubuntu.com/questions/176964/permanently-removing-apache2#comment2123176_176966). Enfim, depois do reboot funcionou `sudo service nginx start`. Vale conferir também por `netstat -ntlp`. Bugs:
* aguardando resposta em https://stackoverflow.com/q/62735645/287948
* pau no reconhecimento de pasta no PHP, que retorna arquivo vazio... Ou não mostra mensagens de erro.
* para visualizar erros em log, conferir `sudo tail /var/log/nginx/error.log` e `sudo tail /var/log/php7.4-fpm.log`.

## Lembrete para criar usuários

1. [useradd](https://askubuntu.com/a/393470/439867), `useradd -m USERNAME`
1. `usermod -aG sudo username` (importante para gerar pasta home e senha)
2. `sudo usermod -aG postgres fulano` para usuários da ingestão, independente de serem ou não usuários PostgreSQL pois terão acesso ao `/tmp/pg_io`  de ftp temporário.

