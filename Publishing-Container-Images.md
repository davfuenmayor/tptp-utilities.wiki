#### (Important: Before starting make sure you have installed the prerequisites. See corresponding wiki page.)

### Building and running containers

+ To build a docker image run the command (from the directory where the Dockerfile/Containerfile resides): \
`docker build -t <image-name> .` \
See [build options](https://docs.docker.com/engine/reference/commandline/image_build/)

+ Run the container image locally using the [Docker run](https://docs.docker.com/engine/reference/commandline/run/) command.
    - To run in interactive mode (if <command> is not given it executes Dockerfile's entrypoint) \
`docker run --rm -it <image-name> <command>`
    - To run in detached mode (e.g. start entrypoint as a server): \
`docker run --rm -d <image-name>` \
For further functionalities (mapping ports, volumes, etc.) have a look at the corresponding Docker documentation.

+ Log into a running container (use `docker ps` to get the corresponding <CONTAINER-ID>) \
`docker exec -it <CONTAINER-ID> bash`


### Deployment to container registry (ECR)

As mentioned before, we deploy our container images to AWS container registry [ECR](https://aws.amazon.com/ecr/).
The idea is that for each image (prover, component, etc) we will create a *repository* in ECR. We can employ, for instance, as naming convention for repositories: `<repo-name> = <image-name> = tptp/<local-image_name>` (where `<local-image-name>` is the name of the container image in your computer as rendered by `docker images`).

The procedure varies slightly depending whether our repository is public or private. We will be working with [these ECR repositories](https://us-east-1.console.aws.amazon.com/ecr/repositories?region=us-east-1).

+ We can create repositories using the the AWS CLI. 
    - To create a private repository (in your default region): \
`aws ecr create-repository --repository-name <repo-name>`
    - Public repositories can be created only in the *us-east-1* region (take note of the _registry alias_ in the returned _repositoryUri_ having the form `public.ecr.aws/<registry-alias>/<repo-name>)` \
`aws ecr-public create-repository --repository-name <repo-name> --region us-east-1`
    -  Alternatively we can use the web console for [private](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-create.html) or [public](https://docs.aws.amazon.com/AmazonECR/latest/public/public-repository-create.html) repos.

+ Before uploading an image to its corresponding ECR repository we first need to tag it.
    - For private repos: \
`docker tag <local-image-name>:<version> <aws-account-number>.dkr.ecr.<aws-region>.amazonaws.com/<image-name>:<version>`
    - For public repos (see note on registry aliases below): \
`docker tag <local-image-name>:<version> public.ecr.aws/<registry-alias>/<image-name>:<version>`

+ We can now push to the repo (in case of authorization error see note below). 
    - For private repos: \
`docker push <aws-account-number>.dkr.ecr.<aws-region>.amazonaws.com/<image-name>:<version>`
    - For public repos (see note on registry aliases below): \
`docker push public.ecr.aws/<registry-alias>/<image-name>:<version>`

+ More info on using [Docker push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)

#### Note on automatically-generated registry aliases
A default alias is associated with your public registry once your first public repository is created. The registry alias is displayed as a prefix to the repository name in the repository URI. A custom alias can be requested on the Registry settings page.

#### (Sometimes required) Authenticate Docker CLI to ECR registry
When trying to push to an image repository, Docker might complain that `Your authorization token has expired.` We need to (re)authenticate. See for this the [Installing Prerequisites page](Installing-prerequisites#3-connecting-podmandocker-to-the-container-registry-ecr).
