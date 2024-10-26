It is easy to reverse proxy Cousins Matter with Apache (it is also easy to do it with Nginx obviously).

Here is the site configuration for Apache2:
```
Define MyInternalURI ${MyInternalIP}:8000   #<-- put here your internal server IP address, adapt the port if needed
Define MyDomain cousins-matter.org          #<-- change the domain to yours

# redirection from http to https
<VirtualHost *:80>
  ServerName ${MyDomain}
  ServerAlias www.${MyDomain}
  Redirect permanent / https://${MyDomain}/
</VirtualHost>

<VirtualHost *:443>
  ServerName ${MyDomain}
  ServerAlias ${MyDomain}
  SSLCertificateFile /etc/letsencrypt/live/${MyDomain}/fullchain.pem    #<-- this is where letsencrypt usually stores the up-to-date certificates
  SSLCertificateKeyFile /etc/letsencrypt/live/${MyDomain}/privkey.pem   #<-- same for private key
# LogLevel debug
  LogLevel error
  CustomLog /var/log/apache2/${MyDomain}-access.log combined
  ErrorLog /var/log/apache2/${MyDomain}-error.log

  DocumentRoot /none
  ProxyPreserveHost On
  ProxyRequests Of
# No proxy letsencrypt challenges
  ProxyPass "/.well-known/acme-challenge" !
  ProxyPass "/" "http://${MyInternalURI}/"
  ProxyPassReverse "/"  "http://${MyInternalURI}/"
  ProxyPassReverseCookiePath "/" "/"
  ProxyPassReverseCookieDomain ${MyInternalURI} ${MyDomain}
  RequestHeader set X-Forwarded-Proto "https"

# Redirect www to non-www
    RewriteEngine On
    RewriteCond %{HTTP_HOST} ^www\.(.*)$ [NC]
    RewriteRule ^(.*)$ https://%1/$1 [L,R=301]
</VirtualHost>
```
Copy the lines above to /etc/apache2/sites-available/\<your domain>.conf

Then, execute `sudo a2ensite <your domain>` to enable your site and run `sudo systemctl reload apache2` so that it is taken into account by apache.

Now, get your certificate from Let's Encrypt using the `certbot` command (see https://certbot.eff.org/ for install):
```
domain=<your domain here>
sudo certbot --keep --expand --allow-sub set-of-names --cert-path /etc/letsencrypt/live/$domain --cert-name $domain -d $domain -d www.$domain --apache certonly

```
This should create the certificate and install it at the right place.

Now, you can now access your domain to https://\<your domain>
