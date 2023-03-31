If you want to host the Web GUI on an existing NGINX server you have, you can create a reverse proxy location directive in NGINX like so for the web GUI:

```
server {
    server_name example.com;

    # ...extra config here

    location / {
        resolver 127.0.0.11;
        proxy_pass http://localhost:12345; # Assuming you are hosting it locally, with 12345 set as your web GUI port
        proxy_http_version 1.1;
        proxy_intercept_errors on;
        proxy_set_header Host $host;
    }
}
```

You can also host it at a sub directory, so that you can host multiple different things on the same domain:

```
server {
    server_name example.com;

    # ...extra config here

    location /games/minecraft/ {
        resolver 127.0.0.11;
        proxy_pass http://localhost:12345; # Assuming you are hosting it locally, with 12345 set as your web GUI port
        proxy_http_version 1.1;
        proxy_intercept_errors on;
        proxy_set_header Host $host;
    }
}
```
Which will make the web GUI accessible from `example.com/games/minecraft` so long as you have `webSubPath: /games/minecraft` set in `sleepingSettings.yml`
