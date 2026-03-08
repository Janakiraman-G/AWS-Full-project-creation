# AWS-Full-project-creation
End to End AWS project 

🚀 Hands-on AWS Project: VPC with Private Subnets and NAT Gateway

Today I worked on a practical AWS networking project where I built and deployed a **secure VPC architecture** and hosted a basic HTML web page.

This project helped me understand how production-level infrastructure is designed in AWS.

🔹 Project Overview**

I created a custom **Amazon VPC** with both **public and private subnets** with 2 Availability Zones.

The key idea behind this architecture is **security and controlled internet access**.

✔ Public Subnets – Host resources that need direct internet access

✔ Private Subnets – Host backend servers without public exposure

✔ NAT Gateway – Allows private servers to access the internet for updates without exposing them publicly

✔ Internet Gateway – Enables communication between the public subnet and the internet.
✔ Used Bastion-host to access public Ip address to connect the server.  While using Bastion-host or Jump server, we can have the proper login mechanism, Proper auditing who is accessing the private subnet and we can configure bunch of rules where ssh traffic actually moves to application in the private subnet through the bastion-host.** 

🔹 Architecture Flow**

User Request → Internet Gateway → Load Balancer → Private EC2 Instances

Private instances can access external services through the **NAT Gateway**, but external systems cannot directly connect to them.

🔹 What I Implemented**

- Created a custom VPC

• Configured Public & Private Subnets

• Attached an Internet Gateway

• Configured a NAT Gateway for outbound internet access

• Launched EC2 instances

• Deployed a simple HTML web page

• Configured routing tables and security groups

🔹 Key Learning**

This architecture is commonly used in **production environments** where backend servers should remain secure while still having controlled internet access.

Projects like this help build a strong foundation in **AWS networking and DevOps infrastructure design**.

📚 Reference:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-getting-started.html

⚠️ Important Note:**

Once you complete the project, make sure to delete the EC2 instances, NAT Gateway, and VPC resources**

to avoid unexpected AWS charges.
