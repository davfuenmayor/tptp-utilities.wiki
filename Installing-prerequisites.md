### 0. Setting up Amazon Web Services (AWS) account
 
+ Create an account in AWS (from inside your _root_ amazon.com user account)
+ Create dedicated AWS User (it is a bad practice to use your root account for AWS development)
   -  Starting from the AWS management console: go to "Identity and Access Management" (IAM)
   -  Go to "Users" - create new user (activate both password and programmatic access). Give this user admin rights. If in doubt consult [here](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).
   -  AWS generates automatically an "access key" for the new user. It has to parts: a public "ID" and a private "secret". Make sure to store both safely for further use. Also store the sign-in URL for login using the web interface.

### 1. Install AWS CLI (command line interface)
+ Follow this [tutorial](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html)
+ Verify that installation is successful by running `aws --version`
+ Before use, AWS CLI needs to be [configured](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html). You can simply run `aws configure` and follow the indications. You need to enter your user credentials (access key). For convenience set as default region: **eu-central-1** and as default output format: **yaml**.

### 2. Install Podman/Docker
+ For Podman: Follow [instructions](https://podman.io/docs/installation)
+ For Docker: Follow [instructions](https://docs.docker.com/get-docker/). Alternatively, on Debian-based systems, just type:
`sudo apt install docker.io`
+ In the following we will use `docker` generically for CLI examples (you can use `podman` instead or alias `docker` to `podman`)


### 3. Connecting Podman/Docker to the container registry (ECR)
We need a central place, i.e. a *container registry*, where we will upload/share our built Docker images. Well-known container registries for _public_ images are, for instance, [Docker Hub](https://hub.docker.com) or AWS [ECR public](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html). We can also deploy our own *private* container images to a *private* repository in AWS [ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html). 
In the examples below we will employ AWS ECR.
The idea is that for each image (prover, component, etc) we will have a *repository* (name format: `tptp/<image-name>`). We will later see how to create repositories.
+ A first step is to authenticate the Podman/Docker to the ECR registry, so we can later run docker *tag/push* commands. This works slightly different for public vs. private ECR repositories.
For public repositories: \
`aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws` \
For private repositories: \
`aws ecr get-login-password --region <your-aws-region> | docker login --username AWS --password-stdin <your-account-number>.dkr.ecr.<your-aws-region>.amazonaws.com`
