In this section, we will learn how to deploy new releases/updates of your application without affecting the performance ensuring high availability and reliability. 

What is Canary deployment ?

The slow rollout of a new version of an existing application. Allowing the small percentage of users to have access on new version while major users will have access on the current running version. Metrics could be used to measure the success of new version deployment. 

`Deploying App Version 1 `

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