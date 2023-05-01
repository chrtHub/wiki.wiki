### EFS + EC2
* ssh
* `sudo yum install -y amazon-efs-utils`
* `sudo mkdir /efs-mount-chrtgpt`
* `sudo mount -t efs fs-0642b87cbcee2ccab:/ /efs-mount-chrtgpt`
* `df -h`
* `echo 'hello world' | sudo tee /efs-mount-chrtgpt/hello.txt > /dev/null`
* `sudo cat /efs-mount-chrtgpt/hello.txt`
