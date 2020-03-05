# 1) Intro and Purpose
Project R2 - Install Simple PhotoSite in Ruby on Rails use SQLite database ONTO an Amazon EC2 instance
* To create an Amazon EC2 instance
* Deploy the PhotoSite project into a Docker Container
* Deploy the Docker Container to the EC2 instance

YouTube:
https://youtu.be/UnNKPSasBO8

# 2) Demonstration of Application working
### Create an account on docker hub
![](https://github.com/pioneerH/PhotoSite1/blob/master/Picture1.png)

### Create a Dockerfile, I used https://hub.docker.com/_/rails and modified it using sqlite3 which is the database I am using for this application.

* ### Create a docker-compose.yml
* ### The command to launch the instance is rails server -p 3000 -b ‘0.0.0.0’
* ### set the ports to 3000
> version: '2'
> 	services:
> 	web:
> 	container_name: app
> 	build: .
> 	command: rails server -p 3000 -b '0.0.0.0'
> 	volumes:
> 	- "./local-db::/app/local-db"
> 	ports:
> 	- "3000:3000"


* ### After ‘docker login’, we can create in image by typing ‘sudo docker build -t nameOfYourRep .’
* ### Use ‘sudo docker images’ to check the image just created
![](https://github.com/pioneerH/PhotoSite1/blob/master/2.png)

* ### Push the image to the docker container:
* ### docker tag imageID nameOfYourRep/rep:latest
* ### docker push nameOfYourRep/rep
![](https://github.com/pioneerH/PhotoSite1/blob/master/3.png)

* ### Refresh my docker hub, I see the image.
![](https://github.com/pioneerH/PhotoSite1/blob/master/4.png)

* ### Entering the AWS account, and create a new instance by clicking the “Launch Instance”
![](https://github.com/pioneerH/PhotoSite1/blob/master/5.png)

* ### Choose Ubuntu Server which has the free tire
![](https://github.com/pioneerH/PhotoSite1/blob/master/6.png)
![](https://github.com/pioneerH/PhotoSite1/blob/master/7.png)

* ### Keep everything as default, just that at step 6, add a custom rule with port: 3000
![](https://github.com/pioneerH/PhotoSite1/blob/master/8.png)

* ### While click “Launch”, a pop-up window with the option of using a existing key pair or create a new key pair will show up. Create a new key pair with a new name. Save it into the repository.
![](https://github.com/pioneerH/PhotoSite1/blob/master/9.png)

* ### Navigate to the “Instances”, there is the newly created instance.
![](https://github.com/pioneerH/PhotoSite1/blob/master/10.png)

* ### By choosing the desired instance, click “connect”, it will show the way to connect the instance through terminal.
![](https://github.com/pioneerH/PhotoSite1/blob/master/11.png)

* ### Open up terminal, go to the repository of the key pair, copying ‘chmod 400 test.pem’ and ‘ssh -i "test.pem" ubuntu@ec2-3-86-221-112.compute-1.amazonaws.com’ 
* ### Now we are connected.
![](https://github.com/pioneerH/PhotoSite1/blob/master/12.png)

* ### sudo snap install docker
* ### sudo docker run -d -p 3000:3000 helench/photosite1:latest
* ### sudo docker pull helench/photosite1
![](https://github.com/pioneerH/PhotoSite1/blob/master/13.png)
![](https://github.com/pioneerH/PhotoSite1/blob/master/14.png)

* ### Launch the instance using elastic IP:3000
![](https://github.com/pioneerH/PhotoSite1/blob/master/17.png)

* ### :3000/user/index
![](https://github.com/pioneerH/PhotoSite1/blob/master/18.png)

* ### :3000/photo/index/id
![](https://github.com/pioneerH/PhotoSite1/blob/master/19.png)
![](https://github.com/pioneerH/PhotoSite1/blob/master/20.png)

# 3) Discussion of anything NOT working
# 4) YouTube URL: https://youtu.be/UnNKPSasBO8
# 5) Special Issue 1
## Q: what happens when an instance stops running?
### The service is down, and the site will freeze on loading. But we will not lose any data, it will be available when the instance runs again. One way to avoid that is to create an image of the instance and load it into s3 bucket as an AMI. People who have permission will be able to access the image for reloading or duplicating. 
![](https://github.com/pioneerH/PhotoSite1/blob/master/15.png)

# 6) Special Issue 2
## Q: what happens when you reboot an instance and what can you do?
### When an instance got rebooted, the public IP address will change every time. If we want to keep the same IP address for convenience, we can use elastic IP. By associate the elastic IP to the desired instance, the same IP address will show after the reboot.
![](https://github.com/pioneerH/PhotoSite1/blob/master/16.png)