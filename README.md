# CI/CD Pipeline with GitHub Actions and AWS ECR.

## ci-cd-python - Commands to install Docker on EC2 

- Ensure port 80 is available

1. Create ECR - Registry.
2. Create EC2 Instance With Docker installed and login to ECR.
3. Setup GitHub Actions Secrets.

```sh
sudo yum update -y
sudo amazon-linux-extras install docker
sudo service docker start
sudo systemctl start docker
sudo service docker status
sudo groupadd docker
sudo usermod -a -G docker ec2-user
newgrp docker
docker —-version

# create ECR with name: my-flask-app
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 866824485776.dkr.ecr.us-east-1.amazonaws.com
```


## Clean up 

- Delete the security credentials(Access Keys) of IAM user.
- Terminate the EC2 Instance
- Delete the ECR Repo.