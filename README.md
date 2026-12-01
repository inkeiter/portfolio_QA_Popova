# 🧪 QA Engineer Portfolio | Functional & API Testing

> 🇷🇺 Русская версия: [README.ru.md](README.ru.md)

Hi! I'm a junior QA Engineer with 6 months of commercial experience testing web services. This repository collects my hands-on work in test design, API testing, and UI + API test automation, including the use of AI tools.

## 🛠 Skills

**Testing:** functional, regression, and acceptance testing; test design techniques (equivalence partitioning, boundary value analysis); test cases, checklists, defect reports  
**API:** REST API testing with Postman (environments, variables, test scripts) and Swagger; browser DevTools; Proxyman (basics)  
**Tools:** Jira, Confluence  
**Data:** SQL (PostgreSQL), simple queries to verify data correctness  
**Automation:** Java (Selenide, RestAssured, JUnit 5, Gradle), Python (Playwright)  
**AI tools:** ChatGPT and Claude Code for writing SQL queries and generating simple automated tests

## 📂 Projects

**1. E2E Tests (UI + API) for a Banking Application**
*   **Stack:** Java 11, Selenide, RestAssured, JUnit 5, JavaFaker, Gradle, CI (AppVeyor)
*   **Description:** An end-to-end test suite that covers the user interface (UI) and the API within single scenarios.
*   **Key features:**
    *   Page Object pattern
    *   Valid random test data for forms generated with JavaFaker (no hardcoded values)
    *   Continuous integration with AppVeyor: tests run automatically in headless mode on every commit
*   🔗 [View code on GitHub](https://github.com/inkeiter/e2e-testing-java-selenide)

**2. QA Documentation**
*   **Stack:** Jira (bug report format), Markdown, ISTQB terminology
*   **Description:** Manual testing artifacts that show requirements analysis, test design, and clear documentation.
*   **Key features:**
    *   Structured test cases with steps, test data, and expected results
    *   Checklists for functional testing of web forms (positive and negative scenarios)
    *   Sample defect reports in Jira format with severity, priority, and steps to reproduce
*   🔗 [View documentation on GitHub](https://github.com/inkeiter/qa-documentation)

**3. API Testing with Postman**
*   **Stack:** Postman (collection, environment, test scripts, Collection Runner), Swagger
*   **Description:** A parameterized collection for a training ticket management service: authentication, queues, and the full ticket lifecycle, plus negative scenarios.
*   **Key features:**
    *   Token and ticket id are saved by test scripts and reused across requests
    *   Checks for status codes, response content, and the created ticket in the list
    *   Negative scenarios: invalid credentials, request without token, non-existent ticket
*   🔗 [View project on GitHub](https://github.com/inkeiter/postman-api-portfolio)

**4. AI-Assisted E2E Testing (Playwright + ChatGPT/Claude)**
*   **Stack:** Python, Playwright, LLMs (ChatGPT, Claude)
*   **Description:** A pet project exploring how generative AI can speed up test automation.
*   **Key features:**
    *   Writing prompts to generate E2E tests
    *   Running the generated code and debugging errors, both in the AI output and in the test itself
    *   Learning Playwright from scratch with the help of AI tools
*   🔗 [View code on GitHub](https://github.com/inkeiter/saucedemo-ai-e2e)

## 🔗 About me

**Experience:** 6 months of commercial QA on web services (client-server architecture, API)  
**English:** reading technical documentation (B1–B2)  
**LinkedIn:** [linkedin.com/in/ekaterina-popova-94ab30423](https://www.linkedin.com/in/ekaterina-popova-94ab30423)  
**Telegram:** [@keiterin](https://t.me/keiterin)
