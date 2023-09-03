# EC2

### Establish SSH
* From AWS EC2 Console, choose a specific instance and click the "Connect" button
  * For SSH from local machine, use instructions in the the SSH client tab 
    * `chmod 400 KEY_PAIR_FILENAME.pem` - required for using a key pair from a `.pem` file to authenticate SSH sessions
    * to view permissions, use `ls -l` (list, long format) and verify that the `.pem` file has `-r--------` (read-only) permission
    * `ssh -i "nifi-01-key-pair.pem" ec2-user@ec2-3-80-163-45.compute-1.amazonaws.com` - example shell script to SSH to EC2 instance
  * For SSH from browser, use EC2 Instance Connect

### SSH helpers
* Update packages
  * `sudo yum update -y` - update all installed packages
* `amazon-linux-extras list` - list all [Amazon Linux Extras](https://aws.amazon.com/premiumsupport/knowledge-center/ec2-install-extras-library-software/)

### Change EC2 instance key pair
```sh
# get public key information for private key
ssh-keygen -y -f KEY_PAIR_FILE.pem
# example output
# ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCzeC+K+qmbCDPAPhqMv9ictGI+P4lc028UrtF6QpbD5dVYwt814UVk/I9FSMjrF66waRZcftP88q5PJFQaiFr61ZNGtwPH4kH3TGhrf7GynvBXRRFBGlivhs6WTBS3rIQfTkvuZnwIjN7f+1F9bhOeOrqKAwp07U8ys9EokJBVeWZc+q1b4Yre715beO+Tz2KjV7+ruPwUInVAEehzJWNzEYgiA2hW8I8Ugq7FPgTpb2zXbbAYkmM5j0AHWv58Xio3Wld07IoL8aVznIn7oEfm0MfvOBAtWhe5i7Vi/jbrC0FoJFrWw9PnBLCBroGf8OA7MWYRXfYNDjK5cOsi+CiR

## "regular" SSH to instance
ssh -i "ssh-keygen -y -f KEY_PAIR_FILE.pem" ec2-user@18.207.101.199

# view ssh public key identifier
cat .ssh/authorized_keys

# overwrite public key identifier in .ssh/authorized_keys
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCzeC+K+qmbCDPAPhqMv9ictGI+P4lc028UrtF6QpbD5dVYwt814UVk/I9FSMjrF66waRZcftP88q5PJFQaiFr61ZNGtwPH4kH3TGhrf7GynvBXRRFBGlivhs6WTBS3rIQfTkvuZnwIjN7f+1F9bhOeOrqKAwp07U8ys9EokJBVeWZc+q1b4Yre715beO+Tz2KjV7+ruPwUInVAEehzJWNzEYgiA2hW8I8Ugq7FPgTpb2zXbbAYkmM5j0AHWv58Xio3Wld07IoL8aVznIn7oEfm0MfvOBAtWhe5i7Vi/jbrC0FoJFrWw9PnBLCBroGf8OA7MWYRXfYNDjK5cOsi+CiR" > .ssh/authorized_keys

# view ssh public key identifier
cat .ssh/authorized_keys
```

# Docker
### Common Dockerfile commands that build image layers
```dockerfile
FROM python
RUN pip install flask
WORKDIR /app
COPY . . 
CMD python app.py
```

### Build Images - on Mac M1 for AMD64 architecture
* `docker buildx build --platform linux/amd64 --tag ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com/REST_OF_NAME:TAG .`
  * Docker Hub: In the OS column, mouseover the Linux penguin to see the image’s architecture

### Re-tag an Image
* `docker tag IMAGE_NAME:IMAGE_TAG ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com/REST_OF_NAME:TAG` - tag image (`chrt` is the ECR repository name)

### Using Docker on EC2 instance via SSH
* `sudo amazon-linux-extras install docker`
* `sudo service docker start`
* `sudo usermod -a -G docker ec2-user` - adds `ec2-user` to group `docker`. After logging out and logging in, `ec2-user` can execute docker commands without `sudo`
* `docker run -d --rm -p 80:80 ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com/REST_OF_NAME:TAG` - run a container from an image

### Docker Compose
* [Installing the Compose plugin on linux](https://docs.docker.com/compose/install/linux/)
```console
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins 
curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
```
```console
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
```
```console
docker compose version
```
* `docker-compose up -d` - start all containers, networks, volumes, etc. in docker-compose.yaml (in detached mode)
* `docker-compose down` - stop and delete all containers, networks, etc., but not volumes 
* `docker-compose down -v` - also delete volumes

### List images and containers
* `docker ps` - list running processes (containers)
* `docker ps -a` - list running and stopped processes (containers)
* `docker rm CONTAINER` - remove a container
* `docker images` - list images
* `docker rmi IMAGE_NAME:IMAGE_TAG` - remove an image

### Volumes and Bind Mounts
* <<>>

# ECR (Elastic Container Registry)

### CLI Login for using Docker locally to push to ECR remotely
* `aws ecr get-login-password | docker login --username AWS --password-stdin ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com` - get login auth token, pass auth token to docker

### Push Images to ECR 
* `docker push ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com/REST_OF_NAME:TAG` - push image to repository

### Pull images from ECR
* `docker pull ACCOUNT_NUMBER.dkr.ecr.us-east-1.amazonaws.com/chrt:latest` - `chrt` is the repository??

### References
* [Using Amazon ECR with the AWS CLI](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html)

# ECS (Elastic Container Service)
### Components
* ECS Cluster - Logical grouping of Services and Tasks
  * Specifies the deployment type as EC2 or Fargate 
    * EC2 - user chooses instance type
    * Fargate - instances are provisioned automatically when a Task or Service is run
* ECS Service - manages the lifecycle of a group of ECS Tasks (can be single Task)
  * ECS Task - runs a Task Definition then shuts down?
* ECS Task Definition - one or more containers with specified container images and per-container compute resources
* Container - Running instance of a container image, can have its compute resources specified within an ECS Task Definition
* Container Image - the build artifact of a docker build process, defined by a Dockerfile
* Fargate VM - runs ECS Tasks
### Deployments
* Push to GitHub and merge into main branch
* CodePipeline triggers on main branch change, builds image, pushes image to ECR
* CodeDeploy triggers the creation of a Task Revision using a container based on the latest image from ECR
* CodeDeploy triggers a rolling update of the ECS service by deploying Tasks based on the new Task Definition

# Kubernetes (K8s)
* <<>>

# EKS
* [AWS EKS Best Practices](https://aws.github.io/aws-eks-best-practices/)
* [AWS Containers Roadmap](https://github.com/aws/containers-roadmap/projects/1)