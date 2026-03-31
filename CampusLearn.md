## 1. Overview of Case Study

**CampusLearn** is a Learning Management System (LMS) for a university with:
- 25,000 students
- 1,200 academic staff

### Users
- Students → access materials, submit assignments, take exams
- Lecturers → upload content, grade, communicate
- Coordinators → track progress
- Admin → manage system

### Current Problems
- System is slow during peak times
- Video upload failures
- Unauthorized course access
- Missing assignment submissions
- No plagiarism detection


## 2. Requirements

### Functional Requirements
The system must:
- Allow students to access only enrolled courses
- Support uploading and downloading learning materials
- Allow assignment submission before deadlines
- Enable lecturers to grade and give feedback
- Provide messaging and announcements
- Detect plagiarism in submissions
- Provide student progress tracking and reports

### Quality Attributes 
1. **Performance**
   - Handle 20,000+ concurrent users
2. **Scalability**
   - Support automatic scaling during peak periods
3. **Reliability**
   - Ensure no data loss (e.g., submissions)
4. **Security**
   - Restrict access based on roles
5. **Availability**
   - System must be available at all times

## 3. Architecture Model 

**Architecture Style: Microservices Architecture**

### 3.1  Component Diagram (Conceptual)
Frontend (Web App)
↓
API Gateway
↓
Microservices:
- User Service
- Course Service
- Enrollment Service
- Content Service
- Assignment Service
- Grading Service
- Notification Service
- Analytics Service
↓
Database + Cloud Storage

### 3.2 Use Case Diagram

**Actors**
- Student
- Lecturer
- Coordinator
- Admin

**Use Cases**
- Login
- View Course
- Upload Content
- Submit Assignment
- Grade Assignment
- View Progress
- Send Message

## 4. Architectural Tactics

To achieve the defined quality attributes, the following architectural tactics have been applied:

### 4.1 Tactics for Performance
* **Introduce Caching:** Implemented **Redis caching** for frequently accessed data such as course lists and announcements to reduce database load and improve response time.
* **Use Load Balancing:** A **Load Balancer** distributes incoming traffic across multiple servers to prevent overload during peak periods (e.g., semester start and exams).
* **Use Content Delivery Network (CDN):** Static content, such as videos and files are delivered via CDN to reduce latency and improve user experience.

### 4.2 Tactics for Scalability
* **Scale Out (Horizontal Scaling):** The system is deployed using cloud infrastructure with **auto-scaling**, allowing new instances to be added automatically when user demand increases.
* **Decouple Services:** Microservices architecture allows each service (e.g., assignment, content) to scale independently based on workload.

### 4.3 Tactics for Reliability
* **Introduce Asynchronous Processing:** A **Message Queue (Kafka/RabbitMQ)** is used for handling assignment submissions and background tasks, ensuring operations are not lost even if a service fails.
* **Ensure Data Persistence:** Database transactions are used to guarantee that submissions are fully saved before confirmation is returned to users.
* **Backup and Recovery:** Regular backups are implemented to prevent data loss.

### 4.4 Tactics for Security
* **Authenticate Users:** Implemented **JWT-based Authentication** to ensure that all users (students, lecturers, admins) are securely verified before accessing the system.
* **Authorize Users:** Implemented **Role-Based Access Control (RBAC)** to restrict access based on user roles. Students can only access enrolled courses, while lecturers and administrators have different levels of permissions.

### 4.5 Tactics for Availability
* **Failover Mechanism:** Multiple service instances are deployed so that if one instance fails, another can immediately take over.
* **Health Monitoring:** System health checks and monitoring tools are used to detect failures and trigger recovery processes.

### 4.6 Tactics for Auditability
* **Record Actions (Audit Trail):** All critical actions, such as login, assignment submission, grading, and content uploads, are logged in an **Audit Logging Service**.
* **Immutable Logs:** Logs are stored in an append-only format to ensure data integrity and support auditing and investigation.


## 5. Mapping Problems to Solutions

| Problem | Architectural Solution |
|--------|----------------------|
| System slow | Load Balancer + Caching + Auto Scaling |
| Upload failures | CDN + Cloud Storage |
| Unauthorized access | RBAC + JWT |
| Missing submissions | Message Queue + Transactions |
  

## 6. Technical Decisions 

- **Frontend**: React → for a responsive and modern user interface  
- **Backend**: Node.js / Spring Boot → for scalable backend services
- **Database**: PostgreSQL → for reliable and consistent data storage  
- **Storage**: AWS S3 → for handling large file storage (videos, submissions) 
- **Cache**: Redis → for caching to improve performance  
- **Queue**: Kafka / RabbitMQ → for asynchronous processing and reliability  
- **Deployment**: Docker + Kubernetes → for scalable and fault-tolerant deployment  

