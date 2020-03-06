**# Section 1**
Project: The Main Purpose of the project is to Deploy the developed rails application into the AWS EC2 using docker.Docker is the used for creating packages for cross environments
           Another objective of this project is to learn about how to deploy applications into the cloud  and also how to use docker for deployments.
		   
 Youtube Url:
https://www.youtube.com/watch?v=IfGozzZvSLA

Application Url (AWS):
http://34.228.220.35:3000/user/index

 Docker Discovery: Initially , we read all the commands that are used for build the image , display the images and run the image. Later, we created id in the docker hub which only accepting the college emails. They are not sending verification code to personal emails.Later we also went through how to install docker in local system as well as in AWS EC2.We also discussed about issues that we are got while working with docker.I wrote docker file and docker-compose.yaml files where I specified all the dependencies that are required for application to  run. Then I build image and pushed it to docker hub by creating a repository. I installed docker in aws ec2 ubuntu server and pulled the repository and ran the application.


**# Section 2:**
![image](https://user-images.githubusercontent.com/39694510/76011060-c9c7b500-5ec8-11ea-8614-72b375a8f988.png)

![image](https://user-images.githubusercontent.com/39694510/76011087-d946fe00-5ec8-11ea-91c5-6916430b4d5e.png)
We use the following commands to push the created image to the docker hub repository

1.docker login

2.docker build -t xyz .

3.docker-compose up

4.docker tag xxxxxxx name/repository:latest

5.docker push name/repository

![image](https://user-images.githubusercontent.com/39694510/76011191-05fb1580-5ec9-11ea-86ed-e1279c1e9efe.png)

![image](https://user-images.githubusercontent.com/39694510/76011209-0e535080-5ec9-11ea-91db-57a093b294f4.png)

![image](https://user-images.githubusercontent.com/39694510/76011230-16ab8b80-5ec9-11ea-89f3-886b9d08a10d.png)

![image](https://user-images.githubusercontent.com/39694510/76011283-2a56f200-5ec9-11ea-9fbe-ee8f8a5f7eff.png)

![image](https://user-images.githubusercontent.com/39694510/76011302-33e05a00-5ec9-11ea-81d5-15be3a7ddc5a.png)

![image](https://user-images.githubusercontent.com/39694510/76011339-435fa300-5ec9-11ea-93bd-af84de9e850b.png)

![image](https://user-images.githubusercontent.com/39694510/76011361-4ce90b00-5ec9-11ea-83b3-4b3e48bfa943.png)

![image](https://user-images.githubusercontent.com/39694510/76011479-80c43080-5ec9-11ea-8fd6-1f84ee9a1f60.png)


![image](https://user-images.githubusercontent.com/39694510/76011501-8a4d9880-5ec9-11ea-952c-4672ade2b827.png)

![image](https://user-images.githubusercontent.com/39694510/76011514-95a0c400-5ec9-11ea-8ae0-6d0bf7f8b97e.png)
Using these commands we install docker onto the instance and then pull it from the docker hub

1.sudo snap install docker

2.docker run -d -p 3000:3000 name/repository:latest

3.docker pull name/repository

![image](https://user-images.githubusercontent.com/39694510/76011555-a2bdb300-5ec9-11ea-862a-e8b088406c94.png)

![image](https://user-images.githubusercontent.com/39694510/76011584-ac471b00-5ec9-11ea-8f4c-b7a6352c6288.png)

![image](https://user-images.githubusercontent.com/39694510/76011608-b5d08300-5ec9-11ea-88ab-bb9a9d896a76.png)

![image](https://user-images.githubusercontent.com/39694510/76011629-bd902780-5ec9-11ea-953a-062ad1a1be45.png)

# Section 3

The Application deployed successfully and it is up
Implemented Everything

# Section 4

Youtube URL:https://www.youtube.com/watch?v=IfGozzZvSLA

# Section 5
Special Issue 1 
When an instance stops running we can freeze it by using AMIs (Amazon Machine Image). This will store a state of the application and there won't be any data loss. For Complete implementation we need to create an Amazon S3 bucket and export this EC2 image to it. However, our account is free tier so this is not possible.
# Section 6
Special Issue 2
The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.

# Diff between EC2 and EBS

In Amazon EC2 the user has to do most of the installation (of ruby, gems, etc.) and push/pull of images. In ElasticBeanstalk this is done automatically. Another difference is that EBS is completely free of cost unlike EC2.

Project Status Successfully completed project. Indcluded all aspects - Docker push, Amazon Instance, Image pull and Application run.





