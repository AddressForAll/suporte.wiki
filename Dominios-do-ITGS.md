# Comandos certbot

Referencia: https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx

## Instalação
```sh
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```
## Teste do dominio
```
dig dominio
```
Verifique se o dominio existe e se está apontando para o servidor correto ( 165.227.5.135 )
## Utilização manual
```sh
certbot certonly
Selectionar opção 1 - 1: Nginx Web Server plugin (nginx)
colocar os domínios separados por espaço
Irá criar a pasta e arquivos para o certificado no modelo /etc/letsencrypt/live/dominio/.
```
## Nginx
Usar esse template para os certificados dentro do tag server no nginx
```
    listen              443 ssl;
    ssl_certificate     /etc/letsencrypt/live/dominio/cert.pem;
    ssl_certificate_key /etc/letsencrypt/live/dominio/privkey.pem;

```
## Exemplo de addressforall.org addressforall.com www.addressforall.org

```
certbot certonly
Saving debug log to /var/log/letsencrypt/letsencrypt.log

How would you like to authenticate with the ACME CA?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
1: Nginx Web Server plugin (nginx)
2: Spin up a temporary webserver (standalone)
3: Place files in webroot directory (webroot)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Select the appropriate number [1-3] then [enter] (press 'c' to cancel): 1
Please enter the domain name(s) you would like on your certificate (comma and/or
space separated) (Enter 'c' to cancel): addressforall.org addressforall.com www.addressforall.org

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/addressforall.org/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/addressforall.org/privkey.pem
This certificate expires on 2021-12-11.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
 * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
 * Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```
## Nginx addressforall.org addressforall.com www.addressforall.org

```
server {
     listen              443 ssl;
     ssl_certificate     /etc/letsencrypt/live/addressforall.org/cert.pem;
     ssl_certificate_key /etc/letsencrypt/live/addressforall.org/privkey.pem;
     server_name addressforall.org addressforall.com www.addressforall.org;

```




------

Geração de acesso https para dominios


### sem domínio
docs.digital-guard.org 


docs.osm.codes https OK 

docs.itgs.org.br https OK

docs.addressforall.org https OK

tv.addressforall.org https OK

itgs.org.br https OK

preserv.addressforall.org https OK

## Em outro servidor

hacka.c-qr.org.         1800    IN      A       91.195.240.87


git.addressforall.org https OK
git-raw.addressforall.org https OK


api.addressforall.org https OK


api-test.addressforall.org https OK


api-htm.addressforall.org https OK


teste.addressforall.org https OK


Outro dominio
c-qr.org.               1800    IN      A       91.195.240.87
qr-c.org.               1800    IN      A       91.195.240.87
caixadeferramentassp.com.br não tem domínio
brazilplural.com.br.    3600    IN      A       165.227.5.135
demo.c-qr.org.          1800    IN      A       91.195.240.87
server_name  ~^(?<subhost>do[emou\-].*)?\.?oficial\.news$ 


api.oficial.news sem domínio


Sem Dominio
doc.oficial.news view.oficial.news ver.oficial.news baixar.oficial.news dl.oficial.news

oficial.news.           14400   IN      A       162.241.99.179
css.oficial.news


osm.codes www.osm.codes git.osm.codes https OK



