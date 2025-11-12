First we have to right the dockerfile, docker-compose.yml file, and index.html file
ten we have to start the docker engine in our system 

then we run the following commands
 docker build -t nginx-image .
 docker images
 docker run -d -p 100:80 nginx-image
 docker compose ls
 docker images
 docker tag nginx-image ritikzilpe1630/nginx-image:latest
 docker push ritikzilpe1630/nginx-image:latest
 git init
 git add .
 git commit -m "Docker task 3"
 git remote add origin https://github.com/ritikzilpe16/docker_task_3.git
 git push -u origin master


<img width="1913" height="930" alt="image" src="https://github.com/user-attachments/assets/fe83224e-2c0d-4bfe-a9b3-f3c120152bd0" />

<img width="1222" height="467" alt="image" src="https://github.com/user-attachments/assets/9c13735a-b98a-4a92-8d15-518107196116" />

<img width="1202" height="421" alt="image" src="https://github.com/user-attachments/assets/6cae9f7b-5ecc-460f-ae51-7a41549c2ded" />
and we run this image in localhost that is "http://localhost:200/"
<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/a4c39355-7a82-41af-b04f-92a0a0dc9023" />


