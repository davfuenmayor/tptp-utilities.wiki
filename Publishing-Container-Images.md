#### (Important: Before starting make sure you have installed the prerequisites. See corresponding wiki page.)

### General Infos

+ To build a docker image run the command (from the directory where the Dockerfile resides): `docker build -t <image-name> .` (See [build options](https://docs.docker.com/engine/reference/commandline/image_build/)
+ Run the container image locally using the [Docker run](https://docs.docker.com/engine/reference/commandline/run/) command: `docker run -p 9000:8080 <image-name>`

### Deployment to container registry (ECR)
As mentioned before, we deploy our *private* container images to AWS container registry [ECR](https://aws.amazon.com/ecr/).
The idea is that for each image (prover, component, etc) we will create a *repository* in ECR. We can employ, for instance, as naming convention for repositories: `tptp/<image_name>`.
+ We can create repositories using the the AWS CLI \
`aws ecr create-repository --repository-name tptp/<image_name> --image-scanning-configuration scanOnPush=false --image-tag-mutability MUTABLE`
+ or alternatively we can [use the web console](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-create.html) 
+ Before uploading an image to its corresponding ECR repository we first need to tag it: \
`docker tag <image_name>:<version> <aws-account-number>.dkr.ecr.<aws-region>.amazonaws.com/tptp/<image_name>:<version>`
+ Then we can upload (in case of authorization error see below): `docker push <aws-account-number>.dkr.ecr.<aws-region>.amazonaws.com/tptp/<image_name>:<version>`
+ More info on using [Docker push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)

### (Sometimes required) Authenticate Docker CLI to ECR registry
When trying to push to an image repository, Docker might complain that `Your authorization token has expired.` We need to (re)authenticate. See for this the previous Wiki page.
