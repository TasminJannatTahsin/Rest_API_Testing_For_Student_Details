# 🧪 REST API Testing – Student Details

A Postman-based **REST API Testing** project for testing Student Details API functionality using collections, environment variables, JavaScript assertions, and Newman HTML reporting.

## 🎯 Project Objective

The objective of this project is to validate Student Details API workflows and verify that the API returns the expected status codes, response data, and messages.

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| 🧪 Postman | API request creation and testing |
| 🌐 REST API | System under test |
| 🟨 JavaScript | Test scripts and assertions |
| 🚀 Newman | Command-line execution |
| 📊 HTML Extra Reporter | Test execution reporting |
| 📄 JSON | API request/response format |

## 📂 Project Files

The project contains the following files:

```text
Rest_API_Testing_For_Student_Details/
│
├── CollectionForAPITesting.postman_collection.json
├── EnvironmentForAPITesting.postman_environment.json
├── Report_Student_Details.html
├── Report_Student_Details.png
└── README.md
```

### 📄 Postman Collection

```text
CollectionForAPITesting.postman_collection.json
```

Contains the API requests, test scripts, and assertions used for Student Details API testing.

### 🌍 Postman Environment

```text
EnvironmentForAPITesting.postman_environment.json
```

Contains reusable variables used by the collection, such as the base URL and other request data.

### 📊 Newman HTML Report

```text
Report_Student_Details.html
```

Contains the detailed results of the Newman test execution.

### 🖼️ Newman Report Screenshot

```text
Report_Student_Details.png
```

A screenshot/image version of the test execution report.

## 🔄 API Testing Flow

```text
Postman Collection
       ↓
Environment Variables
       ↓
Send API Request
       ↓
Receive Response
       ↓
JavaScript Assertions
       ↓
Pass / Fail Result
       ↓
Newman HTML Report
```

## ▶️ How to Run in Postman

### 1. Import the Collection

1. Open **Postman**.
2. Click **Import**.
3. Select:

```text
CollectionForAPITesting.postman_collection.json
```

4. Click **Import**.

### 2. Import the Environment

1. Click **Import**.
2. Select:

```text
EnvironmentForAPITesting.postman_environment.json
```

3. Click **Import**.
4. Select the imported environment from the environment dropdown.

### 3. Run the Collection

1. Go to **Collections**.
2. Open the imported collection.
3. Click **Run**.
4. Select the required requests.
5. Select the correct environment.
6. Click **Run Collection**.

Postman will execute the requests and display the request results and test assertions.

## 🧪 Test Assertions

The project can validate:

- ✅ HTTP status codes
- ✅ Response body
- ✅ Required JSON properties
- ✅ Data types
- ✅ Expected response values
- ✅ Response time
- ✅ API messages

Example:

```javascript
pm.test("Verify status code is 200", function () {
    pm.response.to.have.status(200);
});
```

Example property validation:

```javascript
pm.test("Verify student ID exists", function () {
    const responseBody = pm.response.json();

    pm.expect(responseBody).to.have.property("id");
});
```

## 🚀 Run with Newman

Newman can execute the exported Postman collection from Command Prompt.

### Install Newman

```bash
npm install -g newman
```

### Check Newman

```bash
newman -v
```

### Run Collection with Environment

```bash
newman run CollectionForAPITesting.postman_collection.json -e EnvironmentForAPITesting.postman_environment.json
```

Where:

- `newman run` → executes the Postman collection
- `-e` → specifies the Postman environment
- `CollectionForAPITesting.postman_collection.json` → collection file
- `EnvironmentForAPITesting.postman_environment.json` → environment file

## 📈 Generate Newman HTML Report

Install the HTML Extra reporter:

```bash
npm install -g newman-reporter-htmlextra
```

Generate the report:

```bash
newman run CollectionForAPITesting.postman_collection.json -e EnvironmentForAPITesting.postman_environment.json -r htmlextra --reporter-htmlextra-export Report_Student_Details.html
```

The generated report can be opened in a web browser to review requests, assertions, failures, response times, and execution details.


## 📊 Reporting

The project provides two report formats:

- 🌐 `Report_Student_Details.html` — interactive Newman HTML report
- 🖼️ `Report_Student_Details.png` — screenshot of the report

## 📌 Key Learning Outcomes

This project demonstrates practical knowledge of:

- REST API testing
- Postman collections
- Postman environments
- HTTP methods
- JavaScript test scripts
- API assertions
- Response validation
- Newman execution
- HTML test reporting
- API testing project organization

## 👨‍💻 Author

**Tasmin Jannat Tahsin**

---

⭐ **REST API Testing project for practicing and demonstrating API testing skills with Postman and Newman.**
