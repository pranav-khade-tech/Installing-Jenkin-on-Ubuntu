#  Installing Jenkins on AWS EC2 (Ubuntu)

##  Project Overview

This project demonstrates how to install and configure Jenkins on an AWS EC2 Ubuntu instance.  
Jenkins is set up as a Continuous Integration (CI) server and accessed via public IP on port 8080.

---
##  Step 1: Launch EC2 Instance

1. Go to AWS Console → EC2 → Launch Instance
2. Select Ubuntu AMI
3. Choose instance type: `t3.micro`
4. Allow inbound traffic:
   - SSH (22)
   - Custom TCP (8080)
   - HTTP (80)
   - HTTPS (443)
5. Launch instance
![](./Image/1.png)
---

## Step 2: Connect to EC2

```bash
ssh -i your-key.pem ubuntu@<Public-IP>
```
![](./Screenshot%202026-02-14%20194059.png)
---

##  Step 3: Install Java (Required for Jenkins)

```bash
sudo apt update
sudo apt install openjdk-21-jre -y
java --version
```

---

##  Step 4: Install Jenkins

### Add Jenkins Key

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
```


### Add Jenkins Repository

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
```
![](./Image/2.png)
---

##  Step 5: Start and Check Jenkins

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins
```

Expected Output:
```
Active: active (running)
```
![](./Image/2.png)
---

##  Step 6: Unlock Jenkins

Open in browser:

```
http://<Public-IP>:8080
```

Get initial admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
![](./Image/4.png)
Paste the password in browser.
![](./Image/5.png)
---

##  Security Group Configuration

Inbound Rules:

| Type        | Port | Source     |
|------------|------|------------|
| SSH        | 22   | 0.0.0.0/0  |
| Custom TCP | 8080 | 0.0.0.0/0  |
| HTTP       | 80   | 0.0.0.0/0  |
| HTTPS      | 443  | 0.0.0.0/0  |

---
![](./Image/3.png)
## Verification

- Jenkins service status: Running
- Browser access successful
- Jenkins dashboard accessible
- Test job created and executed successfully
![](./Image/6.png)
![](./Image/7.png)
---

## Key Learnings

- How Jenkins runs as a systemd service
- Importance of opening port 8080 in Security Group
- Role of Java in running Jenkins
- How to unlock Jenkins using initial admin password

---

## Future Improvements

- Configure Nginx reverse proxy
- Enable HTTPS with SSL certificate
- Integrate GitHub Webhook
- Create CI/CD pipeline

---

##  Author

Pranav Khade  
Cloud & DevOps Enthusiast  
