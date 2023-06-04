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

![image](https://github.com/chandika-git/test1/assets/97661137/20b23d02-ebdb-48de-a187-514164c7bd2f)

![image](https://github.com/chandika-git/test1/assets/97661137/12605aa6-0540-41f9-918b-123a97aed23c)


Note : Launch configuration has become a deprecated one, hence AWS suggest to use Launch template instead.


# Create Auto Scaling Group (app-version1-asg)


# Create Target group (app-version1-tg)


# Attach Auto Scaling Group to Target Group


# Create Application Load balancer (app-alb)


# Forwarding traffic to target group using ALB rules