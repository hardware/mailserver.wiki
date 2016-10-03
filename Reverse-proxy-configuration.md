### docker-compose.yml

```
nginx:
  image: wonderfall/nginx
  container_name: nginx
  links:
    - postfixadmin:postfixadmin
    - rainloop:rainloop
  ports:
    - "80:8000"
    - "443:4430"
  volumes:
    - /mnt/docker/nginx/sites-enabled:/sites-enabled
    - /mnt/docker/nginx/conf:/conf.d
    - /mnt/docker/nginx/log:/var/log/nginx
    - /mnt/docker/nginx/certs:/certs
```

### Virtuals hosts

**/mnt/docker/nginx/sites-enabled/postfixadmin.conf :**

```
server {

  listen 8000;
  server_name postfixadmin.domain.tld;
  return 301 https://$host$request_uri;

}

server {

  listen 4430 ssl http2;
  server_name postfixadmin.domain.tld;

  ssl_certificate /certs/live/mail.domain.tld/fullchain.pem;
  ssl_certificate_key /certs/live/mail.domain.tld/privkey.pem;

  include /conf.d/ssl_params.conf;
  include /conf.d/headers.conf;

  location / {
    proxy_pass http://postfixadmin:8888;
    include /conf.d/proxy-params.conf;
  }

}
```

**/mnt/docker/nginx/sites-enabled/rainloop.conf :**

```
server {

  listen 8000;
  server_name webmail.domain.tld;
  return 301 https://$host$request_uri;

}

server {

  listen 4430 ssl http2;
  server_name webmail.domain.tld;

  ssl_certificate /certs/live/mail.domain.tld/fullchain.pem;
  ssl_certificate_key /certs/live/mail.domain.tld/privkey.pem;

  include /conf.d/ssl_params.conf;
  include /conf.d/headers.conf;

  location / {
    proxy_pass http://rainloop:8888;
    include /conf.d/proxy-params.conf;
  }

}
```

### Params

**/mnt/docker/nginx/conf/proxy-params.conf :**

```
proxy_set_header        Host                 $host;
proxy_set_header        X-Real-IP            $remote_addr;
proxy_set_header        X-Forwarded-For      $proxy_add_x_forwarded_for;
proxy_set_header        X-Remote-Port        $remote_port;
proxy_set_header        X-Forwarded-Proto    $scheme;
proxy_redirect          off;
```

**/mnt/docker/nginx/conf/ssl_params.conf :**

```
ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
ssl_ciphers "ECDHE-RSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA";
ssl_prefer_server_ciphers on;
ssl_ecdh_curve secp384r1;

ssl_session_cache shared:SSL:20m;
ssl_session_timeout 15m;
ssl_session_tickets off;
```

**/mnt/docker/nginx/conf/headers.conf :**

```
# add_header Strict-Transport-Security "max-age=31536000"; # Use with caution
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
```