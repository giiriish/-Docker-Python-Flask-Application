# 🚀 Dockerized Python Flask Application

This project demonstrates how to containerize a simple Python Flask application using Docker.  
It ensures consistent environments, easy deployment, and fast scalability.

---

Step 1:

Create the files 

1:app.py
2:requirements.txt
3:Dockerfile

step 2:

Build the Docker Image : - docker build -t flask-image .

step 3:

Run the Container : - docker run -d -p 5000:5000 --name flask-container flask-image

<img width="1706" height="833" alt="Screenshot 2025-11-14 212514" src="https://github.com/user-attachments/assets/0ec4fe84-01fb-419c-ab6b-b1e690b7f665" />


Access the Application : - http://localhost:5000

<img width="775" height="472" alt="Screenshot 2025-11-14 212402" src="https://github.com/user-attachments/assets/7aa4c276-6121-43d2-adf7-5168f93fdb19" />

