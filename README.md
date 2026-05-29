# AWS Certified Solutions Architect - Professional (SAP-C02) Free Sample Questions

Prepare for the **AWS Certified Solutions Architect - Professional** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/aws/aws-certified-solutions-architect-professional/).*

## Sample Questions

### Question 1

A company operates an on-premises software-as-a-service (SaaS) solution that ingests several files daily. The company provides multiple public SFTP endpoints to its customers to facilitate the file transfers. The customers add the SFTP endpoint IP addresses to their firewall allow list for outbound traffic. Changes to the
SFTP endpoint IP addresses are not permitted.
The company wants to migrate the SaaS solution to AWS and decrease the operational overhead of the file transfer service.
Which solution meets these requirements?

- A) Register the customer-owned block of IP addresses in the company's AWS account. Create Elastic IP addresses from the address pool and assign them to an AWS Transfer for SFTP endpoint. Use AWS Transfer to store the files in Amazon S3
- B) Add a subnet containing the customer-owned block of IP addresses to a VPC. Create Elastic IP addresses from the address pool and assign them to an Application Load Balancer (ALB). Launch EC2 instances hosting FTP services in an Auto Scaling group behind the ALB. Store the files in attached Amazon Elastic Block Store (Amazon EBS) volumes
- C) Register the customer-owned block of IP addresses with Amazon Route 53. Create alias records in Route 53 that point to a Network Load Balancer (NLB). Launch EC2 instances hosting FTP services in an Auto Scaling group behind the NLB. Store the files in Amazon S3
- D) Register the customer-owned block of IP addresses in the company's AWS account. Create Elastic IP addresses from the address pool and assign them to an Amazon S3 VPC endpoint. Enable SFTP support on the S3 bucket

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Register the customer-owned block of IP addresses in the company's AWS account. Create Elastic IP addresses from the address pool and assign them to an AWS Transfer for SFTP endpoint. Use AWS Transfer to store the files in Amazon S3**
</details>

---

### Question 2

A travel company built a web application that uses Amazon Simple Email Service (Amazon SES) to send email notifications to users. The company needs to enable logging to help troubleshoot email delivery issues. The company also needs the ability to do searches that are based on recipient, subject, and time sent.
Which combination of steps should a solutions architect take to meet these requirements? (Choose two.)

- A) Create an Amazon SES configuration set with Amazon Kinesis Data Firehose as the destination. Choose to send logs to an Amazon S3 bucket
- B) Enable AWS CloudTrail logging. Specify an Amazon S3 bucket as the destination for the logs
- C) Use Amazon Athena to query the logs in the Amazon S3 bucket for recipient, subject, and time sent
- D) Create an Amazon CloudWatch log group. Configure Amazon SES to send logs to the log group
- E) Use Amazon Athena to query the logs in Amazon CloudWatch for recipient, subject, and time sent

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create an Amazon SES configuration set with Amazon Kinesis Data Firehose as the destination. Choose to send logs to an Amazon S3 bucket**
</details>

---

### Question 3

An enterprise runs 103 line-of-business applications on virtual machines in an on-premises data center. Many of the applications are simple PHP, Java, or Ruby web applications, are no longer actively developed, and serve little traffic.
Which approach should be used to migrate these applications to AWS with the LOWEST infrastructure costs?

- A) Deploy the applications to single-instance AWS Elastic Beanstalk environments without a load balancer
- B) Use AWS SMS to create AMIs for each virtual machine and run them in Amazon EC2
- C) Convert each application to a Docker image and deploy to a small Amazon ECS cluster behind an Application Load Balancer
- D) Use VM Import/Export to create AMIs for each virtual machine and run them in single-instance AWS Elastic Beanstalk environments by configuring a custom image

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Convert each application to a Docker image and deploy to a small Amazon ECS cluster behind an Application Load Balancer**
</details>

---

### Question 4

Identify a true statement about using an IAM role to grant permissions to applications running on Amazon EC2 instances.

- A) When AWS credentials are rotated; developers have to update only the root Amazon EC2 instance that uses their credentials
- B) When AWS credentials are rotated, developers have to update only the Amazon EC2 instance on which the password policy was applied and which uses their credentials
- C) When AWS credentials are rotated, you don't have to manage credentials and you don't have to worry about long-term security risks
- D) When AWS credentials are rotated, you must manage credentials and you should consider precautions for long-term security risks

<details>
<summary>Click to reveal answer</summary>

**Answer: C) When AWS credentials are rotated, you don't have to manage credentials and you don't have to worry about long-term security risks**
</details>

---

### Question 5

A company is building a sensor data collection pipeline in which thousands of sensors write data to an Amazon Simple Queue Service (Amazon SQS) queue every minute. The queue is processed by an AWS Lambda function that extracts a standard set of metrics from the sensor data. The company wants to send the data to Amazon CloudWatch. The solution should allow for viewing individual and aggregate sensor metrics and interactively querying the sensor log data using
CloudWatch Logs Insights.
What is the MOST cost-effective solution that meets these requirements?

- A) Write the processed data to CloudWatch Logs in the CloudWatch embedded metric format
- B) Write the processed data to CloudWatch Logs. Then write the data to CloudWatch by using the PutMetricData API call
- C) Write the processed data to CloudWatch Logs in a structured format. Create a CloudWatch metric filter to parse the logs and publish the metrics to CloudWatch with dimensions to uniquely identify a sensor
- D) Configure the CloudWatch Logs agent for AWS Lambda. Output the metrics for each sensor in statsd format with tags to uniquely identify a sensor. Write the processed data to CloudWatch Logs

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Write the processed data to CloudWatch Logs in the CloudWatch embedded metric format**
</details>

---

### Question 6

A company is creating a REST API to share information with six of its partners based in the United States. The company has created an Amazon API Gateway
Regional endpoint. Each of the six partners will access the API once per day to post daily sales figures.
After initial deployment, the company observes 1,000 requests per second originating from 500 different IP addresses around the world. The company believes this traffic is originating from a botnet and wants to secure its API while minimizing cost.
Which approach should the company take to secure its API?

- A) Create an Amazon CloudFront distribution with the API as the origin. Create an AWS WAF web ACL with a rule to block clients that submit more than five requests per day. Associate the web ACL with the CloudFront distribution. Configure CloudFront with an origin access identity (OAI) and associate it with the distribution. Configure API Gateway to ensure only the OAI can run the POST method
- B) Create an Amazon CloudFront distribution with the API as the origin. Create an AWS WAF web ACL with a rule to block clients that submit more than five requests per day. Associate the web ACL with the CloudFront distribution. Add a custom header to the CloudFront distribution populated with an API key. Configure the API to require an API key on the POST method
- C) Create an AWS WAF web ACL with a rule to allow access to the IP addresses used by the six partners. Associate the web ACL with the API. Create a resource policy with a request limit and associate it with the API. Configure the API to require an API key on the POST method
- D) Create an AWS WAF web ACL with a rule to allow access to the IP addresses used by the six partners. Associate the web ACL with the API. Create a usage plan with a request limit and associate it with the API. Create an API key and add it to the usage plan

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Create an AWS WAF web ACL with a rule to allow access to the IP addresses used by the six partners. Associate the web ACL with the API. Create a usage plan with a request limit and associate it with the API. Create an API key and add it to the usage plan**
</details>

---

### Question 7

True or False: "In the context of Amazon ElastiCache, from the application's point of view, connecting to the cluster configuration endpoint is no different than connecting directly to an individual cache node."

- A) True, from the application's point of view, connecting to the cluster configuration endpoint is no different than connecting directly to an individual cache node since, each has a unique node identifier
- B) True, from the application's point of view, connecting to the cluster configuration endpoint is no different than connecting directly to an individual cache node
- C) False, you can connect to a cache node, but not to a cluster configuration endpoint
- D) False, you can connect to a cluster configuration endpoint, but not to a cache node

<details>
<summary>Click to reveal answer</summary>

**Answer: B) True, from the application's point of view, connecting to the cluster configuration endpoint is no different than connecting directly to an individual cache node**
</details>

---

### Question 8

A company is running an application on several Amazon EC2 instances in an Auto Scaling group behind an Application Load Balancer. The load on the application varies throughout the day, and EC2 instances are scaled in and out on a regular basis. Log files from the EC2 instances are copied to a central
Amazon S3 bucket every 15 minutes. The security team discovers that log files are missing from some of the terminated EC2 instances.
Which set of actions will ensure that log files are copied to the central S3 bucket from the terminated EC2 instances?

- A) Create a script to copy log files to Amazon S3, and store the script in a file on the EC2 instance. Create an Auto Scaling lifecycle hook and an Amazon EventBridge (Amazon CloudWatch Events) rule to detect lifecycle events from the Auto Scaling group. Invoke an AWS Lambda function on the autoscaling:EC2_INSTANCE_TERMINATING transition to send ABANDON to the Auto Scaling group to prevent termination, run the script to copy the log files, and terminate the instance using the AWS SDK
- B) Create an AWS Systems Manager document with a script to copy log files to Amazon S3. Create an Auto Scaling lifecycle hook and an Amazon EventBridge (Amazon CloudWatch Events) rule to detect lifecycle events from the Auto Scaling group. Invoke an AWS Lambda function on the autoscaling:EC2_INSTANCE_TERMINATING transition to call the AWS Systems Manager API SendCommand operation to run the document to copy the log files and send CONTINUE to the Auto Scaling group to terminate the instance
- C) Change the log delivery rate to every 5 minutes. Create a script to copy log files to Amazon S3, and add the script to EC2 instance user data. Create an Amazon EventBridge (Amazon CloudWatch Events) rule to detect EC2 instance termination. Invoke an AWS Lambda function from the EventBridge (CloudWatch Events) rule that uses the AWS CLI to run the user-data script to copy the log files and terminate the instance
- D) Create an AWS Systems Manager document with a script to copy log files to Amazon S3. Create an Auto Scaling lifecycle hook that publishes a message to an Amazon Simple Notification Service (Amazon SNS) topic. From the SNS notification, call the AWS Systems Manager API SendCommand operation to run the document to copy the log files and send ABANDON to the Auto Scaling group to terminate the instance

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Create an AWS Systems Manager document with a script to copy log files to Amazon S3. Create an Auto Scaling lifecycle hook and an Amazon EventBridge (Amazon CloudWatch Events) rule to detect lifecycle events from the Auto Scaling group. Invoke an AWS Lambda function on the autoscaling:EC2_INSTANCE_TERMINATING transition to call the AWS Systems Manager API SendCommand operation to run the document to copy the log files and send CONTINUE to the Auto Scaling group to terminate the instance**
</details>

---

### Question 9

A company has a VPC with two domain controllers running Active Directory in the default configuration. The VPC DHCP options set is configured to use the IP addresses of the two domain controllers. There is a VPC interface endpoint defined; but instances within the VPC are not able to resolve the private endpoint addresses.
Which strategies would resolve this issue? (Choose two.)

- A) Define an outbound Amazon Route 53 Resolver. Set a conditional forward rule for the Active Directory domain to the Active Directory servers. Update the VPC DHCP options set to AmazonProvidedDNS
- B) Update the DNS service on the Active Directory servers to forward all non-authoritative queries to the VPC Resolver
- C) Define an inbound Amazon Route 53 Resolver. Set a conditional forward rule for the Active Directory domain to the Active Directory servers. Update the VPC DHCP options set to AmazonProvidedDNS
- D) Update the DNS service on the client instances to split DNS queries between the Active Directory servers and the VPC Resolver
- E) Update the DNS service on the Active Directory servers to forward all queries to the VPC Resolver

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Define an outbound Amazon Route 53 Resolver. Set a conditional forward rule for the Active Directory domain to the Active Directory servers. Update the VPC DHCP options set to AmazonProvidedDNS and B) Update the DNS service on the Active Directory servers to forward all non-authoritative queries to the VPC Resolver**
</details>

---

### Question 10

An organization is setting up an application on AWS to have both High Availability (HA) and Disaster Recovery (DR). The organization wants to have both
Recovery point objective (RPO) and Recovery time objective (RTO) of 10 minutes.
Which of the below mentioned service configurations does not help the organization achieve the said RPO and RTO?

- A) Take a snapshot of the data every 10 minutes and copy it to the other region
- B) Use an elastic IP to assign to a running instance and use Route 53 to map the user's domain with that IP
- C) Create ELB with multi-region routing to allow automated failover when required
- D) Use an AMI copy to keep the AMI available in other regions

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Create ELB with multi-region routing to allow automated failover when required**
</details>

---

### Question 11

An organization is setting up a multi-site solution where the application runs on premise as well as on AWS to achieve the minimum recovery time objective(RTO).
Which of the below mentioned configurations will not meet the requirements of the multi-site solution scenario?

- A) Configure data replication based on RTO
- B) Keep an application running on premise as well as in AWS with full capacity
- C) Setup a single DB instance which will be accessed by both sites
- D) Setup a weighted DNS service like Route 53 to route traffic across sites

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Setup a single DB instance which will be accessed by both sites**
</details>

---

### Question 12

A company is running an application in the AWS Cloud. The company's security team must approve the creation of all new IAM users. When a new IAM user is created, all access for the user must be removed automatically. The security team must then receive a notification to approve the user. The company has a multi-
Region AWS CloudTrail trail in the AWS account.
Which combination of steps will meet these requirements? (Choose three.)

- A) Create an Amazon EventBridge (Amazon CloudWatch Events) rule. Define a pattern with the detail-type value set to AWS API Call via CloudTrail and an eventName of CreateUser
- B) Configure CloudTrail to send a notification for the CreateUser event to an Amazon Simple Notification Service (Amazon SNS) topic
- C) Invoke a container that runs in Amazon Elastic Container Service (Amazon ECS) with AWS Fargate technology to remove access
- D) Invoke an AWS Step Functions state machine to remove access
- E) Use Amazon Simple Notification Service (Amazon SNS) to notify the security team
- F) Use Amazon Pinpoint to notify the security team

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create an Amazon EventBridge (Amazon CloudWatch Events) rule. Define a pattern with the detail-type value set to AWS API Call via CloudTrail and an eventName of CreateUser and D) Invoke an AWS Step Functions state machine to remove access and E) Use Amazon Simple Notification Service (Amazon SNS) to notify the security team**
</details>

---

### Question 13

You would like to create a mirror image of your production environment in another region for disaster recovery purposes.
Which of the following AWS resources do not need to be recreated in the second region? (Choose two.)

- A) Route 53 Record Sets
- B) IAM Roles
- C) Elastic IP Addresses (EIP)
- D) EC2 Key Pairs
- E) Launch configurations
- F) Security Groups

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Route 53 Record Sets and B) IAM Roles**
</details>

---

### Question 14

You have been asked to set up a public website on AWS with the following criteria:
You want the database and the application server running on an Amazon VPC. You want the database to be able to connect to the Internet so that it can be automatically updated to the correct patch level.
You do not want to receive any incoming traffic from the Internet to the database.
Which solutions would be the best to satisfy all the above requirements for your planned public website on AWS? (Choose two.)

- A) Set up both the public website and the database on a public subnet and block all incoming requests from the Internet with a Network Access Control List (NACL)
- B) Set up both the public website and the database on a public subnet, and block all incoming requests from the Internet with a security group which only allows access from the IP of the public website
- C) Set up the public website on a public subnet and set up the database in a private subnet which connects to the Internet via a NAT instance
- D) Set up both the public website and the database on a private subnet and block all incoming requests from the Internet with a Network Access Control List (NACL). Set up a Security group between the public website and the database which only allows access via port 80

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Set up the public website on a public subnet and set up the database in a private subnet which connects to the Internet via a NAT instance**
</details>

---

### Question 15

A company deploys a new web application. As part of the setup, the company configures AWS WAF to log to Amazon S3 through Amazon Kinesis Data Firehose.
The company develops an Amazon Athena query that runs once daily to return AWS WAF log data from the previous 24 hours. The volume of daily logs is constant. However, over time, the same query is taking more time to run.
A solutions architect needs to design a solution to prevent the query time from continuing to increase. The solution must minimize operational overhead.
Which solution will meet these requirements?

- A) Create an AWS Lambda function that consolidates each days AWS WAF logs into one log file
- B) Reduce the amount of data scanned by configuring AWS WAF to send logs to a different S3 bucket each day
- C) Update the Kinesis Data Firehose configuration to partition the data in Amazon S3 by date and time. Create external tables for Amazon Redshift. Configure Amazon Redshift Spectrum to query the data source
- D) Modify the Kinesis Data Firehose configuration and Athena table definition to partition the data by date and time. Change the Athena query to view the relevant partitions

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Modify the Kinesis Data Firehose configuration and Athena table definition to partition the data by date and time. Change the Athena query to view the relevant partitions**
</details>

---

### Question 16

A medical company is running a REST API on a set of Amazon EC2 instances. The EC2 instances run in an Auto Scaling group behind an Application Load
Balancer (ALB). The ALB runs in three public subnets, and the EC2 instances run in three private subnets. The company has deployed an Amazon CloudFront distribution that has the ALB as the only origin.
Which solution should a solutions architect recommend to enhance the origin security?

- A) Store a random string in AWS Secrets Manager. Create an AWS Lambda function for automatic secret rotation. Configure CloudFront to inject the random string as a custom HTTP header for the origin request. Create an AWS WAF web ACL rule with a string match rule for the custom header. Associate the web ACL with the ALB
- B) Create an AWS WAF web ACL rule with an IP match condition of the CloudFront service IP address ranges. Associate the web ACL with the ALB. Move the ALB into the three private subnets
- C) Store a random string in AWS Systems Manager Parameter Store. Configure Parameter Store automatic rotation for the string. Configure CloudFront to inject the random string as a custom HTTP header for the origin request. Inspect the value of the custom HTTP header, and block access in the ALB
- D) Configure AWS Shield Advanced. Create a security group policy to allow connections from CloudFront service IP address ranges. Add the policy to AWS Shield Advanced, and attach the policy to the ALB

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Store a random string in AWS Secrets Manager. Create an AWS Lambda function for automatic secret rotation. Configure CloudFront to inject the random string as a custom HTTP header for the origin request. Create an AWS WAF web ACL rule with a string match rule for the custom header. Associate the web ACL with the ALB**
</details>

---

### Question 17

A company wants to migrate an application to Amazon EC2 from VMware Infrastructure that runs in an on-premises data center. A solutions architect must preserve the software and configuration settings during the migration.
What should the solutions architect do to meet these requirements?

- A) Configure the AWS DataSync agent to start replicating the data store to Amazon FSx for Windows File Server. Use the SMB share to host the VMware data store. Use VM Import/Export to move the VMs to Amazon EC2
- B) Use the VMware vSphere client to export the application as an image in Open Virtualization Format (OVF) format. Create an Amazon S3 bucket to store the image in the destination AWS Region. Create and apply an IAM role for VM Import. Use the AWS CLI to run the EC2 import command
- C) Configure AWS Storage Gateway for files service to export a Common Internet File System (CIFS) share. Create a backup copy to the shared folder. Sign in to the AWS Management Console and create an AMI from the backup copy. Launch an EC2 instance that is based on the AMI
- D) Create a managed-instance activation for a hybrid environment in AWS Systems Manager. Download and install Systems Manager Agent on the on-premises VM. Register the VM with Systems Manager to be a managed instance. Use AWS Backup to create a snapshot of the VM and create an AMI. Launch an EC2 instance that is based on the AMI

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Use the VMware vSphere client to export the application as an image in Open Virtualization Format (OVF) format. Create an Amazon S3 bucket to store the image in the destination AWS Region. Create and apply an IAM role for VM Import. Use the AWS CLI to run the EC2 import command**
</details>

---

### Question 18

When configuring your customer gateway to connect to your VPC, the________Association is established first between the virtual private gateway and customer gateway using the Pre-Shared Key as the authenticator.

- A) IPsec
- B) BGP
- C) IKE Security
- D) Tunnel

<details>
<summary>Click to reveal answer</summary>

**Answer: C) IKE Security**
</details>

---

### Question 19

A customer has a 10 GB AWS Direct Connect connection to an AWS region where they have a web application hosted on Amazon Elastic Computer Cloud (EC2).
The application has dependencies on an on-premises mainframe database that uses a BASE (Basic Available, Soft state, Eventual consistency) rather than an
ACID (Atomicity, Consistency, Isolation, Durability) consistency model. The application is exhibiting undesirable behavior because the database is not able to handle the volume of writes.
How can you reduce the load on your on-premises database resources in the most cost-effective way?

- A) Use an Amazon Elastic Map Reduce (EMR) S3DistCp as a synchronization mechanism between the on-premises database and a Hadoop cluster on AWS
- B) Modify the application to write to an Amazon SQS queue and develop a worker process to flush the queue to the on-premises database
- C) Modify the application to use DynamoDB to feed an EMR cluster which uses a map function to write to the on-premises database
- D) Provision an RDS read-replica database on AWS to handle the writes and synchronize the two databases using Data Pipeline

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Modify the application to write to an Amazon SQS queue and develop a worker process to flush the queue to the on-premises database**
</details>

---

### Question 20

Company B is launching a new game app for mobile devices. Users will log into the game using their existing social media account to streamline data capture.
Company B would like to directly save player data and scoring information from the mobile app to a DynamoDS table named Score Data When a user saves their game the progress data will be stored to the Game state S3 bucket.
What is the best approach for storing data to DynamoDB and S3?

- A) Use an EC2 Instance that is launched with an EC2 role providing access to the Score Data DynamoDB table and the GameState S3 bucket that communicates with the mobile app via web services
- B) Use temporary security credentials that assume a role providing access to the Score Data DynamoDB table and the Game State S3 bucket using web identity federation
- C) Use Login with Amazon allowing users to sign in with an Amazon account providing the mobile app with access to the Score Data DynamoDB table and the Game State S3 bucket
- D) Use an IAM user with access credentials assigned a role providing access to the Score Data DynamoDB table and the Game State S3 bucket for distribution with the mobile app

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Use temporary security credentials that assume a role providing access to the Score Data DynamoDB table and the Game State S3 bucket using web identity federation**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch SAP-C02 Practice Simulator**](https://mockingowl.com/exams/aws/aws-certified-solutions-architect-professional/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full SAP-C02 Exam**](https://mockingowl.com/exams/aws/aws-certified-solutions-architect-professional/)

---

*SAP-C02 practice test, AWS Solutions Architect Professional, SAP-C02 study guide, AWS Professional exam cost, SAP-C02 passing score, AWS architect certification path*
