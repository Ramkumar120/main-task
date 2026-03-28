🚀 **Node.js App Deployment**

🔗 Live URL:  
      http://my-clb-230283161.us-east-1.elb.amazonaws.com/


---

📌** Overview**

This project demonstrates deployment of a simple Node.js application using Docker on AWS EC2, exposed via a Load Balancer.

---

🏗️ **Architecture:**

User → Load Balancer → EC2 → Docker Container → Node.js App

---

⚙️ **Setup Details**

1. Server

- AWS EC2 (Ubuntu)
- Security Groups configured for HTTP access

2. Application:

- Node.js app running on port 5006

3. Containerization:

- Docker used to build and run the application
- Image pushed to Docker Hub

4. Deployment:

- Docker container running on EC2
- Port mapping: 5006 → 5006

5. Load Balancer

- Classic Load Balancer
- Listener: 80 → 5006
- Health check configured

---

🔄 **CI/CD Pipeline:**

- Jenkins pipeline used
- Steps:
  - Code checkout
  - Install dependencies
  - Docker build & push
  - Trivy security scan
  - Container deployment

---

🛠️ **How to Run Locally**

         git clone https://github.com/Ramkumar120/main-task.git 
         cd main-task 
         npm install 
         npm start 

---

🐳 **Docker Commands**

        docker build -t ramkumar1999/my-nodejs:v1.0 . 
        docker run -d -p 5006:5006 ramkumar1999/my-nodejs:v1.0 

---

⚠️ **Notes**

- Current deployment uses a simple container replacement strategy
- This may cause minimal downtime
- In production, blue-green or rolling deployments can be used to avoid downtime

---
