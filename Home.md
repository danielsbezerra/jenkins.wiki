# Pipeline as a code
Groovy vs Declarative

# Jenkins Pipelines vs Job DSL
* Both have the capability to contribute in CI/CD process
* Jenkins Job DSLs creates **new jobs**
* Jenkins Pipelines is a **job type**

# Utility
* **Jenkins Job DSLs** can create **new pipeline jobs**

# Jenkins slaves

Easy to expand build capacity. Jenkins web UI in a small master node and other worker nodes (slaves).

## Architecture (Jenkins plugins)
* EC2 - automatically starts new slave nodes.
* Docker - spin up a slave container, runs a build and tear it down.
* Elastic Container Service (ECS) - docker orchestrator in the cloud.

