## 1. Set-up account (1 point). Create an IaM Identity center account (2 points): 
Створення юзера в IAM
![](images/1.png)
Створення групи з юзером
![](images/2.png)
Створення permisson set
![](images/3.png)
Встановлення адмінських прав для групи
![](images/4.png)
## 2. (Optional) Create an Organisation. (2 points)
Створення організації та додаткового користувача
![alt text](images/5.png)
## 3. Create one more user. Create an IaM policy that allows ONLY to view resources (no write access). (1 point) 
Створення IAM usera
![alt text](images/6.png)
Створення view-only policy
![alt text](images/7.png)
## 4. Create a Role that has this policy attached and can be assumed by user from p3. (1 point) 
![alt text](images/8.png)
## 5. (Optional) Create a Cloudformation (or Terraform, OpenTofu, whatever) template describing your policy and role. (1 point) 
## 6. Create a network (VPC for your resources). There should be private and public subnets. Public one has IGW, private ones are for internal access only. (3 points) 
![alt text](images/9.png)
## 7. (Optional) Create IaC stack holding hour network resources. (2 points)
## 8. Calculate monthly budget for lab 2, assuming there will be only 2 shards. (2 point)
![alt text](images/10.png)

## Control Questions

Cloud service models:
IaaS (Infrastructure as a Service): Provides virtualized computing resources (VMs, networks, storage). Use when you need control over OS and runtime. Example: AWS EC2.
PaaS (Platform as a Service): Provides runtime and development environment. Use when you want to focus on application code without managing infrastructure. Example: AWS Elastic Beanstalk.
SaaS (Software as a Service): Provides complete applications. Use when you just need functionality, no deployment or maintenance. Example: Google Workspace.

Regions and Availability Zones (AZs):
Region: Geographical area with multiple AZs.
AZ: Isolated data center inside a region.
Use multiple AZs for high availability; use multiple regions for disaster recovery or latency reduction.

IaC (Infrastructure as Code):
Declarative definition of infrastructure in code (e.g., Terraform, CloudFormation).
Value: Reproducibility, version control, automation, reduced manual error, easier scaling.

Roles vs User Groups:
Role: Temporary identity with specific permissions, assumed by users or services (principle of least privilege).
User Group: Static collection of users for assigning shared policies.
Use roles for cross-service or temporary access; groups for managing user permissions consistently.

VPC (Virtual Private Cloud):
Isolated network within a cloud provider. Defined by a CIDR block (e.g., 10.0.0.0/16).
CIDR determines IP address range; subnet CIDRs divide this space (e.g., /24 for 256 IPs).
Public and Private Subnets:
Public subnet: Has route to internet via Internet Gateway.
Private subnet: No direct internet route; can access outside via NAT Gateway.
Used to separate internet-facing and internal resources for security.

Allow vs Deny Policies:
Allow: Grants specific permissions; default is deny.
Explicit Deny: Overrides any allow; used to enforce strict security or compliance boundaries.
Use allow for required access, deny for exceptions or to block risky actions.

