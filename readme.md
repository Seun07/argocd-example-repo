# notes on ArgoCD
Argocd manages kubernetes deployment workload on minikube


What is Argo Cd  and how does it help in the deployment of your kubernetes workflow


Benefits


Serves as a disaster recovery tool

Controls multiple clusters

Serves as security for your kubernetes workload files(using github as single source  of truth)

Enables rollback in terms of issues

Enables version control


Argocd is GitOps tool, by far the most popular

 It focuses on CD  part of the deployment processes ,

It less concern with the ci part

—----

For the CI part:

-Developer pushes code

-Triggers a cicd process

- CI part is where you 

-build and test the codes for vulnerabilities and bugs,

-If ur applications build with react 

-U install npm install r dependencies

- builds ur codes with dockerfile and push ur image to docker registry,

-do a pull request for approval


—----

For the CD part:

-You need to pull ur docker image into kubernetes cluster e.g aws-eks or minikube

-But first you must authenticate with you repo and where your cluster is running

After you must have done that

-create your deployment files and reference the docker image or ecr (url)

-Now use kubectl in applying your kubernetes configurations kubectl apply -f


-Argo Cd works with a set of GitOps  principles, you only need to have ci sorted out in ur pipeline you do not need to include the cd part

-you just install an agent on your kubernetes cluster that is ur Argo CD

–So you map this ur Argocd to your Github repo using the directory

-so basically the Argo cd  pulls the configuration files from your github repo(using the pull configuration model


- Now this configuration files contains your desired state while your kubernetes cluster is your actual state of your k8s cluster of ur current configuration


-So Argo cd checks the difference between your desired state and your configuration state(k8s cluster) if there is any differentiate allows the changes to take place on your kubernetes cluster using github as the single source of truth

–supposing you have nginx version 1 on your github repo and you have same thing image on kubernetes cluster, if for any reason it changes to version 2 on your github repo Argo cd will effect the changes on k8s cluster, it will deplore that change on the k8s to march that desired state, the changes will be done automatically.

-you do not need to other authentication or confirmation u only need ur CI steps completed to feed into the Argo cd using pull request model 


So let's see how it works

–make sure you have minikube working 

-Run the command 

Minkube start

Minikube status


-now isntall Argocd on this minikube cluster that's running



#go to this site


https://argo-cd.readthedocs.io/en/stable/getting_started/


#first create a namespace argocd


kubectl create namespace argocd


kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


#now check for all the pods


Kubectl get pods


# for you to check for the argo cd pods in its namespace


Kubectl get pods -n argocd


# check for the services


Kubectl get svc -n argocd


k get services -n argocd


# there are lots of services but there is a particular service we need called the 


Argocd-server



# Port Forwarding¶
# Kubectl port-forwarding can also be used to connect to the API server without 

Forward Ports
k get services -n argocd

kubectl port-forward service/argocd-server -n argocd 8080:443

Forwarding from 127.0.0.1:8080 -> 8080



# use below to get the argo cd gui

127.0.0.1:8080


Forwarding from [::1]:8080 -> 8080



# Get Credentials
#The username is admin but use the below to get the password


kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

Install ArgoCD CLI / Login via CLI
brew install argocd

kubectl port-forward svc/argocd-server -n argocd 8080:443

argocd login 127.0.0.1:8080



Creating an Application using ArgoCD CLI:
argocd app create webapp-kustom-prod \

--repo https://github.com/devopsjourney1/argo-examples.git \

--path kustom-webapp/overlays/prod --dest-server https://kubernetes.default.svc \

--dest-namespace prod



Command Cheat sheet
argocd app create #Create a new Argo CD application.

argocd app list #List all applications in Argo CD.

argocd app logs <appname> #Get the application’s log output.

argocd app get <appname> #Get information about an Argo CD application.

argocd app diff <appname> #Compare the application’s configuration to its source repository.

argocd app sync <appname> #Synchronize the application with its source repository.

argocd app history <appname> #Get information about an Argo CD application.

argocd app rollback <appname> #Rollback to a previous version

argocd app set <appname> #Set the application’s configuration.

argocd app delete <appname> #Delete an Argo CD application.



=============

Once you have your argocd installed locally

Then make sure you have ur github code ready

-Enter application help-webapp-dev

-application name -choose default

-sych policy choose manual for now until you become comfortable (most companies selects automatic for dev environment and manual for production until they become more comfortable

-choose auto create namespace

- under source please enter your github repository like below

https://github.com/clement2019/argocd-examples


-for the path choose helm-webapp

-destination choose https://kubernetes.default.svc

-namespace enter dev


–it has detected that it is a helm application

Now if you check your github codes you will see under the helm that we have three files

Values-dev.yaml

Values-prod.yaml

Values.yaml


-for VALUES FILES choose  Values-dev.yaml


–now hit create button


#argocd will pick it up right away then do the following


And its saying status: missing or outofsynch (or its out sink) bc argocd can see everything but it has not seen the application but it can do anything although it was suppose to work automatically by the design in real state but it doesn't see this application within our kubernetes cluster but this is happening bc we have set it to manual

Click the outofsync

 So in other to sync our application we need to click the sync button manual and

Again click the SYNCHRONISE button

-now u can see that right away it has detected our application



# to check if its well pls run the command below to confirm if our application actually deploy there


kubectl get all -n dev


# you will see that all the pods are running


Now to make sure the application itself is working

Get the port forwarding command again


And check the application on this port 8888


kubectl port-forward service/myhelmapp:8888:80


U didnt get anything bc you didn't specify the namespace


kubectl port-forward service/myhelmapp:8888:80 -n dev


#wala! The application is deployed on the browser now lets go ahead and turn auto synchronization and actually make a change to our application and watch argo cd deployed into it.


Now head on to app details and click on it

Click on edit under n health syc policy 

–enable automatic sync

Click Ok

Now go back to github within our application

Check in values-dev.yaml and change the replicas from 5 to 2.

Come back to ago cd and click the refresh button to and noticed how argocd quickly reflect the changes and notice how the pods start dying to remain 2


Rollback in Argo cd


Lets pretend like what we just did its a bad  configuration change and we want to roll back 

You can either apply the fix in github if you know what the fix is Argo cd will automatically pick those fixes and make the necessary changes in production

But if you don't know what the fix are but you want to roll back to the working version what you want to do is

When you click the roll back button u know see history of previous work done , get the github number and roll back,

It will ask u to remove auto sync

# Follow this video to be a ArgoCD Boss
https://youtu.be/JLrR9RV9AFA


# Installing latest/stable version of ArgoCD
```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Forward Ports
```
k get services -n argocd
kubectl port-forward service/argocd-server -n argocd 8080:443
```

### Get Credentials
```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

# Install ArgoCD CLI / Login via CLI
```
brew install argocd
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd login 127.0.0.1:8080
```

# Creating an Application using ArgoCD CLI:
```
argocd app create webapp-kustom-prod \
--repo https://github.com/devopsjourney1/argo-examples.git \
--path kustom-webapp/overlays/prod --dest-server https://kubernetes.default.svc \
--dest-namespace prod
```

# Command Cheat sheet
```
argocd app create #Create a new Argo CD application.
argocd app list #List all applications in Argo CD.
argocd app logs <appname> #Get the application’s log output.
argocd app get <appname> #Get information about an Argo CD application.
argocd app diff <appname> #Compare the application’s configuration to its source repository.
argocd app sync <appname> #Synchronize the application with its source repository.
argocd app history <appname> #Get information about an Argo CD application.
argocd app rollback <appname> #Rollback to a previous version
argocd app set <appname> #Set the application’s configuration.
argocd app delete <appname> #Delete an Argo CD application.
```





