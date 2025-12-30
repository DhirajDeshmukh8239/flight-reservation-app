# Flight Reservation System
---
## Steps to deploy Application
1. Clone this repository
```shell
git clone https://github.com/shubhamkalsait/Flight-reservation.git
```

2. Install Mysql Server and create database
```shell
apt update -y
apt install mysql-server -y
mysql_secure_installation
mysql -uroot -p
>> create user linux identified by "Redhat";
>> grant all privileges on *.* to linux;
>> flush privileges;
>> create flightdb;
>> exit
```

3. Deploy Backend
```shell
cd Flight-reservation
cd FlightReservationSystem
apt install openjdk-17-jdk -y
apt install maven -y
export DATASOURCE_URL="jdbc:mysql://localhost:3306/flightdb"
export DATASOURCE_USER="linux"
export DATASOURCE_PASSWORD="Redhat"
export FRONTEND_URL="http://localhost:80"
mvn clean package
java -jar target/flight*.jar
```

4. Deploy Frontend (open new tab)
```shell
cd Flight-reservation
cd frontend
apt install nodejs npm -y
export VITE_API_URL=http://localhost:8080
npm install
npm run build
apt install apache2 -y
cp dist/* /var/www/html/
systemctl start apache2
```

----




# $${\color{blue}\textbf {Project-Flight-Reservation 3-Tier}}$$

### ✅ Step 1: Create infrastructure using terraform modules
- Refer repo
- Change main.tf instance-type
- Change S3 main.tf bucket-name
```
https://github.com/DhirajDeshmukh8239/cbz-three-tier-infra
```
---

### ✅ Step 2:  Create Jenkin Server
- c7 large instance-type
- ubuntu
- 8080 port

Install Jenkin

```
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```

```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

---

### ✅ Step 3: Create SonarQube Server
- ubuntu
- c7 large instance-type
- 9000 port

```
sudo apt update -y
```

```
sudo apt install openjdk-17-jdk -y
java -version
```


```
sudo useradd -m -d /opt/sonarqube sonarqube
```
```
sudo passwd sonarqube
```
- password:admin


```
cd /opt
```
```
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.3.79811.zip
```
```
sudo apt install unzip -y
```
```
sudo unzip sonarqube-9.9.3.79811.zip
```
```
sudo chown -R sonarqube:sonarqube sonarqube-9.9.3.79811
```

```
sudo nano /opt/sonarqube-9.9.3.79811/conf/sonar.properties
```
- sonar.web.host=0.0.0.0

```
cd /opt/sonarqube-9.9.3.79811/bin/linux-x86-64
```
```
su sonarqube
```
- password: admin

```
./sonar.sh start
```
```
./sonar.sh status
```

---

### ✅ Step 4: Open Jenkin UI:  ip:8080
- Install Suggested Plugins

---

### ✅ Step 5: On Jenkin Server

Install Docker

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
systemctl start docker
```

---

Install kubectl

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

```
chmod +x kubectl
mkdir -p ~/.local/bin
mv ./kubectl ~/.local/bin/kubectl
```

```
kubectl version --client
```

---

Install maven 

```
apt install maven -y
```
---

 Install AWS ClI

 ```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```

```
sudo -i
```

```
aws configure
```

```
aws eks update-kubeconfig --name cbz-cluster-dev --region eu-west-2
```
- Change cluster name and region


copy kubeconfig to jenkins user
```
cp -rf ~/.kube /var/lib/jenkins/
```


allow jenkins to use kubeconfig 
```
chown jenkins -R /var/lib/jenkins/.kube
```

---

### ✅ Step 6: In Jenkin UI Install Plugin

- Pipeline: Stage View
- Pipeline: Declarative Agent API
- Pipeline: GitHub
- Pipeline: REST API
- Maven Integration
- NodeJS
- Eclipse Temurin Installer
- Docker 4+ bees
- Kubernetes CLI
- SonarQube Scanner

---

## ✅ Step 7: In Jenkin UI 

Build Tools
- JDK17
- Maven
- Docker
- kubectl

Configure Credentials
- Docker Registry credentials (ID: 'docker-cred')
- SonarQube token (ID: 'sonar-cred')
- Text file(ID: 'kube-config')   
- aws credential(ID: 'aws-cred')

<img width="1869" height="700" alt="Screenshot 2025-12-29 122010" src="https://github.com/user-attachments/assets/2c50d457-472e-4077-95fd-3dd5b8bf80c7" />



Manage Jenkins > Configure System
- Add SonarQube server configuration:
- Name: sonar
- Server URL: http://your-sonarqube-server:9000
- Authentication token: sonar-cred

---

## ✅ Step 8: Pipeline Backend

Sir Given
- Change dockername
```
pipeline{
    agent any 
    stages{
        stage('Code-pull'){
            steps{
                git branch: 'main', url: 'https://github.com/mayurmwagh/flight-reservation-app.git'
            }
        }
        stage('Code-build'){
            steps{
                sh '''
                cd FlightReservationApplication
                mvn clean package
                '''
            }
        }
        stage('QA-TEST'){
            steps{
                withSonarQubeEnv(installationName:'sonar', credentialsId: 'Sonar-token') {
                    sh '''
                        cd FlightReservationApplication
                        mvn sonar:sonar -Dsonar.projectKey=flight-reservation
                    '''
                }
            }
            
        }
        stage('Docker-build'){
            steps{
                sh '''
                    cd FlightReservationApplication
                    docker build . -t dhirajdeshmukh8239/flightreservation-new:latest
                '''
            }
        }
        stage('Deploy'){
            steps{
                sh '''
                    cd FlightReservationApplication
                    kubectl apply -f k8s/
                '''
            }
        }
    }
}
```


We created
```
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven'
        dockerTool 'Docker'
    }

    stages {
        stage('Code-pull') {
            steps {
                git branch: 'main', url: 'https://github.com/mayurmwagh/flight-reservation-app.git'
            }
        }

        stage('Code-build') {
            steps {
                sh '''
                    cd FlightReservationApplication
                    mvn clean package -DskipTests
                '''
            }
        }

        stage('QA-TEST') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''
                        cd FlightReservationApplication
                        mvn sonar:sonar -Dsonar.projectKey=flight-reservation
                    '''
                }
            }
        }

        stage('Docker-build') {
            steps {
                sh '''
                    cd FlightReservationApplication
                    docker build -t dhirajdeshmukh8239/flightreservation-new:latest .
                '''
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    file(credentialsId: 'kube-config', variable: 'KUBECONFIG'),
                    [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-cred']
                ]) {
                    sh '''
                        cd FlightReservationApplication
                        kubectl get nodes
                        kubectl apply -f k8s/ns.yaml
                    '''
                }
            }
        }
    }
}
```
---

## ✅ Step 9: After Backned created add database endpoint in application.properties and .env and src/main/resource/application.properties of backned

---

## ✅ Step 10: For frontend

Configure Tools
- NodeJS (version 18.x)

- Change Bucket name of pipeline

```
pipeline{
    agent any
    stages{
        stage('code-pull'){
            steps{
                git branch: 'main', url: 'https://github.com/mayurmwagh/flight-reservation-app.git'
            }
        }
        stage('build'){
            steps{
                sh '''
                    cd frontend
                    npm install
                    npm run build
                '''
            }
        }
        stage('Deploy'){
            steps{
                sh '''
                    cd frontend
                    aws s3 sync dist/ s3://cbdffssdz-front12end-project-bux/
                '''
            }
        }
    }
}
```
- Add tools
----

## ✅ Step 11: Frontend Pipeline Build then Add bucket policy to bucket

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::your-bucket-name/*"
        }
    ]
}
```
---

## ✅ Step 12: Check static website of bucket
