# CS 305 Portfolio Reflection – Artemis Financial

## Project Overview

Artemis Financial is a financial services company that provides financial-planning services. The company needed assistance identifying security vulnerabilities in its software application and improving the protection of sensitive customer and financial information. My role was to evaluate the existing application, identify security weaknesses, analyze third-party dependencies, and recommend mitigation strategies to improve the application's overall security.

## Reflection

### 1. Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

My client was Artemis Financial, a financial services company that needed improvements to the security of its software application. The primary concern was identifying vulnerabilities that could expose sensitive customer information, compromise financial data, or interrupt access to its services. The company needed its application to support secure communications, protect customer information, and reduce risks associated with external threats and vulnerable software dependencies.

### 2. What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

I did well identifying security weaknesses through manual code reviews and automated dependency analysis. I used OWASP Dependency-Check to examine third-party libraries and identify known vulnerabilities. My assessment identified nine manual security findings and 11 vulnerable dependencies through automated scanning. The scan also reported 252 vulnerability matches, which helped demonstrate the importance of monitoring outdated and vulnerable software components.

Coding securely is important because vulnerabilities can expose sensitive information, allow unauthorized access, and create opportunities for financial fraud or service disruptions. Strong software security protects customers, reduces financial and legal risks, preserves a company's reputation, and builds customer trust. It also helps organizations maintain reliable business operations.

### 3. Which part of the vulnerability assessment was challenging or helpful to you?

One of the most helpful parts of the assessment was learning how to combine manual code reviews with automated vulnerability scanning. Understanding the Dependency-Check results and interpreting CVE information was challenging because identifying a vulnerability is only the first step. It is also necessary to understand its severity, potential impact, and appropriate mitigation. This experience helped me understand how vulnerabilities in third-party dependencies can affect an entire application.

### 4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I identified several ways to increase layers of security, including stronger authentication and authorization, secure communications through TLS, improved input validation, better database credential management, and dependency updates. I also recommended protecting sensitive information through encryption and improving error handling to prevent unnecessary information disclosure.

In the future, I would continue using tools such as OWASP Dependency-Check, manual code reviews, and the National Vulnerability Database (NVD). I would prioritize vulnerabilities based on severity, exploitability, potential business impact, and the availability of appropriate patches or mitigation techniques.

### 5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

During this vulnerability assessment, I evaluated the existing application and documented security weaknesses and recommended corrections rather than claiming that all identified vulnerabilities had already been fixed. Maintaining functionality while improving security is important because security changes should not interfere with the application's intended operations. After remediation, I would use unit testing, integration testing, manual security testing, and additional OWASP Dependency-Check scans to identify potential issues or newly introduced vulnerabilities. Comparing scan results before and after changes would help verify that security improvements were effective.

### 6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Some of the most useful tools and resources I worked with included Java, Maven, OWASP Dependency-Check, the National Vulnerability Database, and secure coding documentation. I also gained experience with dependency management, CVE research, vulnerability identification, input validation, database security, encryption, and secure error handling. These resources and practices will be valuable in future software development projects because they encourage security to be considered throughout the development process rather than added after an application is completed.

### 7. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I would include my completed Artemis Financial Vulnerability Assessment Report in my professional portfolio. It demonstrates my ability to examine an existing application, identify software vulnerabilities, interpret automated security scan results, research CVEs, and recommend appropriate mitigation strategies. I could also discuss the nine manual security findings and dependency analysis to demonstrate my understanding of application security, vulnerability assessment, and secure software development practices. This project provides a practical example of my developing technical skills and ability to evaluate software security risks.
