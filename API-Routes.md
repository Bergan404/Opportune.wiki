### **Authentication**

### **POST /api/auth/signup**

- Registers a new user
- **Request Body:** `{ name, email, password }`
- **Response:** `{ message: "User registered successfully" }`

### **POST /api/auth/login**

- Logs in a user and returns a token
- **Request Body:** `{ email, password }`
- **Response:** `{ token, user }`

### **Job Management**

### **GET /api/jobs**

- Retrieves all jobs for the authenticated user

### **POST /api/jobs**

- Adds a new job listing
- **Request Body:** `{ title, company, location, status, job_link }`

### **PATCH /api/jobs/:id**

- Updates a job listing
- **Request Body:** `{ status }`

### **DELETE /api/jobs/:id**

- Deletes a job listing

### **Chrome Extension Endpoint**

### **POST /api/jobs/extension**

- Allows the Chrome extension to send job data
- **Request Body:** `{ title, company, location, job_link }`