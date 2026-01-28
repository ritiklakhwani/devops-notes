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

deploying posty
dokcer build -t posty:v1
learn docker volume ? 