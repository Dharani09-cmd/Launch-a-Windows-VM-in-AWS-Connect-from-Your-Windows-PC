# AWS Windows VM Setup Guide  
Repository for setting up a Windows virtual machine on AWS and accessing it from a local Windows machine.

## 📺 Video Reference  
Link: <https://youtu.be/ou_mdsYAIE4>

## ✅ Overview  
This guide walks you through:  
- Launching a Windows Server instance using AWS EC2.  
- Configuring RDP access from your local Windows machine.  
- Best practices for security and connectivity.

## 🧾 Prerequisites  
- An AWS account.  
- Basic familiarity with AWS Management Console.  
- Local machine running Windows OS.  
- Internet connectivity.  
- A browser to access AWS console and RDP client (Remote Desktop Connection).

## 🚀 Steps  
1. **Login to AWS Console**  
   Navigate to AWS and sign in.  
2. **Launch an EC2 Instance**  
   - Service: EC2 → Launch instance.  
   - Choose name (e.g., `MyWindowsVM`).  
   - Select AMI: Windows Server 2019 or 2022.  
   - Select instance type: e.g., `t2.micro` (if free-tier eligible).  
   - Configure key pair: create/download `.pem` key.  
   - Configure security group: allow RDP (port 3389) from your IP.  
   - Configure storage and other settings as needed.  
   - Launch the instance.  
3. **Retrieve Administrator Password**  
   - Select the instance → Connect → RDP client tab.  
   - Click “Get Password”, upload the `.pem` key file.  
   - Retrieve and copy the decrypted password and note the username (`Administrator`).  
4. **Connect via RDP from Local Windows Machine**  
   - Open “Remote Desktop Connection” (Win+R → `mstsc`).  
   - Enter the instance’s public IPv4 address.  
   - Enter credentials (Administrator + password).  
   - Accept the certificate when prompted.  
   - You’re now connected to your Windows VM.  
5. **Optional Steps & Best Practices**  
   - Assign an Elastic IP to your instance to maintain static IP.  
   - Restrict RDP port (3389) in security group to only “My IP” for security.  
   - Use strong password policies and consider enabling Multi-Factor Authentication (MFA).  
   - Ensure your instance is in a public subnet with a proper route and internet gateway if you need internet access.

## ❓ Troubleshooting & Tips  
- If RDP fails: check that the security group allows port 3389 and that the instance is in “running” state.  
- If password retrieval fails: ensure the correct `.pem` was used and the instance launched successfully.  
- Slow connection: ensure the network bandwidth supports RDP and that the instance type is sufficient for your workload.  
- For production workloads: consider using AWS WorkSpaces, AWS Systems Manager Session Manager or AWS Client VPN for more secure remote access.

## 📝 Important Notes  
- Storage, compute and bandwidth charges may apply beyond the AWS free‐tier.  
- After finishing, **stop** or **terminate** the instance to avoid incurring unwanted costs.  
- Always follow AWS security best practices—limit open ports, use least privilege, monitor logs, etc.

## 📂 Directory Structure (if using this README in a repo)  
