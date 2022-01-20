Welcome to deployment! Here is where will have the layout and plan for the deployment of our project. Firstly, we need an equipment for a platform of where we can deploy. We will be using Raspberry Pi, as a hardware tool for the deployment process to run our code and create software updates to our website. The platform we will be using for deployment would be the Cana Kit Raspberry Pi4, where this mini-computer would be plugged in at home connected with a monitor to run our deployment process. The frequency of the deployment will be done in a regular basis, where we will deploy our website daily to check for any minor problems that we may come across our code. Therefore, in a week there would be one time that we would be deploying our website and cross checking our work. The way we will deploy is that once the deploy manager will be done with figuring out the deployment process of the Raspberry Pi and when everything is set-up, the other members will be informed and instructed as to how deployment works.   

Deployment + Update Process:

 pi@khushipi:~$ cd tri2turtles

 pi@khushipi:~$ git pull

 pi@khushipi:~$ source homesite/bin/activate

 pi@khushipi:~$ pip install -r requirements.txt

 pi@khushipi:~$ sudo systemctl restart resources.service

Website: dnhsresources.cf