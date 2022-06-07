# Install
## 1.添加Hosts
```
sudo tee -a /etc/hosts <<EOF
127.0.0.1 www.admin.com
127.0.0.1 console.admin.com

127.0.0.1 www.iot.com
127.0.0.1 console.iot.com

127.0.0.1 www.paas.com
127.0.0.1 console.paas.com

127.0.0.1 www.payment.com
127.0.0.1 console.payment.com

127.0.0.1 www.store.com
127.0.0.1 console.store.com
EOF
```
## 2.环境
```
git clone git@github.com:letwang/HookPHP.git && cd HookPHP && git pull
```
### 选择
#### 开箱即用 🚀
```
sudo docker run -itd -p 81:80 -p 3307:3306 -p 6380:6379 -p 27018:27017 -p 15673:15672 -p 9002:9001 --name hookphp \
-v `pwd`/../:/usr/local/openresty/nginx/html/wwwroot \
-v `pwd`/:/usr/local/openresty/nginx/html/HookPHP \
letwang/hookphp bash && sudo docker exec -it hookphp bash -c "cd /usr/local/openresty/nginx/html/HookPHP/ && sh Start"
```
### 或者
#### 全新构建 📦
```
sudo docker run -itd -p 81:80 -p 3307:3306 -p 6380:6379 -p 27018:27017 -p 15673:15672 -p 9002:9001 --name hookphp \
-v `pwd`/../:/usr/local/openresty/nginx/html/wwwroot \
-v `pwd`/:/usr/local/openresty/nginx/html/HookPHP \
ubuntu:20.04 bash && sudo docker exec -it hookphp bash /usr/local/openresty/nginx/html/HookPHP/Dockerfile
```
# Demo
- https://www.admin.com:81
- https://www.iot.com:81
- https://www.paas.com:81
- https://www.payment.com:81
- https://www.store.com:81

```
admin@hookphp.com
12345678
```

***
## Container wwwroot
- https://127.0.0.1:81/

## Local wwwroot
- https://127.0.0.1:81/wwwroot/

## APCu Local Cache
- https://127.0.0.1:81/HookPHP/apc.php

## MySQL
- https://127.0.0.1:81/phpMyAdmin/
```
127.0.0.1
3306/3307
root
123456
```
## Redis
- https://127.0.0.1:81/phpRedisAdmin/
```
127.0.0.1
6379/6380
123456
```
## MongoDB
```
127.0.0.1
27017/27018
```

## RabbitMQ
- http://127.0.0.1:15673/

```
admin
123456
```

## Supervisor
- http://127.0.0.1:9002/