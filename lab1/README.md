# Lab 1 - AWS CLI Scripts

These four scripts create and delete test resources in AWS.
Run them from the root of the repo on the workstation.

## create-security-group.sh

This script gets the public IP of the workstation.
It creates a security group named acs730-week1-sg.
Then it adds one inbound rule: SSH (port 22) only from my IP with /32.
This follows least privilege. SSH is not open to the world.

## create-instance.sh

This script finds the latest Amazon Linux 2023 AMI from SSM Parameter Store.
It launches one t3.micro instance with LabInstanceProfile.
It adds the tag Name=acs730-week1, so the delete script can find it later.
It prints the new instance ID.

## delete-instance.sh

This script looks for instances with the tag Name=acs730-week1.
It only looks at instances that are pending, running, or stopped.
If it finds them, it terminates them.
If it finds nothing, it prints "Nothing to delete."
So it is safe to run twice.

## delete-security-group.sh

This script deletes the security group acs730-week1-sg by its name.
Run it after the instance is terminated.

## How to run

    chmod +x lab1/scripts/*.sh
    ./lab1/scripts/create-security-group.sh
    ./lab1/scripts/create-instance.sh

## Clean up

    ./lab1/scripts/delete-instance.sh
    ./lab1/scripts/delete-security-group.sh
