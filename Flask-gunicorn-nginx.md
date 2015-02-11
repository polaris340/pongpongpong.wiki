
#Nginx,gunicorn, Flask연결 튜토리얼
https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/

#proxy_pass를 /이 아닌 /sthm으로 하고 싶은 경우

proxy_pass http://localhost:8000/ 으로 해야 됨

proxy_pass http://localhost:8000 으로 하면 flask의 url과 연결이 꼬이게 된다


reference
http://serverfault.com/questions/586586/nginx-redirect-via-proxy-rewrite-and-preserve-url


    server {
        location /jack/ {
            proxy_pass http://localhost:3000/;
        }
    }

