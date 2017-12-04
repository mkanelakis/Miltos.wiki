		Storage:


EBS    Elastic Bloc Store Allow to create individual storage volume and attach them to EC2 Instances. Reserved for root devices. Provisioned IOPS SSDs can provision up to 20000 IOPS per volume
S3 RRS Reduced Redundancy Storage For large increases, noncritical, reproducible data at lower levels of redundancy from other S3 Storages, minimum costs, it does not matter if some objects are lost.
Amazon Glacier is data archiving means that although you can store your data at an extremely low cost (even in comparison to Amazon S3), you cannot retrieve your data immediately when you want it. Data stored in Amazon Glacier takes several hours to retrieve, which is why it's ideal for archiving
Amazon Elastic File System (EFS) could be used to replace your NAS file server. Amazon EFS is a file storage service for Amazon EC2 instances with a simple interface that allows you to create and configure file systems. It also grows and shrinks your storage automatically as you add and remove files, so you are always using exactly the amount of storage you need.

AWS Storage Gateway    provide Integration of on-premises IT environments with Cloud Storage.
 












DBs:
 
RDS Relational Database Service offers you the ability to run your relational databases in the cloud (Your Databases) 
DynamoDB is a great solution for a database that must be highly performant but does not require complex operations on the data to make use of it
  












Network:
 

Amazon VPC     Virtual Private Cloud lets you provision a private, isolated section of the AWS cloud where you can launch AWS resources in a virtual network. It have:

1)	Public Subnet
2)	Private Subnet
And protected by
1)	Stateful firewalls are called security groups on AWS
2)	Stateless firewalls are called network Access Control Lists (ACL)

CIDR is 10.0.0.0/16
Internet Gateway to Communicate Internet to VPC 
Instances have public IP or Elastic IP to Have Access to Internet from Public Subnet
NACLs And Security Groups Allow Traffic to flow to and from instance
NAT Instance (On Public Subnet with Public IP):  Network Address Translation Service
NAT Gateway   (Instance on Private Network NAT Gateway on Public Network) Called Egress-only 
Bastion Server act as a “jump box” that you can user to securely access resources in your private subnet from the internet.
ENI (Elastic Network Interface)    on Eth1 Network Card can be moved between instances (Detach from failure instance and attach ENI to new instance). Eth0 cannot be moved.
Internet Gateway to one-way access to Internet resources
Incoming traffic initiated from the Internet will be blocked
VPC Peering connect two VPC 
AWS Hardware VPN to connect VPC with Customer Gateway with High Availability
VPC endpoint    enables you to create a private connection between your VPC and another AWS service without requiring access over the Internet, through a NAT device, a VPN connection, or AWS Direct Connect


AWS Lambda     lets you run code without provisioning or managing servers

 



Logs:
VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC
CloudWatch Logs has published flow logs data to be accessed by third-party tools for storage and analysis.
AWS Direct Connect provides you with a private network connection between AlimitWS and you data center
VGW to connect VPC with multiple Customer Gateways
RTO Recovery Time Objective (How Quickly System to Recover) or as long as it takes to bring up infrastructure and restore system from backup
RPO Recovery Point Objective (How Data Afford To Lose) or time since last backup
MTTR Mean Time To Recovery 
ELB Elastic Load Balancing distribute incoming application traffic across multiple EC2 instances


DNS
Route53 Authoritative DNS Service
LBR Routing your customers to the AWS endpoint that provides the fastest experience based on actual performance measurements of the different AWS regions where your application is running.

Infrastructure as Code Services on AWS
The most common ways to deploy infrastructure automatically: 
Amazon CloudFormation provide a templated resource creation for Amazon Web Services
AWS CloudFormation allow you to launch, configure and connect AWS Resources with JavaScript Object Notation (JSON) and YAML formatted templates
•	Treat it as code and manage it using your choice of version control 
•	Stack is a collection of resources created by AWS CloudfFormation
•	Template created by using CloudFormation Designer tool, available in the AWS Management Console
•	Template created traditional by using a code editor that supports JSON syntax, such as Atom or Sublime or by a third party WYSIWYG editor, such as VisualOps

AWS Elastic Beanstalk is an automated deployment and scaling service for web Applications. Elastic Beanstalk is an easy-to-use application service for building web applications with a popular container: Java, PHP, Node.js, Python, Ruby, and Docker. If you want to upload your code and don’t need to customize your environment, Elastic Beanstalk may be a good choice for you
AWS OPSWorks is a configuration management service that helps you to configure and operate applications of all shapes and sizes using Chef 
Amazon EC2 
•	Run Command helps you to administer your instances (no matter how many you have) in a manner that is both easy and secure
•	Systems Manager is a management service that helps you automatically collect software inventory, apply OS patches, create system images, and configure Windows and Linux operating systems

•	3rd Party Automation Options launch and run any automation solution on Amazon EC2 including Chef, Puppet, Ansible and Salt.

•	AWS CloudFormation   enables the template creation of AWS resources and provisions them 

•	Amazon ElastiCache  can be used to significantly improve latency and throughput for many read-heavy application workloads or compute-intensive workloads by allowing you to store the objects that are often read in cache
















Architecture

 SOA Service-Oriented Architecture approach in which application components provide services to other components via a communication protocol.
•	Microservices are small independent processes within an SOA which is focused on doing small tasks which communicate to each other using language-agnostic APIs 
•	Business Domain can be divided into Contexts or Blocks
•	Contexts are made up Microservices. Each Content has its own functions, objects and languages.

SQS Amazon Simple Queue Service is a fully managed message queueing service. Transmit any volume of messages at any level of throughput without losing messages or requiring other services to be always available.

SNS Amazon Simple Notification service enables you to set up , operate and send notification to subscribing services other applications (from the cloud to mail , phone)
•	When using Amazon SNS, you (as the owner) create a topic and control access to it by defining policies that determine which publishers and subscribers can communicate with the topic
•	When you create a topic on Amazon SNS an ARN (Amazon Resource Name) is created


API Gateway allows you to crate APIs that act as “front doors” for your applications to access data, business logic or functionality from your back-end services.

CloudFront offers cashing. It is a content delivery web service. It integrates with other web services to give developers and business an easy way to distribute content to end users with low latency, high data transfer speeds and no minimum usage commitments.
•	CloudFront Distribution tells CloudFront where your objects is (It is created when you setup CloudFront). We have two distribution types :
I.	Web distribution: To access your web content in any combination of up to 10 Amazon S3 buckets and custom origins.
II.	RTMP distribution: The origin for a RTMP distribution is always an Amazon S3 bucket.

Edge locations are geographical sites where CloudFront caches copies of your objects. When an end user requests one of your objects, CloudFront decides which edge location is best able to serve the request. If that edge location doesn't have the object, CloudFront gets a copy from the origin server, serves it to the end user, and stores it in the cache at that edge location.

AMI Amazon Machine Instance provides the information required to launch an instance, which is a virtual server in the cloud. You specify an AMI when you launch an instance, and you can launch as many instances from the AMI as you need. You can also launch instances from as many different AMIs as you need (as untended windows file)

With Amazon Kinesis Client Library (KCL), you can build Amazon Kinesis Applications and use streaming data to power real-time dashboards, generate alerts, and implement dynamic pricing and advertising, and more
The EC2 Compute Unit (ECU) provides the relative measure of the integer processing power of an Amazon EC2 instance



Monitoring

Amazon CloudWatch    


CloudWatch Flow
CloudWatch > Create CloudWatch Log Group ( Gather All Logs ) > Create Metric Filter ( Filter Spesific Logs From all Logs ) Metric Namespace , Metricname > Create Alarm ( For Spesific Log From Metric )




SNS      Amazon Simple Notification Service 

AWS CloudTrail    records AWS API calls for your account and delivers log files. to you for auditing . You can track witch users are making changes on AWS resources and Infrastructure.
AWS Config provides    a detailed inventory of your AWS resources and configuration, and continuously records configuration changes.

 
 
•	Amazon SWF ( Simple Work Flow ) is designed to help users to Coordinate synchronous and asynchronous tasks which are distributed and fault tolerant. Amazon Simple Workflow Service (SWF) is a web service that makes it easy to coordinate work across distributed application components. Amazon SWF enables applications for a range of use cases, including media processing, web application back-ends, business process workflows, and analytics pipelines, to be designed as a coordination of tasks. Tasks represent invocations of various processing steps in an application which can be performed by executable code, web service calls, human actions, and scripts. Domains provide a way of scoping Amazon SWF resources within your AWS account. All the components of a workflow, such as the workflow type and activity types, must be specified to be in a domain. It is possible to have more than one workflow in a domain; however, workflows in different domains cannot interact with each other





SECURITY

AWS Identity and Access Management (IAM)   enables you to securely control access to AWS services and resources


 

Distributed Denial of Service (DDoS) attack attempts to make your website or application unavailable to you and users .It is a type of DoS attack where multiple compromised systems (typically infected with Trojans) are used to target a single system

•	WAF (web application firewall) is a tool that applies a set of rules to HTTP traffic, in order to filter web requests based on data such as IP addresses, HTTP headers, HTTP body, or URI strings. They can be useful for mitigating DDoS attacks by offloading illegitimate traffic.

•	Amazon Inspector is an automated security assessment service that helps improve the security and compliance of applications deployed on AWS. Amazon Inspector automatically assesses applications for vulnerabilities or deviations from best practices. After performing an assessment, Amazon Inspector produces a detailed report with prioritized steps for remediation

Findings are potential security issues discovered during the Amazon Inspector’s assessment of the selected assessment target. Findings contain both a detailed description of the security issues and recommendations for how to solve them
 
•	Custom SSL Certificate Support features let you use your own domain name and your own SSL certificate

Server Name Indication (SNI) Custom SSL relies on the SNI extension of the Transport Layer Security protocol, which allows multiple domains to serve SSL traffic over the same IP address. Amazon CloudFront delivers your content from each edge location and offers the same security as the Dedicated IP Custom SSL feature 
Dedicated IP Custom SSL CloudFront allocates dedicated IP addresses to serve your SSL content at each CloudFront edge location

•	You restrict access to Amazon S3 content by creating an Origin Access Identify (OAI) is the source content, which is a special CloudFront user. You change Amazon S3 permissions to give the origin access identity permission to access your objects, and to remove permissions from everyone else. When your users access your Amazon S3 objects using CloudFront URLs, the CloudFront origin access identity gets the objects on your user’s behalf. If your users try to access objects using Amazon S3 URLs, they are denied access. The origin access identity has permission to access objects in your Amazon S3 bucket, but users don’t. You can create origin access identity using the CloudFront console or the CloudFront API.

•	AWS Key Management Service (KMS) enables you to easily encrypt your data. AWS KMS provides a highly available key storage, management, and auditing solution for you to encrypt your data across AWS services and within your own applications
1)	makes it easier for customers to create and control keys used for encryption
2)	KMS uses a type of key called a customer master key (CMK) to encrypt and decrypt data

•	AWS CloudHSM service (HSM) helps you meet corporate, contractual, and regulatory compliance requirements for data security by using dedicated Hardware Security Module appliances within the AWS cloud. A Hardware Security Module (HSM) is a hardware appliance that provides secure key storage and cryptographic operations within a tamper-resistant hardware device. HSMs are designed to securely store cryptographic key material and use the key material without exposing it outside the cryptographic boundary of the appliance.

•	TDE (Transparent Data Encryption) uses keys created in the database application (Oracle and Microsoft SQL) with keys created by AWS to protect your data (Encryption DB Data)

•	AWS Directory Service   is a managed service that allows you to connect your AWS resources with an existing on-premises Microsoft Active Directory or to set up a new, stand-alone directory in the AWS Cloud

I.	AD Connector enables you to easily connect your Microsoft Active Directory to the AWS Cloud without requiring complex directory synchronization technologies or the cost and complexity of hosting a federation infrastructure
II.	A Simple AD is a managed directory (In AWS) which is powered by Samba 4 Active Directory Compatible Server

•	STS (Security Token Service) is a lightweight web service that enables you temporary, limited-privilege credentials.

•	Security Assertion Markup Language (SAML) 2.0 an open standard used by many identity providers. It enables federated single sign-on, or SSO, empowering users to sign in to the AWS Management Console or make programmatic calls to AWS APIs, by using assertions from a SAML-compliant identity provider, such as Shibboleth and Windows Active Directory Federation Services








 
 
 
 COST


AWS Trusted Advisor    can be used to inspect your AWS environment and find opportunities to save money
Amazon CloudWatch    alarms and Amazon    Simple Notification Service SNS) notifications will warn you if you go, or are forecasted to go, over your budgeted amount. Finds opportunities to save money by eliminating unused or idle resources or committing to Reserved Instance capacity
The AWS Blog    and What’s New section on the AWS website are resources for learning about newly launched features and services

Security Group :
 









SUPPORT

Your TAM is your primary point of contact who provides guidance and advocacy to proactively optimize your environment. The TAM sets the suite of AWS Support offerings and services in motion to prevent issues from arising - well beyond break/fix.
AWS Trusted Advisor is an online resource to help you reduce cost, increase performance and fault tolerance, and improve security by optimizing your AWS environment. Developed using best practices, Trusted Advisor provides real time guidance for specific services
The Concierge Agent is a senior customer service professional who is familiar with you and your environment, and is able to quickly and efficiently address billing and account inquiries - freeing up your time to run your business
The AWS Personal Health Dashboard provides alerts and remediation guidance when AWS is experiencing events that may affect you. Although the Service Health Dashboard displays the general status of AWS services, the Personal Health Dashboard gives you a personalized view into the performance and availability of the AWS services underlying your AWS resources

Amazon Redshift is a fully managed, petabyte-scale data warehouse service in the cloud. You can start with just a few hundred gigabytes of data and scale to a petabyte or more. This enables you to use your data to acquire new insights for your business and customers.
Amazon Elastic MapReduce (EMR) is Hadoop in the AWS cloud. Hadoop uses a distributed processing architecture called MapReduce in which a task is mapped to a cluster of commodity servers for processing. Each piece of work distributed to the cluster servers may be run or re-run on any of the servers. The cluster servers use HDFS to store data locally for processing. The results of the computation performed by those servers are then reduced to a single output set. One node, designated as the master node, controls the distribution of tasks and can automatically handle server failures.
Although Amazon Kinesis can be used to solve a variety of streaming data problems, a common use is the near real-time aggregation of data followed by loading the aggregate data into a data warehouse or Amazon EMR cluster

Amazon Elastic Transcoder is a highly scalable, easy-to-use and cost-effective way for developers and businesses to convert (or “transcode”) video files from their source format into versions that will play back on devices like smartphones, tablets, and PCs. You can use Elastic Transcoder to convert files from different media formats into H.264/VP9/VP8/AAC/MP4/MPEG-DASH files at different resolutions, bitrates, and frame rates, and set up transcoding pipelines to transcode files in parallel.


S3 Reduced Redundancy Storage (RRS) 
Each instance in a VPC has a default elastic network interface (the primary network interface, eth0) that is assigned a private IP address from the IP address range of your VPC. You cannot detach a primary network interface from an instance.













BGP Border Gateway Protocol 
The following diagram shows the general details of your customer gateway. Note that the VPN connection consists of two separate tunnels. Using redundant tunnels ensures continuous availability in the case that a device fails
 
