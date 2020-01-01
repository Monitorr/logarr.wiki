Last edited 31 DEC 2019 by @seanvree


### Below are a few examples of webserver configurations to use when hosting Logarr:

***


## NGINX & Linux:

- NOTE: "`alias`" should be set to the path where the Logarr repo is cloned to on the webserver's filesystem.
- NOTE: The example below is set for **PHP 7.0**, If you are running **7.1** or **7.2**, make sure you update the version in the `fastcgi_pass` section below.

```
location /logarr {
        alias /var/www/apps/logarr/;
        location ~ \.php$ {
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
                include snippets/fastcgi-php.conf;
                fastcgi_param SCRIPT_FILENAME $request_filename;
                include fastcgi_params;
        }
}

```
## NGINX & Docker:

```
location /logarr {
	proxy_pass http://10.0.0.11:4078/logarr;
	add_header X-Frame-Options SAMEORIGIN;
	proxy_set_header Host $host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

## NGINX & Windows:

### Assumptions:

- NGINX and PHP are already and installed on the webserver. If not, follow the below guide to install NGINX and/or PHP:

https://docs.organizr.app/books/installation/page/windows#bkmrk-manual-install

- Your PHP installation is installed to `C:\nginx\php\`
- PHP daemon is listening on 127.0.0.1:9000
- You cloned/downloaded the Logarr repo to: `c:\nginx\www\logarr\`
(The main Logarr index file should reside at: `c:\nginx\www\logarr\index.php`)

- Your NGINX Block will look like this:

```
        location /logarr { 
            root c:/nginx/www;
            autoindex on;
            index index.php;
            location ~ .php$ {
                include        fastcgi_params;
                fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
                fastcgi_pass   127.0.0.1:9000;
                fastcgi_index  index.php;
            }
        }
```

## Caddy:

- Add the following to your caddyfile:
```
templates {
   ext .php
 }
```
- Reference:  https://github.com/Monitorr/Monitorr/issues/198


## Testing:  
- Browse to `[logarr repo]/assets/php/phpinfo.php`
- Your browser output should look like this:

<img src="https://i.imgur.com/4uhvw0W.png">




***


**If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)