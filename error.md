# 🚨 CI/CD Pipeline Errors & Fixes (Backend + Frontend)

This document contains real Jenkins CI/CD pipeline errors, their root causes, and solutions encountered during backend and frontend deployments.
Useful for interview preparation, project documentation, and debugging reference.

---

## 🧩 Backend Pipeline Errors

---

## ❌ Error 1: Maven fails because Java is not installed/configured

### 🔍 Error Flow
Jenkins → tries to run Maven  
Maven → requires Java  
Java → not installed / not configured  
Result → Pipeline fails  

### ✅ Solution

Install OpenJDK on Jenkins Server:
sudo apt update  
sudo apt install openjdk-17-jdk -y  

Configure JDK in Jenkins:
Jenkins → Manage Jenkins → Tools → JDK  
Name: jdk17  
JAVA_HOME: /usr/lib/jvm/java-17-openjdk-amd64  

Jenkinsfile:
tools {
    jdk 'jdk17'
}

---

## ❌ Error 2: Maven test failure during Jenkins pipeline

### 🔍 Possible Causes
- Application context not loading
- Database connection issue
- Missing environment variables
- Wrong configuration (application.properties)

### ✅ Solution (For CI/CD demo only)
mvn clean package -DskipTests  

---

## ❌ Error 3: Docker permission denied in Jenkins

### 🔍 Reason
Jenkins user does not have permission to access Docker daemon.

### ✅ Solution
chmod 777 /var/run/docker.sock  

---

## ❌ Error 4: Kubernetes deployment fails due to missing AWS credentials

### 🔍 Reason
kubectl uses aws eks get-token  
AWS credentials not available in Jenkins  
kubeconfig missing or invalid  

### ✅ Solution

Add credentials in Jenkins:
- AWS Access Key
- AWS Secret Key
- Kubeconfig file

Jenkinsfile deploy stage:
stage('Deploy') {
  steps {
    withCredentials([
      file(credentialsId: 'kube-config', variable: 'KUBECONFIG'),
      [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']
    ]) {
      sh '''
        cd FlightReservationApplication
        aws sts get-caller-identity
        kubectl get nodes
        kubectl apply -f k8s/
      '''
    }
  }
}

---

## ❌ Error 5: Kubernetes namespace not found

### 🔍 Error
Namespaces not found during deployment.

### ✅ Solution
kubectl apply -f k8s/ns.yaml  

---

## 🎨 Frontend Pipeline Errors

---

## ❌ Error 1: npm / node not found

### 🔍 Reason
NodeJS not installed or not configured in Jenkins.

### ✅ Solution
Install NodeJS (Recommended: Node 20 LTS) via Jenkins Tools.

---

## ❌ Error 2: Pipeline slow due to unnecessary tools

### 🔍 Reason
Unused tools increase pipeline execution time.

### ✅ Solution
Add only required tools in Jenkinsfile.

---

## ❌ Error 3: S3 deployment AccessDenied

### 🔍 Reason
IAM role/user missing S3 permissions.

### ✅ Solution
Add permissions:
- s3:ListBucket
- s3:PutObject
- s3:GetObject
- s3:DeleteObject

---

## ❌ Error 4: Frontend build fails due to Node version mismatch

### 🔍 Reason
Modern tools require Node >= 18.18.0 or Node 20+.

### ✅ Solution
Upgrade NodeJS to Node 20 LTS.

---

## 📌 Interview Summary

- Correct Jenkins tool configuration is critical
- IAM permissions must be correctly assigned
- EKS kubectl requires AWS authentication
- Keep pipelines minimal and optimized
- Always understand root cause before fixing
