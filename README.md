# Mini-Project-Azure-Hands-On-Project-



Mini Project: Azure Hands-On Project – Deploy and Manage a Linux Virtual Machine
Project Title: Getting Started with Microsoft Azure: Provisioning, Securing, and Managing a Linux Virtual Machine
Role: Cloud Infrastructure Engineer / DevOps Architect
Core Skills: Azure Portal Navigation, Resource Management, SSH Key Authentication, VM Lifecycle Management.
Environment: Microsoft Azure Cloud Portal + Local Terminal (SSH Client).



Part 1: Theoretical Foundation – The Philosophy of Cloud Computing
1.1 What is Cloud Computing?
Cloud computing allows users to access powerful compute resources on demand. Instead of buying and maintaining physical hardware, you can rent virtual servers, storage, and databases from global providers.



1.2 The Azure Ecosystem
Microsoft Azure is one of the leading cloud platforms, alongside AWS and Google Cloud Platform (GCP). While AWS is known for its vast array of services, Azure is heavily favored by enterprise organizations—especially those already heavily invested in Microsoft infrastructure (Active Directory, Windows Server, Office 365). Learning Azure is essential for a multi-cloud DevOps engineer.

1.3 Understanding Core Azure Terminology
Before we begin, let's establish the core concepts you will be using:

Subscription: Your billing agreement with Microsoft. It gives you access to Azure resources (and the Free Tier usage limits).

Resource Group (RG): The fundamental container for organizing resources in Azure. Think of it as a folder in a filing cabinet. You deploy all related resources (Virtual Machines, Virtual Networks, IP Addresses) into a single Resource Group. This makes it incredibly easy to manage, monitor, and delete them together when you are finished.

Part 2: Project Prerequisites & Objectives
2.1 Prerequisites
Before beginning this project, ensure you have the following:

A valid Azure subscription: Visit azure.microsoft.com to sign up. The Free Tier provides you with a $200 credit for the first 30 days, allowing you to spin up VMs at no cost.

A local SSH client:

Linux/macOS: The terminal natively supports SSH.

Windows: You will need a tool like PuTTY, MobaXterm, or the built-in PowerShell (which supports SSH natively).

Basic Linux understanding: You should be comfortable with the ls, cd, and ssh commands from our previous Linux modules.

2.2 Project Objectives
By the end of this 2-hour project, you will have:

Mastered the Azure Portal and understood how resources are organized.

Deployed a secure Linux Virtual Machine (VM) from scratch.

Connected to your cloud VM securely using SSH key-based authentication.

Explored the VM's system configuration.

Performed critical VM lifecycle operations: Starting, Stopping, and Resizing.

Part 3: Step-by-Step Project Execution
Task 1 – Create an Azure Account and Access the Portal
Sign Up: Visit the official Azure sign-up page (azure.microsoft.com) and create a free account. You will be asked to provide a credit card for identity verification, but you will not be charged if you stay within the Free Tier limits.

Access the Portal: Once your account is active, log in and navigate to the Azure Portal at https://portal.azure.com. This is your central dashboard for managing all cloud resources.

Task 2 – Create a Resource Group (Organizing Your Infrastructure)
Resource Groups are the most critical organizational tool in Azure. If you deploy a VM, a Virtual Network, and a Public IP address without putting them in a Resource Group, they will be scattered across your account, making them nearly impossible to delete or manage later.

Step 1: Find Resource Groups

In the Azure Portal search bar at the top, type "Resource groups" and click on it.

Click the "Create" button on the top left.

Step 2: Configure the Resource Group

Subscription: Select your subscription.

Resource group name: Enter linux-rg.

Region: Select a region close to you (e.g., East US).

Click "Review + Create" -> "Create".
(Verification: Azure will deploy the Resource Group instantly).

Task 3 – Create a Linux Virtual Machine (The Core Compute)
Now we will provision the actual server.

Step 1: Start the VM Deployment

In the search bar, type "Virtual Machines" and click on it.

Click the "Create" dropdown menu and select "Azure virtual machine".

Step 2: Fill out the Basics Tab
This is the most critical step. Pay close attention to every field.

Subscription: Ensure your Free Trial is selected.

Resource group: Select linux-rg (the one we just created).

Virtual machine name: Enter linux-vm.

Region: Ensure it matches the region of your Resource Group (East US).

Image: Select "Ubuntu Server 20.04 LTS" (This is the most popular Linux distro for cloud beginners).

Size: Click "See all sizes" and select Standard_B1s (1 vCPU, 1 GB RAM). This is a low-cost/Free Tier eligible size.

Administrator account:

Authentication type: Select "SSH public key". (Note: This is far more secure than using a password).

Username: Enter azureuser (A standard practice is to avoid using the root username for security).

SSH public key source: Select "Generate new key pair".

Key pair name: Leave the default (azureuser-key). Azure will automatically generate an SSH key for you.

Step 3: Finalize the Deployment

Click "Next: Disks >" until you reach the "Review + create" tab.

Validation: Azure will run a validation check. If you see Validation passed, you are good to go.

Click the blue "Create" button.

Step 4: Download the SSH Key (CRITICAL STEP)
Once you click "Create", Azure will prompt you to download the private SSH key.

Action: Click "Download private key". Save this .pem file to a secure location on your computer (e.g., your Downloads folder).

Security Warning: This is the exact same concept as the .pem key we used in AWS. You need this key to log in; if you lose it, you are locked out of your server forever.

Wait 2-3 minutes for the deployment to complete. You will see a green banner saying "Your deployment is complete".

Task 4 – Connect to the Linux VM via SSH
Now that the server is running, we will access it from our local computer.

Step 1: Copy the Public IP Address

In the Azure Portal, go to "Virtual Machines" and click on linux-vm.

On the Overview page, locate the "Public IP address". Copy it to your clipboard.

Step 2: Prepare Your Terminal

Open your local terminal (PowerShell, Bash, or GitBash).

Navigate to the folder where you saved the .pem file:

bash
cd ~/Downloads
Step 3: Execute the SSH Connection Command

bash
ssh -i azureuser-key.pem azureuser@<public-ip-address>
Let's break down the command:

ssh: Initiates the Secure Shell connection.

-i azureuser-key.pem: Uses your private key to authenticate instead of a password.

azureuser@: The username we created during the VM setup.

<public-ip-address>: Replace this with the actual IP address you copied.

Step 4: Accept the Host Key Fingerprint
The first time you connect, you will see:
The authenticity of host '...' can't be established.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
Type yes and press Enter.

Success: Your prompt will change to azureuser@linux-vm:~$. You are now inside a Linux server sitting in a Microsoft data center!

Task 5 – Explore VM Configuration
Now that you are inside the VM, let's verify its configuration.

1. Check the Operating System:

bash
uname -a
This command prints the kernel version and architecture, proving the VM is running Ubuntu.

2. Check Disk Space:

bash
df -h
This command shows the disk space usage of the VM. You will see the root filesystem (/) mounted with about 30GB of space.

3. Check the Private IP Address:

bash
ip a
This displays the VM's internal private IP address (e.g., 10.0.0.4). This is how your VM communicates internally with other Azure resources.

Task 6 – Manage the VM Lifecycle
A major benefit of cloud computing is the ability to manipulate server hardware instantly from a web console, without touching physical cables.

1. Stopping the VM

Go back to the Azure Portal to the linux-vm Overview page.

Click the "Stop" button at the top.

Azure will gracefully shut down the operating system and deallocate the compute hardware.

Critical Cost Note: When a VM is "Stopped (Deallocated)" in Azure, you stop paying for the compute costs (the vCPU and RAM). You only pay for the attached storage disk (which is very cheap). This is how developers save a massive amount of money.

2. Restarting the VM

Click the "Start" button. The VM will reboot, and the Public IP address will likely change.

You will need to use the new IP in your terminal to SSH back in.

3. Resizing the VM (Changing Hardware)

Ensure the VM is in a "Stopped (Deallocated)" state (You cannot resize a running VM).

On the VM Overview page, click "Size".

Select a different size (e.g., Standard_B2s - 2 vCPUs, 4 GB RAM).

Click "Resize".

Pricing Implication: Resizing increases the cost per hour, but it allows you to scale your server up for heavy workloads, or down for savings during quiet periods, without reinstalling the OS.

Part 4: Expert Insights & Pro-Tips (The Senior Engineer's Perspective)
To guarantee a "top-notch" grade and demonstrate true cloud engineering knowledge, include these advanced concepts in your submission:

4.1 The Security of SSH Keys vs. Passwords
When you set up the VM, we chose SSH public key instead of Password.

Passwords: Can be guessed, brute-forced, or stolen via phishing. Hackers constantly probe Azure servers for weak passwords.

SSH Keys: Use complex cryptographic mathematics (RSA 2048-bit encryption). An attacker would need the private key .pem file downloaded specifically to your machine. This is the gold standard for cloud server security.

4.2 The "Identity" Connection – How SSH Works
The SSH command we ran used the -i flag. This stands for Identity File. By passing the .pem file, you are proving to the Azure server that you possess the mathematical counterpart to the public key stored on the VM. This establishes a fully encrypted, secure tunnel across the public internet.

4.3 The Power of Resource Groups
Imagine you deploy 50 resources (VM, DB, Firewall, Storage).
Without a Resource Group: You must go to 5 separate dashboards to manage them.
With a Resource Group: You simply navigate to the Resource Group (linux-rg), and you can see every single resource in one place. When you are done with this project, you can simply click "Delete Resource Group", and Azure will automatically delete the VM, the Disk, the Network Interface, the IP address, and the Virtual Network all at the same time. This is known as Resource Orchestration.

4.4 Azure vs. AWS Terminology (Multi-Cloud Awareness)
As a multi-cloud engineer, you will use both AWS and Azure:

AWS EC2 = Azure Virtual Machines

AWS Security Groups = Azure Network Security Groups (NSGs)

AWS Key Pairs (.pem) = Azure SSH Keys (.pem)

Conclusion: You Are Now an Azure Cloud Engineer
This project successfully bridged the gap between learning Azure theory and actually deploying a live cloud server.

You have achieved:

Azure Portal Mastery: You can now navigate the Azure Portal, search for services, and understand the organizational structure.

Infrastructure Provisioning: You successfully deployed a Linux VM from scratch, configured its size, and set up secure SSH key-based authentication.

Remote System Administration: You connected to a remote cloud server via terminal and executed Linux commands to explore the OS.

Lifecycle Management: You mastered the operational controls—starting, stopping, and Resizing VMs—giving you full control over cloud costs and performance.




You are no longer just a cloud user; you are an Azure Cloud Engineer. You now have a solid foundation in cloud computing with Azure, preparing you to work with more advanced services like Azure Storage, Virtual Networking, and Azure Automation in your future projects!
