LIXO?  parte revisando em https://github.com/AddressForAll/WS/blob/master/src/makefile

------------
## /opt/README

Dicas de como estamos mantendo o /opt

## Permissções
Comandos tipo `chown -R :postgres /opt/gits`..  Rodar com sudor.

```sh
sudo su
mkdir -p /opt/BKPS
mkdir -p /opt/gits
mkdir -p /opt/lock-mkStatus

# opcional seria www-data:www-data
chown -R postgres:www-data /var/www
chown -R postgres:www-data /opt/BKPS
chown -R postgres:www-data /opt/gits
chown -R postgres:www-data /opt/lock-mkStatus

chmod 774 /opt/BKPS # ou 755
find /opt/BKPS/* -type d -exec chmod 755 {} \+
find /opt/BKPS/* -type f -exec chmod 674 {} \+  # ou 655

chmod 774 /opt/gits # ou 755
find /opt/gits/* -type d -exec chmod 774 {} \+
find /opt/gits/* -type f -exec chmod 674 {} \+  # ou 655

#chmod 755 /opt/gits
#chmod -R a-x,a=rX,u+w /opt/gits/*

chmod 755 /opt/lock-mkStatus
chmod -R a-x,a=rX,u+w /opt/lock-mkStatus/*
```

Outra opção, que segundo dizem (testar!) dispensa find, seria
`chmod -R a-x,a=rX,u+w /var/www/html/*` com o mesmo efeito.

Para conferir todos os grupos que existem usar `compgen -g`  e idem `-u` para usuários.
Para conferir os grupos de um usuário específico, usar `groups usuario` (ou nada para meu usuário).

Tutoriais da gestão de chmod em:
* https://chmod-calculator.com/
* https://www.pluralsight.com/blog/it-ops/linux-file-permissions

## Repositorios git de install no /gits

fazer `du -h /opts/gits`  para conferir abusos.

## Backups no /BK

...
