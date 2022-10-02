This page lists every quota that is currently supported by awslimitchecker.
For each quota, we will specify in the corresponding column whether the quota information is retrieve from service quotas or directly from the Service's API.
If the information is available in the Service API, the information will take precedence/override over the one retrieved from service quotas.


# Acm (AWS Certificate Manager)

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| ACM certificates |X| |


For more information about the quotas (and the ones that could be added), please go to [AWS Certificate Manager endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/acm.html#limits_acm)

# Autoscaling

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Auto Scaling groups per region |  |X|
| Launch configurations per region |  |X|

For more information about the quotas (and the ones that could be added), please go to [Amazon EC2 Auto Scaling endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/as.html#limits_autoscaling)


# Cloudformation

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Stack count |X| |


For more information about the quotas (and the ones that could be added), please go to [AWS CloudFormation endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cfn.html#limits_cloudformation)

# DynamoDB

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Maximum number of tables| X | |

For more information about the quotas (and the ones that could be added), please go to [Amazon DynamoDB endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ddb.html#limits_dynamodb)


# EBS

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Snapshots per Region |X| |
| IOPS for Provisioned IOPS SSD (io1) volumes |X| |
| Storage for Provisioned IOPS SSD (io1) volumes, in TiB |X| |
| IOPS for Provisioned IOPS SSD (io2) volumes |X| |
| Storage for Provisioned IOPS SSD (io2) volumes, in TiB |X| |
| Storage for Cold HDD (sc1) volumes, in TiB |X| |
| Storage for General Purpose SSD (gp2) volumes, in TiB |X| |
| Storage for General Purpose SSD (gp3) volumes, in TiB |X| |
| Storage for Magnetic (standard) volumes, in TiB |X| |
| Storage for Throughput Optimized HDD (st1) volumes, in TiB |X| |

For more information about the quotas (and the ones that could be added), please go to [Amazon Elastic Block Store endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ebs-service.html#limits_ebs)


# EKS

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Clusters | X | |
| Managed node groups per cluster | X | |

For more information about the quotas (and the ones that could be added), please go to [Amazon Elastic Kubernetes Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html#limits_eks)

# ElastiCache

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Nodes per Region | X | |


For more information about the quotas (and the ones that could be added), please go to [Amazon ElastiCache endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elasticache-service.html#limits_elasticache)

# Elastic Load Balancing

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Classic Load Balancers per Region | | X |
| Application Load Balancers per Region | | X |
| Network Load Balancers per Region | | X |


For more information about the quotas (and the ones that could be added), please go to [Elastic Load Balancing endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elb.html#limits_elastic_load_balancer)

# IAM

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Roles per Account | | X |
| Users per Account | | X |
| Groups per Account | | X |
| Instance profiles per Account | | X |
| Policies per Account | | X |
| Server Certificates per Account | | X |

For more information about the quotas (and the ones that could be added), please go to [IAM and AWS STS quotas, name requirements, and character limits](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html#reference_iam-quotas-entities)

# Kinesis

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Shards per Region | X | |
| On-demand Data Streams per account | | X |

For more information about the quotas (and the ones that could be added), please go to [Amazon Kinesis Data Streams endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ak.html#limits-aks)


# RDS

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| DB instances | | X |
| DB clusters | | X |
| Reserved DB instances | | X |

For more information about the quotas (and the ones that could be added), please go to [Amazon Relational Database Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/rds-service.html#limits_rds)

# S3

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Buckets | X | |

For more information about the quotas (and the ones that could be added), please go to [Amazon Simple Storage Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3.html#limits_s3)

# SNS

| Quota Name   | Service Quotas   |  API  |
| :----------- | :--------------: | :---: |
| Topics per Account | X | |
| Pending Subscriptions per Account | X | |

For more information about the quotas (and the ones that could be added), please go to [Amazon Simple Notification Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sns.html#limits_sns)
