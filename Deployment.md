# **Patisson Company**: Deployment

Before deploying the system, the following tools need to be started.

## Databases

SQLAlchemy is used for working with databases. The paths to the databases are specified in the `.env` files located in the root of each microservice. To initialize and populate the databases for testing, you can use the `_db_filling.py` script located in the `app` directory.

## Caching and Brokers

For caching mechanisms, you can use `redis` or `memcached` (or extend [patison_request.cache](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/cache.py)).
A broker is needed for the [Forum service](https://github.com/Patisson-Company/Forum). It synchronizes the state of all instances, ensuring WebSocket functionality.

## Service Discovery and Load Balancer

For service discovery and load balancing, you can use the combination of `Consul` + `NGINX`, with the configuration of NGINX being updated using `consul-template`.

Test example:

nginx.conf
```conf

worker_processes auto;

events {
    worker_connections 1024;
}

http {
    default_type application/octet-stream;
    keepalive_timeout 65;
    include /etc/nginx/conf.d/*.conf;
}

```

nginx.ctmpl
```ctmpl

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream books {
    {{ range service "books" }}
    server {{ .Address }}:{{ .Port }};
    {{ end }}
}

upstream authentication {
    {{ range service "authentication" }}
    server {{ .Address }}:{{ .Port }};
    {{ end }}
}

upstream users {
    {{ range service "users" }}
    server {{ .Address }}:{{ .Port }};
    {{ end }}
}

upstream internal_media {
    {{ range service "internal_media" }}
    server {{ .Address }}:{{ .Port }};
    {{ end }}
}

upstream forum {
    {{ range service "forum" }}
    server {{ .Address }}:{{ .Port }};
    {{ end }}
}

server {
    listen 80;

    location /books/ {
        proxy_pass http://books;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /authentication/ {
        proxy_pass http://authentication;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /users/ {
        proxy_pass http://users;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /internal_media/ {
        proxy_pass http://internal_media;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /forum/ {
        proxy_pass http://forum;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}

```

config.hcl
```hcl

template {
    source      = "/etc/nginx/nginx.ctmpl"
    destination = "/etc/nginx/conf.d/default.conf"
    command     = "nginx -s reload"
}

consul {
    address = "consul:8500"
}

```

start.sh
```sh

#!/bin/sh

consul-template -config /etc/nginx/config.hcl &

nginx -g "daemon off;"

```

Dockerfile
```Dockerfile

FROM nginx:latest

RUN apt-get update && apt-get install -y curl unzip && \
    curl -Lo /tmp/consul-template.zip https://releases.hashicorp.com/consul-template/0.29.5/consul-template_0.29.5_linux_amd64.zip && \
    unzip /tmp/consul-template.zip -d /usr/local/bin/ && \
    rm /tmp/consul-template.zip

COPY nginx.conf /etc/nginx/nginx.conf
COPY config.hcl /etc/nginx/config.hcl
COPY nginx.ctmpl /etc/nginx/nginx.ctmpl

COPY start.sh /start.sh
RUN chmod +x /start.sh

CMD ["/start.sh"]

```

Commands to run:

```bash

docker build -t nginx-consul-template .
docker run -d --name nginx-consul-template --network patisson -p 80:80 nginx-consul-template

```
