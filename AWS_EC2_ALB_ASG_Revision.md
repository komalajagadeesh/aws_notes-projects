# AWS Hands-on Project: EC2, User Data, Launch Templates, ALB & Auto Scaling

## 1. Project Overview

In this hands-on project, I learned how to:

- Launch an EC2 instance.
- Install and configure Nginx.
- Automate EC2 configuration using User Data.
- Create and manage Launch Template versions.
- Create an Auto Scaling Group (ASG).
- Configure an Application Load Balancer (ALB).
- Configure Target Groups and health checks.
- Configure CloudWatch monitoring.
- Implement Target Tracking Scaling.
- Generate CPU load and test automatic scaling.
- Troubleshoot security group and connectivity issues.

### Architecture

Internet / Browser  
       |  
       v  
Application Load Balancer (ALB)  
       |  
       v  
Listener (HTTP : 80)  
       |  
       v  
Target Group  
       |  
       v  
Auto Scaling Group (ASG)  
       |  
       v  
EC2 Instances (Nginx)  
       |  
       v  
Web Application

CloudWatch monitors EC2 CPU utilization and provides metrics used by the ASG scaling policy.

---

## 2. EC2 - Elastic Compute Cloud

### What is EC2?

Amazon EC2 provides virtual servers in AWS. We use EC2 instances to host applications, websites, databases and other workloads.

### Important EC2 Concepts

| Concept | Explanation |
|---|---|
| AMI | Template used to launch an EC2 instance, including OS and configuration |
| Instance Type | Defines CPU, memory and networking capacity |
| Key Pair | Used for SSH authentication |
| Security Group | Virtual firewall controlling inbound and outbound traffic |
| Public IP | IP used to reach an instance from the internet |
| Private IP | IP used for communication within the VPC |
| EBS | Persistent block storage attached to EC2 |
| Availability Zone | Isolated location within an AWS Region |

### Connecting to EC2

```bash
ssh -i my-key.pem ubuntu@<public-ip>
```

### Installing Nginx

```bash
sudo apt-get update -y
sudo apt-get install nginx -y

sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

### Nginx Web Root

Default Ubuntu Nginx web root:

```bash
/var/www/html/
```

Edit the website:

```bash
sudo nano /var/www/html/index.html
```

Example HTML:

```html
<h1>Welcome to my server!</h1>
```

Access the website:

```text
http://<EC2-public-IP>
```

### Important Linux Commands

| Command | Purpose |
|---|---|
| `sudo` | Execute commands with elevated privileges |
| `apt-get update` | Update package repository information |
| `apt-get install` | Install packages |
| `systemctl start` | Start a service |
| `systemctl stop` | Stop a service |
| `systemctl restart` | Restart a service |
| `systemctl status` | Check service status |
| `nano` | Edit files |
| `cat` | Display file contents |
| `hostname -i` | Display IP addresses associated with hostname |
| `top` | Monitor CPU and memory usage |

---

## 3. EC2 User Data

### What is User Data?

User Data allows us to execute scripts automatically when an EC2 instance launches.

Instead of manually connecting to every EC2 instance and installing software, we can automate the initial configuration.

### User Data Script Used in This Project

```bash
#!/bin/bash

apt-get update -y
apt-get install nginx -y

echo "Hello, This Server IP is $(hostname -i)" | tee /var/www/html/index.html

systemctl enable nginx
systemctl restart nginx
```

### Explanation

| Command | Explanation |
|---|---|
| `#!/bin/bash` | Specifies Bash as the script interpreter |
| `apt-get update -y` | Updates package information |
| `apt-get install nginx -y` | Installs Nginx |
| `hostname -i` | Retrieves the instance IP address |
| `tee` | Writes output into a file |
| `systemctl enable nginx` | Enables Nginx at system startup |
| `systemctl restart nginx` | Restarts Nginx |

### Why Use tee Instead of sudo echo?

Initially, I used:

```bash
sudo echo "Hello" > /var/www/html/index.html
```

This can fail because shell redirection (`>`) is performed by the shell before sudo executes.

Correct approach:

```bash
echo "Hello" | sudo tee /var/www/html/index.html
```

### How User Data Works

1. EC2 instance launches.
2. Cloud-init processes the User Data script.
3. Ubuntu package repositories are updated.
4. Nginx is installed.
5. Instance private IP is retrieved using `hostname -i`.
6. IP is written into `/var/www/html/index.html`.
7. Nginx starts and serves the webpage.

### Important Points

- User Data scripts normally execute during the first boot.
- Updating User Data in a Launch Template does not automatically rerun it on existing instances.
- New instances launched with the updated Launch Template can execute the updated script.
- User Data execution can be checked using cloud-init logs.

### Debugging User Data

Check cloud-init status:

```bash
sudo cloud-init status --long
```

Check logs:

```bash
sudo cat /var/log/cloud-init-output.log
sudo cat /var/log/cloud-init.log
```

Check Nginx:

```bash
sudo systemctl status nginx
```

---

## 4. Launch Templates

### What is a Launch Template?

A Launch Template stores the configuration required to launch EC2 instances.

Instead of manually configuring every EC2 instance, we define the configuration once and reuse it.

### Launch Template Contains

- AMI ID
- Instance type
- Key pair
- Security groups
- Storage configuration
- Network configuration
- User Data script

### Launch Template Versions

I created multiple versions of the Launch Template:

| Version | Configuration |
|---|---|
| Version 1 | Initial configuration |
| Version 2 | Updated configuration |
| Version 3 | Updated configuration with User Data |

Each version represents a particular configuration of the Launch Template.

Important:

Creating a new Launch Template version does not automatically mean an existing ASG will use it. The ASG must be configured to use the intended version.

Project configuration:

```text
Launch Template: zero-to-hero-template
Launch Template ID: lt-05d3b5ef096209f5f
Version: 3
```

### Debugging Launch Template Version

Check the EC2 instance details:

EC2 -> Instances -> Select Instance -> Details -> Launch Template.

CLI command:

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxxxxxxxxxxx \
  --query 'Reservations[0].Instances[0].LaunchTemplate' \
  --output json
```

---

## 5. Auto Scaling Group (ASG)

### What is an Auto Scaling Group?

An Auto Scaling Group automatically manages EC2 instances based on configured capacity requirements and scaling policies.

For example:

- If application demand increases, ASG can launch additional instances.
- If demand decreases, ASG can terminate unnecessary instances.

### Project ASG Configuration

```text
ASG Name: demo_asg

Launch Template: zero-to-hero-template
Launch Template Version: 3

Desired Capacity: 1
Minimum Capacity: 1
Maximum Capacity: 3

Availability Zones:
eu-north-1a
eu-north-1b
eu-north-1c

Health Check Type: EC2 and ELB
Health Check Grace Period: 300 seconds
```

### Understanding Capacity

| Configuration | Meaning |
|---|---|
| Desired Capacity | Number of instances ASG tries to maintain |
| Minimum Capacity | Minimum number of instances allowed |
| Maximum Capacity | Maximum number of instances allowed |

For this project:

- Initially, ASG launches one EC2 instance.
- It can scale out to two or three instances.
- It cannot scale below one instance.

### Availability Zones and Subnets

I selected three subnets:

| Availability Zone | Subnet |
|---|---|
| eu-north-1a | subnet-0b915f479f8d8377a |
| eu-north-1b | subnet-0f2439f37d8aba5c5 |
| eu-north-1c | subnet-06168dc7e4b528592 |

Why use multiple AZs?

- High availability.
- Better fault tolerance.
- Distribution of instances across different AZs.
- Reduced dependency on a single AZ.

ASG distributes instances across selected subnets according to its availability-zone balancing behaviour.

---

## 6. Application Load Balancer (ALB)

### What is a Load Balancer?

A Load Balancer distributes incoming application traffic across multiple targets, such as EC2 instances.

Project ALB:

```text
Name: demoLB1
Type: Application Load Balancer
Protocol: HTTP
Listener Port: 80
Region: eu-north-1

DNS:
demoLB1-689837213.eu-north-1.elb.amazonaws.com
```

### What is an ALB?

Application Load Balancer operates at Layer 7 (Application Layer) of the OSI model.

It supports HTTP and HTTPS traffic and can route requests based on:

- URL path
- Hostname
- HTTP headers
- Query strings

### ALB Components

| Component | Purpose |
|---|---|
| Load Balancer | Receives incoming traffic |
| Listener | Checks incoming connections on a configured port |
| Listener Rule | Determines how traffic is routed |
| Target Group | Contains backend targets |
| Target | EC2 instance receiving traffic |

### Request Flow

1. Browser sends an HTTP request to the ALB DNS.
2. DNS resolves to the ALB IP addresses.
3. ALB receives the request on port 80.
4. Listener checks configured rules.
5. Traffic is forwarded to the Target Group.
6. Target Group selects a healthy EC2 instance.
7. EC2's Nginx processes the request.
8. Response is returned to the browser through the ALB.

---

## 7. Target Groups

### What is a Target Group?

A Target Group is a logical collection of backend targets to which a Load Balancer forwards requests.

Project configuration:

```text
Protocol: HTTP
Port: 80
Target Type: Instance
Health Check Path: /
```

EC2 instances launched by the ASG are registered as targets.

### Health Checks

The ALB periodically checks whether registered targets are healthy.

Example:

```text
Protocol: HTTP
Port: Traffic Port
Path: /
```

If the EC2 instance responds successfully with an expected status code, it can be marked Healthy.

Important:

Healthy targets do not necessarily mean that the ALB is reachable from the internet.

Target health confirms that the load balancer can communicate with its targets and their health checks are passing.

Client-to-ALB connectivity is a separate path.

---

## 8. Security Groups

### What is a Security Group?

A Security Group acts as a virtual firewall that controls inbound and outbound traffic for AWS resources.

One of the important issues I encountered was that my ALB was using the default security group instead of the intended security group.

I initially configured the EC2 instances using `lizard 4`, but the ALB had a separate security group association.

Changing the ALB's attached security group resolved the connectivity issue.

### Why Did This Happen?

Security Groups are independently associated with AWS resources.

Selecting a security group in the Launch Template does not automatically assign it to the ALB.

Both resources must be configured separately.

### Recommended Security Group Design

For a better security design, use two separate security groups.

| Resource | Inbound Rule |
|---|---|
| ALB-SG | HTTP 80 from 0.0.0.0/0 |
| EC2-SG | HTTP 80 from ALB-SG only |

Traffic flow:

Internet -> ALB-SG -> ALB -> EC2-SG -> EC2/Nginx

### Important Points

- Security Groups are stateful.
- Network ACLs are stateless.
- ALB and EC2 can have different Security Groups.
- EC2 should accept application traffic from the ALB Security Group.
- Avoid exposing EC2 port 80 directly to the entire internet when the ALB is the intended public entry point.

---

## 9. CloudWatch and Auto Scaling Policies

### What is Amazon CloudWatch?

Amazon CloudWatch is a monitoring and observability service used to monitor AWS resources and applications.

It collects metrics, logs and events.

For this project, I used CPU utilization as the scaling metric.

### Target Tracking Scaling Policy

Configuration:

```text
Policy Type: Target Tracking Scaling

Metric: Average CPU Utilization
Target Value: 20%

Minimum Instances: 1
Maximum Instances: 3

Instance Warm-up: 30 seconds
```

### What is Target Tracking?

Target Tracking tries to maintain a particular metric around the target value configured.

In this project:

```text
Average CPU Utilization = 20%
```

If average CPU utilization increases above the target, ASG can scale out.

If average CPU utilization decreases below the target, ASG can scale in, subject to scaling behaviour and minimum capacity.

### How Does It Work?

1. EC2 instances generate CPU metrics.
2. CloudWatch monitors the metrics.
3. Target Tracking evaluates the metric.
4. Scaling policy determines whether capacity needs adjustment.
5. ASG launches or terminates instances.

### CloudWatch Alarms

Target Tracking creates and manages CloudWatch alarms to support scaling decisions.

- AlarmHigh supports scale-out.
- AlarmLow supports scale-in.

I previously observed an alarm named:

```text
TargetTracking-demo_asg-AlarmLow-...
```

Important:

An AlarmLow entering `In alarm` does not mean ASG is scaling out.

Check the ASG Activity tab to see actual scaling events.

---

## 10. Practical Scaling Test Using Stress

I tested automatic scaling by generating CPU load on an EC2 instance.

Connected to the instance:

```text
ubuntu@ip-172-31-40-218
```

### Generate CPU Load

```bash
stress -c 50
```

### What Does This Command Do?

- `stress` generates artificial system load.
- `-c` specifies the number of CPU workers.
- `50` creates 50 CPU workers.
- These workers continuously perform CPU calculations.
- This increases CPU utilization.

Note: 50 workers do not mean 50 CPU cores. Actual CPU utilization depends on the instance's vCPU count and available resources.

### Monitor CPU Utilization

Using Linux:

```bash
top
```

Using AWS Console:

EC2 -> Instances -> Select Instance -> Monitoring -> CPU Utilization.

### Monitor ASG Scaling

EC2 -> Auto Scaling Groups -> demo_asg.

Check:

1. Activity tab.
2. Instance management.
3. Automatic scaling.

### Expected Behaviour

| Stage | Expected Result |
|---|---|
| Initial | 1 EC2 instance |
| CPU load increases | CloudWatch observes CPU metrics |
| Scaling requirement detected | ASG initiates scale-out |
| New instance launches | ASG capacity increases |
| Load decreases | ASG may eventually scale in |
| Minimum capacity reached | 1 instance remains |

Scaling is not instantaneous. CloudWatch needs to collect metric data, the scaling policy needs to react, and EC2 needs time to launch and pass health checks.

Stop the stress test using:

```bash
Ctrl + C
```

Avoid running artificial load for longer than necessary.

---

## 11. AWS Networking Concepts

These concepts are important for understanding and troubleshooting connectivity issues.

| Component | Purpose |
|---|---|
| VPC | Isolated virtual network |
| Subnet | Divides a VPC into smaller network segments |
| Public Subnet | Has a route to an Internet Gateway |
| Private Subnet | Typically has no direct route to an Internet Gateway |
| Internet Gateway | Enables internet connectivity for eligible VPC resources |
| Route Table | Controls where network traffic is routed |
| Security Group | Stateful virtual firewall |
| Network ACL | Stateless subnet-level firewall |
| DNS | Resolves ALB DNS name into IP addresses |

For an internet-facing ALB:

- Use public subnets in at least two AZs.
- Ensure public subnet route tables have a route to an Internet Gateway.
- Allow inbound HTTP/HTTPS in the ALB Security Group.
- Ensure the ALB can communicate with EC2 targets.
- Ensure EC2 Security Group allows traffic from the ALB Security Group.

---

## 12. Debugging Issues Encountered

| Problem | Root Cause / Explanation | What to Check |
|---|---|---|
| Nginx page not updated | Browser may show cached content | Refresh browser and inspect index.html |
| Permission denied while writing HTML | Shell redirection does not inherit sudo | Use sudo tee |
| User Data not executed as expected | Wrong Launch Template version or script failure | Verify version and cloud-init logs |
| ALB not accessible | ALB was using the default Security Group | Check ALB attached Security Group |
| ALB DNS resolved but curl timed out | DNS worked, but TCP connection to port 80 failed | ALB SG, subnet routes and NACLs |
| Target Group targets unhealthy | Backend or health-check connectivity issue | EC2 SG, Nginx and health-check path |
| Target Group healthy but website inaccessible | Target health does not prove client-to-ALB connectivity | Check ALB listener and public connectivity |
| ASG did not scale immediately | CloudWatch evaluation and scaling take time | CloudWatch metrics and ASG Activity |
| AlarmLow showed In alarm | Low alarm is associated with scale-in | Check Activity tab and actual capacity |

### Useful Troubleshooting Commands

Check Nginx:

```bash
sudo systemctl status nginx
```

Check whether port 80 is listening:

```bash
sudo ss -tlnp | grep :80
```

Check website locally:

```bash
curl http://localhost
```

Check User Data logs:

```bash
sudo cat /var/log/cloud-init-output.log
```

Monitor CPU:

```bash
top
```

Check EC2 instance details using AWS CLI:

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxxxxxxxxxxx \
  --output json
```

Test ALB connectivity:

```bash
curl -v --connect-timeout 10 \
http://<ALB-DNS-NAME>/
```

---

## 13. Complete Project Architecture

```text
                    INTERNET
                        |
                        |
                        v
              APPLICATION LOAD BALANCER
                     (HTTP:80)
                        |
                        v
                   LISTENER
                        |
                        v
                   TARGET GROUP
                        |
                        v
              AUTO SCALING GROUP
                        |
             +----------+----------+
             |          |          |
             v          v          v
           EC2-1      EC2-2      EC2-3
           Nginx      Nginx      Nginx
             |          |          |
             +----------+----------+
                        |
                        v
                  WEB APPLICATION


                CLOUDWATCH MONITORING
                        |
                        v
                TARGET TRACKING POLICY
                        |
                        v
                 AUTO SCALING GROUP
```

### Responsibilities of Each Component

| AWS Service | Responsibility |
|---|---|
| EC2 | Runs the application/web server |
| User Data | Automates initial instance configuration |
| Launch Template | Defines EC2 launch configuration |
| ASG | Maintains and adjusts EC2 capacity |
| ALB | Distributes incoming application traffic |
| Target Group | Identifies backend targets |
| Security Groups | Control network traffic |
| CloudWatch | Monitors metrics and logs |
| Target Tracking | Adjusts ASG capacity based on metrics |

---

## 14. Interview Questions and Answers

### 1. What is the difference between EC2 and an Auto Scaling Group?

EC2 is an individual virtual server. An ASG manages a group of EC2 instances and automatically adjusts capacity based on configured requirements and scaling policies.

### 2. What is the purpose of User Data?

User Data automates initial instance configuration, such as installing software, configuring services and deploying application files.

### 3. What is a Launch Template?

A reusable configuration containing parameters required to launch EC2 instances, such as AMI, instance type, Security Groups and User Data.

### 4. What is the difference between an ALB and a Target Group?

ALB receives and routes incoming application traffic. A Target Group identifies the backend targets to which traffic is forwarded.

### 5. Why does an ALB need a Security Group?

It controls which clients can reach the ALB and which traffic is allowed to enter. It is independent of the EC2 Security Group.

### 6. What is Target Tracking Scaling?

A scaling policy that adjusts ASG capacity to maintain a selected metric, such as average CPU utilization, around a configured target.

### 7. Why can a Target Group be healthy while the ALB is inaccessible?

Target health checks validate the ALB-to-target path. They do not confirm that clients can reach the ALB. Client-to-ALB Security Groups, routing and Network ACLs must also be checked.

### 8. What is the difference between Security Groups and NACLs?

Security Groups are stateful and associated with network interfaces. NACLs are stateless and associated with subnets.

### 9. How would you troubleshoot an EC2 instance that does not serve a webpage?

Check instance status, Security Groups, Nginx status, listening port, User Data logs, file permissions, route tables and network connectivity.

### 10. How would you verify whether an ASG scaled out?

Check the ASG Activity tab, desired capacity, actual instances under Instance Management and CloudWatch metrics.

---

## 15. Next Steps for Practice

After completing this project, practise the following:

1. Scale-out testing: Generate CPU load and observe ASG launching additional instances.
2. Scale-in testing: Stop the load and observe ASG reducing capacity.
3. High availability: Terminate one EC2 instance manually and observe ASG replacing it.
4. Load balancing: Refresh the ALB DNS and observe different private IPs in the response.
5. HTTPS: Configure an ACM certificate and an HTTPS:443 listener.
6. Infrastructure as Code: Rebuild the same architecture using Terraform.

---

## 16. Key Learnings

Through this project, I understood:

- How EC2 instances work and how to configure Nginx.
- How User Data automates instance configuration.
- How Launch Templates standardize EC2 creation.
- How ASG maintains the desired number of EC2 instances.
- How ALB distributes incoming traffic.
- How Target Groups and health checks work.
- How Security Groups control traffic between ALB and EC2.
- How CloudWatch monitors CPU utilization.
- How Target Tracking automatically adjusts EC2 capacity.
- How to troubleshoot common AWS networking and scaling issues.

**Important architecture to remember:**

Internet -> ALB -> Listener -> Target Group -> ASG-managed EC2 instances -> Nginx.

CloudWatch monitors CPU metrics, and the Target Tracking policy uses those metrics to adjust ASG capacity.
