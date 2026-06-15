 Contact Form Web Application

 Project Overview

This project is a simple Full Stack Web Application developed using **HTML, CSS, Java, and Spring Boot**.

The application contains a modern landing page with a contact form where users can enter their name, email address, and message. The submitted data is sent to a Spring Boot backend and displayed in the console.

 Features

* Responsive landing page
* Contact form with:

  * Name field
  * Email field
  * Message field
  * Submit button
* Spring Boot backend
* Handles POST requests
* Displays submitted form data in the console

 Technologies Used

Frontend

* HTML5
* CSS3

 Backend

* Java
* Spring Boot
* Maven

Project Structure

contactform
│
├── pom.xml
├── mvnw
├── mvnw.cmd
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com/example/contactform
│   │   │       ├── ContactformApplication.java
│   │   │       └── ContactController.java
│   │   │
│   │   └── resources
│   │       └── static
│   │           ├── index.html
│   │           └── style.css
│   │
│   └── test
│
└── README.md
How to Run the Project
 Prerequisites
* Java JDK 17 or higher
* VS Code or IntelliJ IDEA
Steps
1. Clone the repository
git clone <repository-url>
2. Navigate to the project directory
cd contactform
3. Run the application
./mvnw spring-boot:run
For Windows:
.\mvnw.cmd spring-boot:run
4. Open the browser
http://localhost:8080

Testing
1. Enter Name, Email, and Message.
2. Click the Submit button.
3. Check the terminal/console for the submitted data.

Example Output:

Name: John
Email: john@example.com
Message: Hello

Learning Outcomes

* Understanding HTML forms
* Styling webpages using CSS
* Creating REST controllers in Spring Boot
* Handling POST requests
* Connecting frontend and backend components
* Understanding the full-stack development workflow

Author

KAVIYA A
MAINCRAFTS TECHNOLOGY
Java Full Stack Web Development Internship Project
