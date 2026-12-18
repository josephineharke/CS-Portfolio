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


# CS 210 Portfolio Reflection – Corner Grocer

## Project Overview

For my CS 210 Project Three, I developed a C++ grocery-tracking application for a fictional business called Corner Grocer. The purpose of the program was to analyze daily purchase records and determine how frequently individual grocery items were purchased. This information would help the business make better decisions about product placement and store organization.

The program uses a GroceryTracker class and a map to store item names and their purchase frequencies. It provides a menu that allows users to search for individual items, display all item frequencies, view a text-based histogram, and exit the application. The program also automatically creates a frequency.dat backup file containing the collected item counts.

## Reflection

### 1. Summarize the project and what problem it was solving.

The Corner Grocer project involved developing a grocery-tracking program that could process a text file containing daily purchase records. The business needed a way to identify which products were purchased most frequently so it could make informed decisions about organizing its produce section. I created a C++ application that reads the input file, counts each item's occurrences, and displays the results through a user-friendly menu. It also generates a backup file to preserve the frequency information.

### 2. What did you do particularly well?

I did particularly well organizing the program using object-oriented programming and implementing a map to efficiently track item frequencies. I also successfully developed the different menu options, including individual item searches, frequency reports, and a visual histogram. I made sure to test the functionality using the provided grocery input file. For example, searching for Cranberries correctly returned a frequency of 10. The program also displayed all 20 item categories and generated the frequency.dat output file successfully.

### 3. Where could you enhance your code? How would these improvements make your code more efficient, secure, and so on?

One area where I could improve my code is expanding input validation and error handling. Although the program handles invalid menu selections and nonnumeric entries, I could further improve how it handles missing input files, unexpected formatting, and searches with inconsistent capitalization. I could also make the search functionality case-insensitive to provide a better user experience. These improvements would make the application more reliable, easier to use, and better prepared for unexpected input.

### 4. Which pieces of the code did you find most challenging to write, and how did you overcome this? What tools or resources are you adding to your support network?

One of the more challenging parts of this project was working with maps and file input/output in C++. Understanding how to read data from a text file, organize it into key-value pairs, and retrieve accurate frequency counts required careful attention to syntax and program structure. I overcame these challenges by reviewing course materials, researching C++ concepts, and testing the program repeatedly in Visual Studio and Codio. Moving forward, I plan to continue using zyBooks, Microsoft Visual Studio, C++ documentation, and debugging tools as resources when working through more complex programming problems.

### 5. What skills from this project will be particularly transferable to other projects or course work?

Several skills from this project will be useful in future programming assignments and professional development. These include object-oriented programming, creating and using classes, working with maps and other data structures, reading and writing files, implementing menus, and validating user input. I also gained more experience troubleshooting errors and testing applications to ensure they function as expected. These skills will be especially useful when developing larger applications that involve processing, organizing, and analyzing data.

### 6. How did you make this program maintainable, readable, and adaptable?

I focused on maintainability by organizing related functionality into a GroceryTracker class with separate public methods and private data. This helped keep the program organized and made individual functions easier to understand and modify. I also used descriptive variable and function names, inline comments, and a consistent structure. Using a map allowed the program to efficiently track additional grocery items without requiring major changes to the underlying code. Separating the program's functionality into methods also makes it easier to expand the application with additional features in the future.
