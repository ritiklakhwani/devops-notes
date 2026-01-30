docker run hello-world  
docker run -p 8080:80 nginx
docker ps // show runnign containers
docker ps -a // show all containers
docker stop 3a36515197e4
docker start 3a36515197e4
docker rm 3a36515197e4 // remove container
docker run -it --rm --init node:22-alpine node // breakdown what each thing mean shere it is interactive
docker images
docker build -t posty:v1 . 
docker login
docker tag posty:v1 ritiklakhwani28/posty:v1
docker push ritiklakhwani28/posty:v1
docker pull ritiklakhwani28/posty:v1
docker volume create blog-posts
docker run --name posty-persist -p 3000:3000 --mount type=volume,source=blog-posts,target=/app/posts posty:v2
bind mount connects a folder on your machine directly tpo the path in a container 
docker run --name posty-app -p 3000:3000 --mount type=bind,source="$(pwd)",target=/app posty:v2

deploying posty
dokcer build -t posty:v1
learn docker volume ? 