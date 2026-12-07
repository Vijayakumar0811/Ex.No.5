# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
### NAME: VIJAYAKUMAR S
### REG NO: 212224040359
## Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems using an AI-based API automation testing project. The experiment focuses on analysing how different prompting techniques influence the quality, accuracy, completeness, clarity, feasibility, and usefulness of AI-generated solutions.

## AI Tools Required

1. ChatGPT – For generating and evaluating responses using different prompting techniques.
2. Python – For implementing the API testing framework.
3. FastAPI – For developing API endpoints.
4. MongoDB Atlas – For storing project and testing information.
5. Postman – For testing and validating API requests and responses.

# EXPERIMENT OVERVIEW

In this experiment, an engineering problem is selected from the ongoing mini-project titled **"Next Generation AI Automation API for Testing Enterprise Integrity."**

The project focuses on automating REST API testing using OpenAPI specifications and Artificial Intelligence. Different prompting techniques are applied to the same engineering problem to observe how the quality of AI-generated solutions changes.

The generated responses are evaluated based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## Step 1 – Select the Engineering Problem

**Project Title:**

Next Generation AI Automation API for Testing Enterprise Integrity.

**Problem Statement:**

Traditional API testing requires developers and testers to manually create test cases, validate API responses, and identify security vulnerabilities. This process is time-consuming and may fail to identify certain boundary conditions, invalid inputs, and unexpected API behaviours.

The proposed system uses Artificial Intelligence and automation to analyse OpenAPI specifications, generate test cases, execute API requests, and validate responses automatically.

**Selected Engineering Scenario:**

Automated REST API testing using AI-generated test cases.

## Step 2 – Write the Base Prompt

**Base Prompt (Naive Prompt):**

"How can I automate API testing using Artificial Intelligence?"

**Generated Output:**

AI can be used to automate API testing by generating test cases, executing API requests, and validating responses. It can identify errors, detect invalid inputs, and help developers improve API quality. Python tools such as FastAPI and Postman can be used to support API testing.

## Step 3 – Apply Different Prompting Techniques

### Technique 1 – Straightforward Prompting

**Definition:**

Straightforward prompting provides a direct instruction to the AI model to generate a specific solution without additional examples or complex context.

**Prompt:**

"Suggest a method to automate REST API testing using Python and Artificial Intelligence. Explain how to generate test cases, execute API requests, validate responses, and identify errors."

**Generated Output:**

An AI-based API testing system can be developed using the following steps:

1. Upload the OpenAPI specification file.
2. Parse the specification to extract API endpoints, HTTP methods, parameters, and request schemas.
3. Generate valid and invalid test cases using predefined rules and AI.
4. Execute the generated test cases using Python HTTP libraries.
5. Compare actual API responses with expected results.
6. Identify errors such as incorrect status codes, invalid responses, and missing fields.
7. Generate a detailed testing report.

### Technique 2 – Role-Based Prompting

**Definition:**

Role-based prompting assigns a specific professional role to the AI model to generate responses from the perspective of an expert.

**Prompt:**

"Act as a senior API testing engineer with expertise in Python, FastAPI, REST APIs, and Artificial Intelligence. Design an automated API testing framework that reads OpenAPI specifications, generates positive and negative test cases, executes requests, and validates API responses. Explain the architecture and implementation steps."

**Generated Output:**

As a senior API testing engineer, I recommend developing a modular AI-powered API testing framework.

**Proposed Architecture:**

1. **Specification Parser:** Extracts API endpoints, methods, parameters, and schemas from OpenAPI documents.
2. **Test Case Generator:** Creates valid, invalid, and boundary-value test cases.
3. **AI Testing Engine:** Generates additional scenario-based test cases using an AI model.
4. **Execution Engine:** Sends HTTP requests to the target API.
5. **Validation Engine:** Checks status codes, response schemas, headers, and expected results.
6. **Report Generator:** Produces testing summaries and identifies failed test cases.

This architecture improves test coverage and reduces manual testing effort.

### Technique 3 – Few-Shot Prompting

**Definition:**

Few-shot prompting provides examples to the AI model so that it understands the expected output format and generates similar responses for new inputs.

**Prompt:**

"Generate API test cases based on the following examples.

Example 1:

API: POST /login

Input: Valid username and password.

Expected Output: HTTP 200 – Successful login.

Example 2:

API: POST /login

Input: Empty username and password.

Expected Output: HTTP 400 or 422 – Invalid input, depending on the API specification.

Example 3:

API: GET /users/10

Input: Non-existent user ID.

Expected Output: HTTP 404 – User not found, if specified by the API contract.

Now generate five test cases for a POST /register API, including valid input, missing fields, invalid email, duplicate email, and boundary-value input. Provide the input, expected result, and test category."

**Generated Output:**

| Test Case | Input | Expected Result | Category |
|---|---|---|---|
| TC01 | Valid name, email and password | Successful registration | Positive |
| TC02 | Missing email | Validation error | Negative |
| TC03 | Invalid email format | Validation error | Negative |
| TC04 | Existing email | Duplicate email error | Negative |
| TC05 | Password at minimum allowed length | Accepted if it satisfies the schema | Boundary |

### Technique 4 – Step-by-Step Prompting

**Definition:**

Step-by-step prompting instructs the AI model to organize a complex problem into smaller stages and provide a structured solution.

**Prompt:**

"Explain how to build an AI-based automated API testing system step by step. Start with OpenAPI specification parsing, then explain test case generation, API execution, response validation, security testing, and report generation. Include the technologies required for each stage."

**Generated Output:**

The automated API testing system can be implemented through the following stages:

**Step 1 – OpenAPI Specification Parsing**

Use Python to read the uploaded OpenAPI JSON file and extract endpoints, HTTP methods, parameters, and request schemas.

**Step 2 – Test Case Generation**

Generate positive, negative, and boundary-value test cases using schema-based rules and AI-generated scenarios.

**Step 3 – API Execution**

Use Python HTTP libraries to execute the generated test cases against the target API.

**Step 4 – Response Validation**

Compare actual API responses with expected responses by checking status codes, response structures, headers, and data types.

**Step 5 – Security Testing**

Check for common API security weaknesses, including improper authorization, invalid input handling, and sensitive information exposure.

**Step 6 – Report Generation**

Generate a report containing total test cases, passed tests, failed tests, detected issues, and execution results.

# Step 4 – Comparison and Evaluation of Responses

The responses generated using different prompting techniques are compared based on quality, accuracy, depth, clarity, and usefulness.

| Prompting Technique | Quality | Accuracy | Depth | Usefulness |
|---|---|---|---|---|
| Base Prompt | Medium | Medium | Low | Medium |
| Straightforward Prompting | Good | Good | Medium | Good |
| Role-Based Prompting | Very Good | Good | High | Very Good |
| Few-Shot Prompting | Very Good | Good | High | Very Good |
| Step-by-Step Prompting | Very Good | Good | Very High | Very Good |

# Step 5 – Analysis and Observations

1. The base prompt generated a general explanation but lacked technical implementation details.
2. Straightforward prompting generated a clear sequence of API testing activities.
3. Role-based prompting generated a more professional solution with a modular architecture.
4. Few-shot prompting generated structured API test cases by following the provided examples.
5. Step-by-step prompting provided a detailed implementation workflow covering the major components of the project.

**Overall Observation:**

The experiment shows that providing clear instructions, relevant context, examples, and structured requirements improves the usefulness and depth of AI-generated responses.

# Step 6 – Final Selected Prompting Technique

**Selected Technique: Role-Based Prompting combined with Step-by-Step Prompting.**

**Reason for Selection:**

Role-based prompting provides domain-specific technical guidance, while step-by-step prompting breaks the engineering problem into manageable implementation stages. Combining these techniques helps generate a practical and structured solution for the proposed API testing framework.

## Refined / Final Prompt

"Act as an expert AI and API automation testing engineer. I am developing a project titled 'Next Generation AI Automation API for Testing Enterprise Integrity' using Python, FastAPI, and MongoDB Atlas.

My objective is to develop an automated REST API testing framework that accepts OpenAPI specification files, extracts API endpoints and parameters, generates valid, invalid, and boundary-value test cases, executes API requests, and validates responses.

Provide a complete technical implementation plan in the following order:

1. System architecture and major components.
2. OpenAPI specification parsing.
3. Rule-based and AI-based test case generation.
4. API request execution.
5. Response validation.
6. Security testing and vulnerability identification.
7. Test result storage using MongoDB.
8. Automated report generation.

For every stage, suggest suitable Python libraries, explain its functionality, and provide implementation guidance. Ensure the proposed solution is modular, practical, and suitable for a student mini-project."

**Expected Output:**

The refined prompt should generate a comprehensive technical plan covering system architecture, implementation stages, suitable technologies, testing strategies, and validation methods.

# Step 7 – Engineering Validation

The proposed AI-generated solution can be validated using the following engineering checks:

| Validation Criteria | Validation Method |
|---|---|
| OpenAPI Parsing | Upload a valid OpenAPI JSON file and verify extracted endpoints |
| Test Case Generation | Verify positive, negative, and boundary test cases |
| API Execution | Execute test cases against a sample REST API |
| Response Validation | Compare actual responses with expected results |
| Security Testing | Test invalid inputs and authorization handling |
| Database Storage | Verify test results are stored correctly in MongoDB |
| Report Generation | Check whether passed and failed test cases are reported correctly |

**Validation Observation:**

The proposed framework provides a structured approach to automated API testing. Each module can be independently tested to verify its functionality. Actual performance and defect detection accuracy must be measured by executing the framework against test APIs.

# Conclusion

In this experiment, different prompting techniques were applied to a real-world engineering problem selected from the project titled "Next Generation AI Automation API for Testing Enterprise Integrity."

The experiment demonstrated that different prompting techniques produce different levels of response quality, accuracy, completeness, and technical depth. Straightforward prompting generated basic solutions, role-based prompting provided expert-oriented suggestions, few-shot prompting generated structured test cases, and step-by-step prompting provided a systematic implementation approach.

The comparison showed that combining role-based and step-by-step prompting is effective for obtaining detailed and practical engineering solutions.

# OUTPUT

The AI-generated responses for the selected API automation testing problem were obtained using ChatGPT. Different prompting techniques were compared, and a refined prompt was developed to generate a structured technical implementation plan.

# RESULT

Thus, different prompting techniques were successfully executed and compared for the selected engineering problem. The effectiveness of each technique was evaluated, and the most suitable prompting technique was selected for developing the proposed AI-based API automation testing framework.
