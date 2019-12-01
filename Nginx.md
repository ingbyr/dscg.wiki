```bash
server {
        listen 80;
        server_name log.hwsc.ingbyr.com;
        location / {
                root /home/ing/hwsc/log;
                autoindex on;
                add_header 'Access-Control-Allow-Origin' '*';
        }
}

server {
        listen 80;
        server_name qos.hwsc.ingbyr.com;
        location / {
                root /home/ing/hwsc/qos-ui;
                index index.html;
        }
}

server {
        listen 80;
        server_name hwsc.ingbyr.com;
        location / {
                proxy_pass http://localhost:8000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
        }
}

```