# Pre requisite 

1.Creating Accounts<br/>
2.Installing Docker Desktop<br/>
![image](https://github.com/user-attachments/assets/c3b6ce8e-0f45-4ea2-8a95-617e4e857f4d)<br/>
3.Creating Account in Docker Desktop<br/>
![image](https://github.com/user-attachments/assets/8d1663e1-8efb-4927-b098-910f5301a22b)
4.Installing VScode and Python<br/>
![image](https://github.com/user-attachments/assets/83ab4d17-2337-484b-8c13-22cfe734ec78)<br/>
5.Installing Python 3.12<br/>
![image](https://github.com/user-attachments/assets/88b023fb-a71a-4b43-9b11-07d84aa27457)<br/>
#  Running Docker  CLI Commands<br/>

 `Docker info`<br/>
![image](https://github.com/user-attachments/assets/f8d93dbf-a373-47d5-9cc6-942089217cc9)<br/>
` Docker Version`<br/>
![image](https://github.com/user-attachments/assets/c3b6ce8e-0f45-4ea2-8a95-617e4e857f4d)<br/>
`Docker compose version`<br/>
![image](https://github.com/user-attachments/assets/3238426f-3068-4bc8-9637-3b467ce88f83)<br/>
 `Docker --help`<br/>
![image](https://github.com/user-attachments/assets/832a8bf0-2e74-4f59-9931-0efaea67d8ee)<br/>
` Docker login`<br/>
![image](https://github.com/user-attachments/assets/94855d8d-cd75-4de6-bd65-8149e27eca15)<br/>
`Docker logout`<br/>
![image](https://github.com/user-attachments/assets/1988297f-bd73-4228-ae94-b56fdeafdc57)<br/>
` Docker Search nginx`<br/>
![image](https://github.com/user-attachments/assets/7bd98b86-0318-45d1-8b03-2aa0d497ff62)<br/>
 `Docker pull nginx`<br/>
![image](https://github.com/user-attachments/assets/da5e0dfb-04d7-417b-b331-391e082905ab)<br/>
` Docker images`<br/>
![image](https://github.com/user-attachments/assets/cb4bdad9-099d-4e56-8e5f-a16025213c4c)<br/>
` Docker ps`<br/>
![image](https://github.com/user-attachments/assets/4d930e01-4f17-46b8-a57d-730e166363a8)<br/>
 `Docker ps -a`<br/>
![image](https://github.com/user-attachments/assets/a64e2cc1-7f5b-4631-9c07-3be177d80e10)<br/>
 `Docker rm `<br/>
![image](https://github.com/user-attachments/assets/17e7280e-fa52-434d-8799-b4a9f0271b94)<br/>
`Docker run -itd nginx`<br/>
![image](https://github.com/user-attachments/assets/fd871256-e127-43c6-a89d-d24a1ee5bd16)<br/>
`Docker run -i nginx`<br/>
![image](https://github.com/user-attachments/assets/df9314c1-5840-4e3d-80c6-07ae1efb3ebc)<br/>
`Docker run -d nginx` <br/>
![image](https://github.com/user-attachments/assets/57d46d01-7c2b-4a1c-89a3-2e09739bc64a)<br/>
`Docker run -t nginx `<br/>
![image](https://github.com/user-attachments/assets/3667ed65-39aa-4873-9de1-b7669c0922d7)<br/>
`Docker stop` <br/>
![image](https://github.com/user-attachments/assets/2d24bc00-78a6-4ff0-86db-ea4155b25be5)<br/>
`Docker restart` <br/>
![image](https://github.com/user-attachments/assets/93d82579-b83d-4b09-9c44-5b5000f3112b)<br/>
`Docker start` <br/>
![image](https://github.com/user-attachments/assets/e819eb39-ff63-4492-9960-a1e59533c6b7)<br/>
Docker logs<br/>
![image](https://github.com/user-attachments/assets/948bf77d-9c17-43d4-a08f-728a4e438853)<br/>
`Docker run -itd -p 80:80 nginx`<br/>
![image](https://github.com/user-attachments/assets/e493023a-ff7a-4a2d-8593-7b244f01e98e)<br/>
![image](https://github.com/user-attachments/assets/d36582c9-79b5-4ebc-80c4-4e842b0dccd3)<br/>
# Flask Application<br/>
![image](https://github.com/user-attachments/assets/72556b7b-4931-4072-b9d1-42332cba3992)<br/>
# Docker image build Run<br/>
`Docker run -itd -p 8888:5000 sarathyram96/flask-hello-world`<br/>
![image](https://github.com/user-attachments/assets/075c30d5-1d4d-4a99-9ea7-a00e25ac31a4)<br/>
![image](https://github.com/user-attachments/assets/2d2f5435-3d67-43ea-be20-f9b29d98fd09)<br/>
`Docker save -o flaskapp.tar sarathyram96/flask-hello-world`<br/>
![image](https://github.com/user-attachments/assets/4dca0791-ca9f-47b3-a496-9c6c14d57b0b)<br/>
`Docker inspect sarathyram96/flask-hello-world`<br/>
![image](https://github.com/user-attachments/assets/3d11764b-9112-458c-8641-16e940d7a78d)<br/>
`docker exec -it 8fac25e7c036 /bin/bash`<br/>
![image](https://github.com/user-attachments/assets/245d42a1-f358-41b4-b340-66db3b107a81)<br/>
`Docker load -i flaskapp.tar`<br/>
![image](https://github.com/user-attachments/assets/af37fe71-5d68-4e58-8562-27acf7095500)<br/>
`Docker exec -it 8fac25e7c036 /bin/bash`<br/>
![image](https://github.com/user-attachments/assets/b9598982-5e40-474b-bb68-88f8f95a2a90)<br/>
`Docker rename `<br/>
![image](https://github.com/user-attachments/assets/9e272e54-91f2-4a02-ae8d-3bc78729136e)<br/>
`Docker system prune`<br/>
![image](https://github.com/user-attachments/assets/a410c099-01f7-4f16-855b-61289279641c)<br/>
`Docker history nginx`<br/>
![image](https://github.com/user-attachments/assets/cc19221b-9f18-4153-b007-d11f19e7e683)<br/>
`docker pull rarthanaree9750/flask-hello-world`<br/>
![image](https://github.com/user-attachments/assets/846ed7c7-fb3d-421f-8a82-647d5e1d7a8a)<br/>
`Docker run -itd -p 7878:5000  rarthanaree9750/flask-hello-world`<br/>
![image](https://github.com/user-attachments/assets/45f9cf54-3036-4582-911a-1beac215b955)<br/>
`Docker compose up`<br/>
![image](https://github.com/user-attachments/assets/28d014ba-cece-4cd8-bb4b-e3eb57b6dd3b)<br/>
`Docker compose down`<br/>
![image](https://github.com/user-attachments/assets/98266ac9-4753-454f-8a18-767247f0e506)<br/>
`Docker compose ps`<br/>
![image](https://github.com/user-attachments/assets/dc68415b-8d7b-41f8-932b-f5488e0d4e21)<br/>
`Docker compose up -d`<br/>
![image](https://github.com/user-attachments/assets/251feb91-71b1-41f6-835c-923a7a6336fe)<br/>
`Docker compose restart`<br/>
![image](https://github.com/user-attachments/assets/6f2178c8-c1da-435b-9d4b-1d64b5239d5f)<br/>
`Docker compose stop`<br/>
![image](https://github.com/user-attachments/assets/416227a6-92ec-4744-9713-d99259eb0eca)<br/>
`Docker compose logs`<br/>
![image](https://github.com/user-attachments/assets/e9628829-04d3-4d26-a8bb-dfc0d09218b5)<br/>
# Docker file for Machine Learning Project

![image](https://github.com/user-attachments/assets/d0e81161-b98c-46fd-af09-96e589232e1a)

### RUNNING MACHINE LEARNING APPLICATION<br/>
![image](https://github.com/user-attachments/assets/fe68dfde-de65-42ea-9786-95d7ceebf49e)<br/>
