Welcome to the DistributedSystemProject wiki !
The goal of this project is to build a fully distributed application deployment architecture, going from the handling of the cache to the sharding of the database.
Here is the file architecture of the project : 


    .
    ├── Dockerfile
    ├── README.md
    ├── appl
    │   ├── __init__.py
    │   ├── application.py
    │   ├── requirements.txt
    │   └── tests
    │       ├── __init__.py
    │       └── test_application.py
    ├── k8s
    │   ├── dev
    │   │   ├── clusterip-application-service.yaml
    │   │   ├── deployment.yaml
    │   │   └── namespaces.yaml
    │   ├── prod
    │   │   ├── clusterip-application-service.yaml
    │   │   ├── deployment.yaml
    │   │   ├── job-dbtest-refresh.yaml
    │   │   ├── mongodb
    │   │   │   ├── mongo-configsvr.yaml
    │   │   │   ├── mongo-router.yaml
    │   │   │   └── mongo-shards.yaml
    │   │   └── varnish
    │   │       ├── varnish-configmap.yaml
    │   │       ├── varnish-deployment.yaml
    │   │       └── varnish-service.yaml
    │   ├── resources
    │   │   ├── flask-ingress-prod.yaml
    │   │   ├── flask-ingress-test.yaml
    │   │   └── flask-ingress.yaml
    │   └── test
    │       ├── clusterip-application-service.yaml
    │       ├── deployment.yaml
    │       ├── mongodb
    │       │   ├── mongo-configsvr.yaml
    │       │   ├── mongo-router.yaml
    │       │   └── mongo-shards.yaml
    │       ├── varnish
    │       │   ├── varnish-configmap.yaml
    │       │   ├── varnish-deployment.yaml
    │       │   └── varnish-service.yaml
    │       └── watcher-cronjob.yaml
    ├── version.txt
    └── watcher
        ├── Dockerfile
        ├── requirements.txt
        └── watcher.py


## Project Root

**Dockerfile**  
Defines how to build the Docker image for the Flask application.

**version.txt**  
A simple text file storing the current version number of the application. This is used in the CI/CD pipeline to push the image to Docker Hub with the corresponding version tag.

## `appl` Directory
Contains the main application file, the requirements, and a folder for unit tests.

## `k8s` Directory
Contains all Kubernetes manifests needed to deploy the application and its associated services across different environments (dev, test, prod).

### `dev`
- **namespaces.yaml**: A small manifest to create the three namespaces: dev, test, and prod.  
- **deployment.yaml**: Deploys the Flask application pods.  
- **clusterip-application-service.yaml**: Exposes the Flask app as a ClusterIP service.  

The **dev namespace** is used for local testing or CI before pushing changes to the test environment.

### `test`
Includes the Flask app, a sharded and replicated MongoDB database, the Varnish cache, and a CronJob.  
- `deployment.yaml` and `clusterip-application-service.yaml` serve the same purpose as in dev, but for the test namespace.  
- **mongodb folder** contains:
  - **mongo-configsvr.yaml**: Sets up a StatefulSet for the Config Server and its associated headless service. The headless service ensures each Config Server pod has a stable DNS, necessary for `mongos` and the shards to contact them individually.  
  - **mongo-router.yaml**: Deploys replicas of the `mongos` routers along with the associated ClusterIP service.  
  - **mongo-shards.yaml**: Deploys the three shards and their associated headless services. Each shard has 3 replicas.  
- **varnish folder**:
  - **varnish-deployment.yaml**: Deploys Varnish pods.  
  - **varnish-service.yaml**: Creates the ClusterIP service for Varnish pods.  
  - **varnish-configmap.yaml**: Configures Varnish cache settings.  
- **watcher-cronjob.yaml**: Deploys a CronJob that runs a Python script (found in the `watcher` folder) at regular intervals. This script pulls the latest Docker image from Docker Hub into the test namespace.

### `prod`
Very similar to the test environment. Differences include:  
- No watcher, as manual intervention is required to deploy the application in production.  
- **job-dbtest-refresh.yaml**: Populates the test database with data from the production database. The approach can vary, keeping in mind that the test infrastructure is usually much less powerful than production.

## `resources` Directory
Contains manifests that define Ingresses read by the Ingress Controller. There is one Ingress per environment:  
- `flask-ingress.yaml` for dev  
- `flask-ingress-test.yaml` for test  
- `flask-ingress-prod.yaml` for prod  

The Ingress Controller, along with its associated services and jobs, was deployed via the command:  
    ```kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/baremetal/deploy.yaml```


This fetches the YAML from the official Ingress NGINX repository, which contains all the Kubernetes objects required to run the Ingress Controller.


## Overall architecture

<img width="1414" height="334" alt="image" src="https://github.com/user-attachments/assets/10920e44-6190-495c-a496-3dcd0b8a8a0e" />


## Cluster setup instructions

This section explains how to set up the local Kubernetes cluster for our Flask + MongoDB + Varnish application.

### 1. Create Namespaces
We use three namespaces: `dev`, `test`, and `prod`. The `dev` namespace is for local testing or CI pipelines, `test` for integration-like testing with sharded MongoDB, and `prod` for production-like deployments.

    kubectl apply -f k8s/dev/namespaces.yaml


### 2. Deploy the Application

#### 1. Flask App: Each namespace has its own deployment and service. For example, in dev:

	kubectl apply -f k8s/dev/deployment.yaml


	kubectl apply -f k8s/dev/clusterip-application-service.yaml


- deployment.yaml deploys the Flask pods.
- clusterip-application-service.yaml exposes the service via ClusterIP.

#### 2. MongoDB Sharded Cluster (for test and prod):
Deploy Config Server (StatefulSet) + Headless Service:

	kubectl apply -f k8s/test/mongodb/mongo-configsvr.yaml


Deploy Mongos Routers + ClusterIP service:


	kubectl apply -f k8s/test/mongodb/mongo-router.yaml


Deploy Shards (3 shards × 3 replicas) + Headless Services:


	kubectl apply -f k8s/test/mongodb/mongo-shards.yaml



##### 1. Initialize the Config Server Replica Set

Enter a Config Server pod:
```bash
kubectl exec -it mongo-configsvr-0 -n test -- mongosh
```

Then execute:
```javascript
rs.initiate({
  _id: "rs-config-server",
  configsvr: true,
  members: [
    { _id: 0, host: "mongo-configsvr-0.mongo-configsvr.test.svc.cluster.local:27019" },
    { _id: 1, host: "mongo-configsvr-1.mongo-configsvr.test.svc.cluster.local:27019" },
    { _id: 2, host: "mongo-configsvr-2.mongo-configsvr.test.svc.cluster.local:27019" }
  ]
})
```

##### 2. Initialize the Shard Replica Sets

Do the same for each shard (shard1, shard2, shard3).

Example for shard1:
```bash
kubectl exec -it mongo-shard1-0 -n test -- mongosh
```

Then:
```javascript
rs.initiate({
  _id: "rs-shard-1",
  members: [
    { _id: 0, host: "mongo-shard1-0.mongo-shard1.test.svc.cluster.local:27018" },
    { _id: 1, host: "mongo-shard1-1.mongo-shard1.test.svc.cluster.local:27018" },
    { _id: 2, host: "mongo-shard1-2.mongo-shard1.test.svc.cluster.local:27018" }
  ]
})
```

##### 3. Connect the Shards via Mongos (the router)

Enter a Mongos pod:
```bash
kubectl exec -it mongo-router-0 -n test -- mongosh
```

Then connect the shards:
```javascript
sh.addShard("rs-shard-1/mongo-shard1-0.mongo-shard1.test.svc.cluster.local:27018,mongo-shard1-1.mongo-shard1.test.svc.cluster.local:27018,mongo-shard1-2.mongo-shard1.test.svc.cluster.local:27018")

sh.addShard("rs-shard-2/mongo-shard2-0.mongo-shard2.test.svc.cluster.local:27018,mongo-shard2-1.mongo-shard2.test.svc.cluster.local:27018,mongo-shard2-2.mongo-shard2.test.svc.cluster.local:27018")

sh.addShard("rs-shard-3/mongo-shard3-0.mongo-shard3.test.svc.cluster.local:27018,mongo-shard3-1.mongo-shard3.test.svc.cluster.local:27018,mongo-shard3-2.mongo-shard3.test.svc.cluster.local:27018")
```

##### 4. Enable Sharding on Your Database and Collection

Still in mongos:
```javascript
use proddb
sh.enableSharding("proddb")
sh.shardCollection("proddb.products", { _id: "hashed" })
```

This automatically distributes documents based on the `_id` key in a balanced way across the shards.


#### 3.Varnish Cache:


	kubectl apply -f k8s/test/varnish/varnish-deployment.yaml


	kubectl apply -f k8s/test/varnish/varnish-service.yaml


	kubectl apply -f k8s/test/varnish/varnish-configmap.yaml


#### 4.Watcher CronJob (for test only):


	kubectl apply -f k8s/test/watcher-cronjob.yaml


This cronjob pulls the latest Docker image from Docker Hub at regular intervals (2min).


### 3. Deploy Ingress Controller

For local setup, we deployed the NGINX Ingress Controller with the following command:

	kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/baremetal/deploy.yaml


This creates the ingress with its own namespace and you have now to edit the etc/hosts file and add those lines.

<img width="264" height="89" alt="Capture d’écran 2025-11-06 à 18 39 06" src="https://github.com/user-attachments/assets/1c9b007f-a425-4f76-be2c-7fd49dba6a83" />


The same procedure must be followed for the production environment, except that a different manifest must also be applied to refresh the test database with the production database using the following command:


	kubectl apply -f k8s/prod/job-dbtest-refresh.yaml

It's a job, so it only runs once. If you want to run the job again, you can use these commands.

	
	kubectl delete job refresh-testdb-job -n prod


	kubectl apply -f job-dbtest-refresh.yaml







## CI/CD pipeline

Our project is separated into three different branches (main, dev, test), each one representing a distinct namespace (production, developpement and testing respectively). Each time a code is pushed on any of the branches, a specific job will run.

The pipeline is triggered using Github Actions, and every pipeline instructions is written in a single cicd.yml file.

The following secrets are stored in the repository settings and referenced in the workflow:

- **DOCKER_USERNAME**: The username of the Docker Hub account used to build and push Docker images.  
- **DOCKER_PASSWORD**: The password or personal access token associated with the Docker Hub account, used for authentication when pushing images.

These secrets allow GitHub Actions to authenticate securely with Docker Hub, enabling the pipeline to build and push images without exposing credentials in the code.

### Developpement branch

When code is pushed onto "Dev", the goal here is to make sure that the new code doesn't break, so only the unit tests are ran.

### Test branch

Here we have two goals : verify again that the new code don't break the tests (so we run the unit tests again), and we build a new Docker image tagged with a timestamp for traceability, that is pushed to DockerHub. This way, when the test branch is updated, a new testing image can be deployed automatically.

### Production branch

This is the production deployment stage of our CI/CD pipeline, in other word this is the part that ships the app in production. On top of doing the unit tests like the previous jobs, it builds and push the finale Docker image tagged with the actual software version number retrieved from the version.txt file. We need to deploy manually by taking the image with the corresponding version tag from Docker Hub.
## Database setup

The database used is MongoDB, this is what its implementation looks like.

<img width="1032" height="484" alt="image" src="https://github.com/user-attachments/assets/e37cbb4c-0ff6-4282-8255-6bce7ce4e5ab" />

### Service Mongos Cluster IP and POD Mongos

When the flask app replicas want to read/write in the database, they send their requests directly to the Service Mongos Cluster IP (on the port 27017), which in turns load-balances the requests on the two POD Mongos (or rather forward its requests alternatively with no logic).

### Config server

Since the database is sharded, the data is distributed across multiple pods. In order to know to which pod to send the read/write requests, the POD Mongos will consult the config servers (port 27019) in order to know which is the shard to query. To be more precise, write request will always go to the primary of the replica set, while read requests can go either to the primary or the secondaries.

#### Inside a shard

Shard 1, shard 2 and shard 3 are what we call replica sets, and inside each replica set are multiple MongoDB pods working together as one logical shard. Inside shard 1 for example, mongo-shard-1-0 is a single MongoDB instance with a chunk of the data stored in its own PVC (Persistent Volume Claim). The same data is replicated in mongo-shard-1-1 and mongo-shard-1-2 (hence the name _replica_ set). That's how replication is achieved. In shard 2, another chunk of the data is stored and replicated, same for shard 3.

## Monitoring and scaling instructions and setup

We can monitor the health of our application with a dashboard. The dashboard is accessible through this link : 	http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

But first, we apply the manifest with the following command line 

	kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml

Once this is done, we need to create an account with admin account in order access it : 

	kubectl create serviceaccount admin-user -n kubernetes-dashboard
	kubectl create clusterrolebinding admin-user-binding --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:admin-user

To access this account, a token is required. The token is created with : 

	kubectl -n kubernetes-dashboard create token admin-user

And then we lauch the dashboard with

	kubectl proxy

Once in the dashboard, we will see something like this.
<img width="1002" height="574" alt="image" src="https://github.com/user-attachments/assets/4f72d4e8-e906-479d-b4e9-2b33a9040fc4" />

We have here a complete overview of how many elements are running, such as pods, deployments, jobs, etc... .

On top of the overview it provides, the dashboard is also a place where we can scale pods in order to match the demand of our applications. For example here, we see that we can scale the amount of pods of our flask app.


<img width="1077" height="571" alt="image" src="https://github.com/user-attachments/assets/7150d1bd-281f-4eb6-828e-4ff6c6675100" />



## Onboarding guide

This section is aimed at helping a new developper start working on the project quickly and effectvively. Create a folder clone the project inside.

	git clone https://github.com/blaugrana11/DistributedSystemProject

Enter then the project directory with

	cd DistributedSystemProject

Create a virtual environment

	python -m venv venv
	venv\Scripts\activate

Install the project dependencies with

	pip install -r appl/requirements.txt

Now that you have everything installed, and that you are connected to the cluster, your job now is to make modifications in the dev branch, specifically in the application.py file. Once you have made your changes, it's now time to push them on the dev branch.

Then configure the local development environment

	kubectl apply -f k8s/dev/namespaces.yaml
	kubectl apply -f k8s/dev/deployment.yaml
	kubectl apply -f k8s/dev/clusterip-application-service.yaml

Then run the app locally

	kubectl apply -f k8s/dev/clusterip-application-service.yaml


Finally access the service using a port forward

	kubectl port-forward svc/clusterip-application-service 5000:5000 -n dev



