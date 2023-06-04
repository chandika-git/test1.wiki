In this section, we will learn how to deploy new releases/updates of your application without affecting the performance ensuring high availability and reliability. We will leverage the features of Application Load balancer to implement canary deployment.

### What is Canary deployment ?

Canary release is a technique to reduce the risk of introducing a new software version in production by slowly rolling out the change to a small subset of users before rolling it out to the entire infrastructure and making it available to everybody.

The purpose of a canary deployment is to reduce the risk of deploying a new version that impacts the workload. The method will incrementally deploy the new version, making it visible to new users in a slow fashion. As you gain confidence in the deployment, you will deploy it to replace the current version in its entirety.

**1. Deploying the new version of your software to a subset of your infrastructure, to which no users are routed**

Here, Application Load Balancer is used as router which routes the users to the application


![image](https://github.com/chandika-git/test1/assets/97661137/b5c3bfd1-57ec-41eb-8bed-c236392d9b9d)



**2. Routing a small percentage of users to New version while routing max users to current version**


![image](https://github.com/chandika-git/test1/assets/97661137/765cf9c2-a646-4264-b4b5-14d63d1d2f68)


**3. Decommission the old infrastructure when all the users are routed to the new version**


![image](https://github.com/chandika-git/test1/assets/97661137/1a91bfa9-003c-431a-91ca-75b401d92da4)


Lets see how this can be done.

`Deploying App Version 1`

* Create Launch configuration (app-version1-lc)
* Create Auto Scaling Group (app-version1-asg)
* Create Target group (app-version1-tg)
* Attach Auto Scaling Group to Target Group
* Create Application Load balancer (app-alb)
* Forwarding traffic to target group using ALB rules

`Deploying App Version 2`

* Rolling out App's New version. Application with new features has to be deployed in another target groups
* Create Launch configuration (app-version2-lc)
* Create Auto Scaling Group (app-version2-asg)
* Create Target group (app-version2-tg)
* Attach Auto Scaling Group to Target Group
* Forwarding % of traffic to new target group using ALB rules

`Enabling group level stickiness`

### Few terms to understand

_Application Load balancer_ is used to route the requests to a specific target group(servers) based on the rules defined in it

_Target group_ is a group of servers/instances which process and serves the request back to Application Load balancer

_Auto scaling group_ is used to automatically provision new instances so as to handle the peak requests. To what limit Auto scaling group could create new instances is defined in min, max and desired capacity. By using scaling policies of Auto scaling group, we can set to provision new instances based on resource utilization metrics (dynamic scaling policies). It is attached to target group so that the new instances created by Auto scaling group would be attached to the corresponding target group. And so, application load balancer would start to send requests to the new instance which is recently attached to the target group by the Auto scaling group

_Launch configuration_ is a template contains the configuration and specification of an instance which Auto scaling group use to provision new instances


### Let's first look at the deployment of version1 of the App under an Application Load balancer

# Create Launch configuration (app-version1-lc)

EC2 >> Auto Scaling groups >> Create Auto Scaling group

Launch configuration Name : app-version1-lc

AMI : ami-0xxxxxxx (You can get Amazon Linux ID from EC2 Instance Launch Panel)


Instance type : t2.micro



![image](https://github.com/chandika-git/test1/assets/97661137/20b23d02-ebdb-48de-a187-514164c7bd2f)

![image](https://github.com/chandika-git/test1/assets/97661137/12605aa6-0540-41f9-918b-123a97aed23c)

![image](https://github.com/chandika-git/test1/assets/97661137/93039d27-47dc-40ef-9d96-b8ffd0812130)

![image](https://github.com/chandika-git/test1/assets/97661137/809c7dc7-ae2b-48e1-97ff-063368c3237b)

![image](https://github.com/chandika-git/test1/assets/97661137/43b8cbfb-9fc2-4c9b-8d61-7744404486d0)

![image](https://github.com/chandika-git/test1/assets/97661137/b93100f2-877c-4f8f-88d5-6cd64a308911)

![image](https://github.com/chandika-git/test1/assets/97661137/2d240959-f732-43dd-94e0-7c39bc860b7a)

![image](https://github.com/chandika-git/test1/assets/97661137/772a251e-5ba5-44af-8186-0975744cb6aa)

![image](https://github.com/chandika-git/test1/assets/97661137/25aef24e-388b-4bb2-858b-465682703db8)

![image](https://github.com/chandika-git/test1/assets/97661137/9ec5f247-06db-4d2a-840c-a9bb618ebcbd)

![image](https://github.com/chandika-git/test1/assets/97661137/8667bcd3-6c5a-45c5-b7a9-f9fa5ed35860)


Note : Launch configuration is deprecated, hence AWS suggest to use Launch template instead.


# Create Auto Scaling Group (app-version1-asg)


EC2 >> Auto Scaling groups >> Create Auto Scaling group

![image](https://github.com/chandika-git/test1/assets/97661137/cae584e2-574f-4ca8-9a1f-6d4d0fe3a64b)

![image](https://github.com/chandika-git/test1/assets/97661137/4f1ba3bb-180b-487d-af92-3e3c6480979f)


![image](https://github.com/chandika-git/test1/assets/97661137/f862da62-d72c-4115-a458-7642e339ef06)

![image](https://github.com/chandika-git/test1/assets/97661137/ecf7a1cb-1812-45b4-b13d-43336df406e4)

![image](https://github.com/chandika-git/test1/assets/97661137/6203e83e-fe33-410e-afb7-e9bc5dfc3805)

![image](https://github.com/chandika-git/test1/assets/97661137/d938d417-0d8f-48e5-b2d3-8b005d77b13b)


![image](https://github.com/chandika-git/test1/assets/97661137/31ad07df-263f-4dba-affd-739d432917b4)

![image](https://github.com/chandika-git/test1/assets/97661137/85d1871c-ac24-495d-88b1-68cf8fda1dc8)



# Create Target group (app-version1-tg)

![image](https://github.com/chandika-git/test1/assets/97661137/032cea4e-b991-4501-8e37-966546e759d7)

![image](https://github.com/chandika-git/test1/assets/97661137/ce7af5c5-b6ad-4e1b-9a61-85a1df794da3)


![image](https://github.com/chandika-git/test1/assets/97661137/15915bdf-9db3-435a-bc8c-c28bb3657a89)

![image](https://github.com/chandika-git/test1/assets/97661137/776ad5fd-ad02-4527-b83c-37281ba94da7)

![image](https://github.com/chandika-git/test1/assets/97661137/3649dc50-7ae6-4c5b-aade-727467724a09)

![image](https://github.com/chandika-git/test1/assets/97661137/437b0302-9ee8-48b2-b44e-9494fdd1aa8b)

![image](https://github.com/chandika-git/test1/assets/97661137/67018803-b7c0-4e36-8002-b11e4bbb43c0)


# Attach Auto Scaling Group to Target Group


# Create Application Load balancer (app-alb)


# Forwarding traffic to target group using ALB rules