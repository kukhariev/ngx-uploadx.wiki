
## Nginx


```nginx
server {
  listen 8080;
  server_name _;
  location / {
    limit_except POST PUT OPTIONS PATCH HEAD DELETE {
      deny all;
    }
    client_max_body_size 0;
    proxy_request_buffering off;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header Host $http_host;
    proxy_pass http://127.0.0.1:3002;
    # proxy_connect_timeout 600;
    # proxy_http_version 1.1;
    # proxy_set_header Connection "";
    # chunked_transfer_encoding off;
  }
}
```
