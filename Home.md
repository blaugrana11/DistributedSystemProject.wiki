``Welcome to the DistributedSystemProject wiki !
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
    ├── db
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



## CI/CD pipeline

Our project is separated into three different branches (main, dev, test), each one representing a distinct namespace (production, developpement and testing respectively). Each time a code is pushed on any of the branches, a specific job will run.

The pipeline is triggered using Github Actions, and every pipeline instructions is written in a single cicd.yml file.

### Developpement branch

When code is pushed onto "Dev", the goal here is to make sure that the new code doesn't break, so only the unit tests are ran.

### Test branch

Here we have two goals : verify again that the new code don't break the tests (so we run the unit tests again), and we build a new Docker image tagged with a timestamp for traceability, that is pushed to DockerHub. This way, when the test branch is updated, a new testing image can be deployed automatically.

### Production branch

This is the production deployment stage of our CI/CD pipeline, in other word this is the part that ships the app in production. On top of doing the unit tests like the previous jobs, it builds and push the finale Docker image tagged with the actual software version number retrieved from the version.txt file.
## Database setup

<img width="1032" height="484" alt="image" src="https://github.com/user-attachments/assets/e37cbb4c-0ff6-4282-8255-6bce7ce4e5ab" />


## Monitoring & scaling instructions and setup

## Onboarding guide

