## CI/CD pipeline - CodeCommit stage
 
Log in to the AWS Management Console and search for CodeCommit. Click **Create repository**, name it "<repository-name>", optionally add a description, then click **Create**. The new repository is empty and shows the connection steps.
 
2026-12-12_12-55-21.png
 
Go to **IAM > IAM users** and click on your IAM user. Under the **Permissions** tab, click **Add permissions**, choose **Attach policies directly**, select "AWSCodeCommitFullAccess" and "AWSCodeCommitPowerUser", click **Next**, then click **Add permissions**.

2026-12-12_13-02-41.png
 
In the same IAM user, go to the **Security credentials** tab. Under "HTTPS Git credentials for AWS CodeCommit", click **Generate credentials**, then **Download credentials**.
 
Go back to the repository, click **Add file > Create file**, and add some content. Name the file "File-1", enter an **Author name** and **Email address**, then click **Commit changes** to commit it to main.
 
2026-12-12_13-14-28.png
 
Click **Clone URL > Clone HTTPS**. In a terminal, run: git clone <your-codecommit-repo-clone-https-url>
When prompted, enter the Git credentials you downloaded.
 
In the local repository folder, create a new file, "file-v1.txt". Run "git status" to check it, then "git add file-v1.txt" to stage it.
 
Commit and push the file:
 
&nbsp;&nbsp;&nbsp;&nbsp;*git commit -m "added new file"*<br>
&nbsp;&nbsp;&nbsp;&nbsp;*git push*
 
2026-12-12_14-44-49.png
 
Go back to the repository in CodeCommit and confirm that "file-v1.txt" appears next to "File-1".
 
2026-12-12_14-45-28.png
 
## CI/CD pipeline - CodeBuild stage
 
In AWS Management Console, go to CodeCommit, and select a repository to add the index.html file at. Click on Create file in Add file's drop down buttons. In Create a file, add content to it and name the file "index.html", and fill in the information for the Author name, Email address, Commit message - optional boxes as well. Hit Commit changes. 
 
In the Clone URL button, select Clone HTTPS and clone the repository to the instance and verify the files.
 
Screenshot 1
 
Create a buildspec.yaml file. 
After creating the file, git add buildspec.yaml, git commit -m "(add comment)", then git push origin main.
 
Screenshot 2 & buildspec.yaml's contents
 
version: 0.2
 
phases:
  install:
    commands:
      - echo Installing NGINX - echo apt-get install NGINX
      - sudo apt-get update
      - sudo apt-get install nginx -y
  build:
    commands:
      - echo Build started on date`
      - cp index.html /var/www/html
  post_build:
    commands:
      - echo Configuring NGINX
artifacts:
  files:
    -/var/www/html/index.html
 
Verify the file.
 
Screenshot 3
 
Go to CodeBuild, then go to Build projects and click on the Create project button. 
 
In Create build project, under Project configuration section, enter "<project-name>" for Project name. 
 
Under the Source section, for Source provider select AWS CodeCommit. For Repository, select the repository that was created earlier, "<repository-name>". For Reference type select Branch. For Branch, select main.
 
Under the Environment section, for Compute, select EC2. Select Managed image for Environment image. Select Ubuntu for Operating system. Select Standard for Runtime(s). For Service role, select New service role. For Role name, keep the generated name, "codebuild-<project-name>-service-role".
 
Under the Buildspec section, select Use a buildspec file. Then click on Create build project.
 
Screenshot 4
 
Hit Start build.
 
Once the build is completed, open the Phase details tab and verify that all phases show Succeeded.
 
Screenshot 5
 
To store the build output, go to Amazon S3 and click on Create bucket. Give the bucket a unique name, "<bucket-name>", then create it. The bucket starts out empty.
 
Screenshot 6
 
Go back to CodeBuild > Build projects > <project-name> and click Edit. In the Artifacts section, select Amazon S3 for Type. For Bucket name, select "<bucket-name>". For Name, enter "<project-name>". For Artifacts packaging, select None. Save the changes.
 
Screenshot 7
 
Run the build again (Start build or Retry build), then check in Phase details that UPLOAD_ARTIFACTS shows Succeeded.
 
Screenshot 8
 
Go to the S3 bucket, open the "<project-name>" folder and navigate to index.html. Select the file and click Open to view the webpage.
 
Screenshot 9

## CI/CD pipeline - CodeBuild stage

In AWS Management Console, go to CodeCommit, and select a repository to add the index.html file at. Click on Create file in Add file's drop down buttons. In Create a file, add content to it and name the file "index.html", and fill in the information for the Author name, Email address, Commit message - optional boxes as well. Hit Commit changes. 

In the Clone URL button, select Clone HTTPS and clone the repository to the instance and verify the files.

Screenshot 1 2026-12-12_22-02-50

Create a buildspec.yaml file. 
After creating the file, git add buildspec.yaml, git commit -m "(add comment)", then git push origin main.

Screenshot 2 & buildspec.yaml's contents 2026-12-12_22-20-10 (plus 13-13_13-08-08 if you want the cat output)

version: 0.2

phases:
  install:
    commands:
      - echo Installing NGINX - echo apt-get install NGINX
      - sudo apt-get update
      - sudo apt-get install nginx -y
  build:
    commands:
      - echo Build started on date`
      - cp index.html /var/www/html
  post_build:
    commands:
      - echo Configuring NGINX
artifacts:
  files:
    -/var/www/html/index.html

Verify the file.

Screenshot 3 2026-12-12_22-20-34

Go to CodeBuild, then go to Build projects and click on the Create project button. 

In Create build project, under Project configuration section, enter "<project-name>" for Project name. 

Under the Source section, for Source provider select AWS CodeCommit. For Repository, select the repository that was created earlier, "<repository-name>". For Reference type select Branch. For Branch, select main.

Under the Environment section, for Compute, select EC2. Select Managed image for Environment image. Select Ubuntu for Operating system. Select Standard for Runtime(s). For Service role, select New service role. For Role name, keep the generated name, "codebuild-<project-name>-service-role".

Under the Buildspec section, select Use a buildspec file. Then click on Create build project.

Screenshot 4 2026-12-12_22-29-26

Hit Start build.

Once the build is completed, open the Phase details tab and verify that all phases show Succeeded.

Screenshot 5 2026-12-13_13-10-18

To store the build output, go to Amazon S3 and click on Create bucket. Give the bucket a unique name, "<bucket-name>", then create it. The bucket starts out empty.

Screenshot 6 2026-12-13_13-24-03

Go back to CodeBuild > Build projects > <project-name> and click Edit. In the Artifacts section, select Amazon S3 for Type. For Bucket name, select "<bucket-name>". For Name, enter "<project-name>". For Artifacts packaging, select None. Save the changes.

Screenshot 7 2026-12-13_15-49-39

Run the build again (Start build or Retry build), then check in Phase details that UPLOAD_ARTIFACTS shows Succeeded.

Screenshot 8 2026-12-13_15-57-36

Go to the S3 bucket, open the "<project-name>" folder and navigate to index.html. Select the file and click Open to view the webpage.

Screenshot 9 2026-12-13_15-59-14

## CI/CD pipeline - CodeDeploy stage

Go to CodeBuild > Build projects > <project-name> and click Edit. In the Artifacts section, change Artifacts packaging to Zip and save, because CodeDeploy needs the files from S3 as one archive.

Go to CodeDeploy > Applications and click Create application. Enter "<application-name>" and select EC2/On-premises for Compute platform.

Screenshot 1 12-13_19-51-46

Go to IAM > Roles and create a service role for CodeDeploy. Select AWS service, choose CodeDeploy as the use case (this sets the trust policy), keep the AWSCodeDeployRole policy, and name it "<codedeploy-service-role>".

Launch an Ubuntu 24.04 EC2 instance (or restart an existing one) with the Name tag "<instance-name>". In its security group, allow inbound HTTP (port 80).

In the application, click Create deployment group. Name it "<deployment-group-name>", select "<codedeploy-service-role>", and choose In-place for Deployment type. Under Environment configuration, select Amazon EC2 instances with Key "Name" and Value "<instance-name>". For Deployment configuration, select CodeDeployDefault.AllAtOnce. Leave the load balancer disabled, then create the group.

Screenshot 2 12-13_20-16-38

Connect to the instance, create install.sh to install the CodeDeploy agent, then run it with "bash install.sh". Change REGION to match your region.

#!/bin/bash
# Install AWS CodeDeploy Agent 2.x on Ubuntu 24.04
set -e
REGION="us-west-1"
sudo apt-get update
sudo apt-get install wget -y
cd /home/ubuntu
wget -O install "https://aws-codedeploy-${REGION}.s3.${REGION}.amazonaws.com/latestv2/install"
chmod +x ./install
sudo ./install auto
sudo systemctl enable codedeploy-agent
sudo systemctl start codedeploy-agent
sudo systemctl status codedeploy-agent --no-pager
sudo /opt/codedeploy-agent/bin/codedeploy-agent --version

Screenshot 3 12-14_13-55-58

Verify that the agent shows "active (running)".

Screenshot 4 12-14_13-55-15

In the local repository, create appspec.yaml in the root folder. NOTE: If appspec.yaml isn't working, rename it to appspec.yml. AWS documentation requires the name appspec.yml for EC2 deployments. Keep the indentation exactly as shown.

version: 0.0
os: linux

files:
  - source: /
    destination: /var/www/html

hooks:
  AfterInstall:
    - location: install_nginx.sh
      timeout: 300
      runas: root
  ApplicationStart:
    - location: start_nginx.sh
      timeout: 300
      runas: root

Screenshot 5 12-14_19-24-24

Create install_nginx.sh in the same folder.

#!/bin/bash

sudo apt-get update && sudo apt-get install -y nginx

Screenshot 6 12-14_16-09-23

Create start_nginx.sh in the same folder.

#!/bin/bash

sudo systemctl start nginx
sudo systemctl enable nginx

Screenshot 7 12-14_16-28-47

Edit buildspec.yaml so that the artifacts section includes every file in the repository:

artifacts:
  files:
    - "**/*"

Screenshot 8 12-14_16-36-23

Use git add, git commit and git push origin main to upload the files, then check that they appear in CodeCommit.

Screenshot 9 12-14_16-53-19

Go to CodeBuild and start a new build. Verify that all phases succeed.

Screenshot 10 12-14_16-57-23

Go to IAM > Roles and create a role for the EC2 service. Attach AmazonEC2FullAccess, AmazonS3FullAccess and AWSCodeDeployFullAccess, and name it "<ec2-role-name>".

Screenshot 11 12-14_17-03-36

Go to EC2 > Instances, select the instance, then Actions > Security > Modify IAM role. Select "<ec2-role-name>" and save.

Screenshot 12 12-14_17-08-15

On the instance, restart the agent so it picks up the new role: sudo systemctl restart codedeploy-agent

In the deployment group, click Create deployment. For Revision type, select Amazon S3, enter "s3://<bucket-name>/<project-name>" as the Revision location, and select .zip as the file type. Create the deployment and wait for Succeeded. If it fails, check the error in the lifecycle events, fix it, and retry the deployment.

Screenshot 13 12-14_19-29-28

Open http://<instance-public-ip> in a browser to view the webpage.

Screenshot 14 12-14_21-36-34

## CI/CD pipeline - part 4
 
This last part uses AWS CodePipeline to connect the CodeCommit, CodeBuild and CodeDeploy stages, so that a change pushed to the repository is built and deployed automatically.
 
Go to CodePipeline > Pipelines and click Create pipeline. If asked for a category, choose Build custom pipeline. Enter "<pipeline-name>" for Pipeline name, keep New service role, and leave the other settings at their defaults.
 
In the Source stage, select AWS CodeCommit, then select "<repository-name>" and the main branch. Keep the default change detection so that the pipeline starts automatically when the code changes.
 
In the Build stage, select AWS CodeBuild as the build provider and "<project-name>" as the project. If a Test stage is offered, skip it.
 
In the Deploy stage, select AWS CodeDeploy, then select "<application-name>" and "<deployment-group-name>".
 
Review the details and click Create pipeline. Wait until the Source, Build and Deploy stages all show Succeeded.
 
Screenshot 1 12-15_11-32-20 (pipeline created)
 
Open http://<instance-public-ip> in a browser to check the webpage.
 
Screenshot 2 12-15_11-46-41 (original webpage)
 
To test the pipeline, edit index.html in the local repository (for example, change the heading), then run:
 
git add index.html
git commit -m "changes to index.html"
git push origin main
 
Screenshot 3 12-15_13-00-00 (git push)
 
Go back to the pipeline. It starts on its own with the new commit. Wait until all three stages succeed.
 
Screenshot 4 12-15_13-00-16 (pipeline rerun)
 
Refresh the webpage to confirm that the change has been deployed.
 
Screenshot 5 12-15_13-01-21 (updated webpage)
