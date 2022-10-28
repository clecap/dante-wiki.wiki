== Have a VPC ==
List vpcs:
  aws ec2 describe-vpcs

List subnets:
  aws ec2 describe-subnets

== Security group with open network access ==
We need a security group which grants access to the respective ports.

=== Make a security group ===
  aws ec2 create-security-group  \
    --group-name my-test-group   \
    --description "Group for clecap/continuous-deployment-test" \
    --query 'GroupId'

=== Configure a security group ===
Below plug in the groupid obtained from above.
  aws ec2 authorize-security-group-ingress \
  --group-id sg-0a3df387139cf257d \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

=== Convenience ===
Delete security group (works only if it is not used in a network interface)
  aws ec2 delete-security-group --group-name my-test-group 

List security groups: Works best in console, EC2 -> Security groups in the correct region.


== Repository ==
Create a repository:
  aws ecr create-repository --repository-name my-test-repo


= Procedure =

== Task Definitions ==
* Write a task definition: See samples: task?.json
 ./registerTaskDefinition.sh TASK_NAME

  ./listTaskDefinitions.sh

== Create Cluster ==
  ./createCluster.sh

  ./createService.sh ARN-OF-TASK-DEFINITION

  ./listServices.sh
  ./listTasks.sh

Get detailed description of tasks (using the arn from list tasks)
  aws ecs describe-tasks --task "arn:aws:ecs:eu-central-1:499754002549:task/my-test-cluster/e1499a0d3d944bc09d87915ab985414d" --cluster my-test-cluster

From there het the value of the property networkInterfaceId.
  aws ec2 describe-network-interfaces --network-interface-ids eni-02de9fcafd6d0625d

== Status ==





