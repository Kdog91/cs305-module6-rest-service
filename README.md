Project Overview

This project demonstrates secure software development practices by performing an OWASP Dependency Check on a Java Spring Boot REST service. The goal is to identify vulnerable third-party dependencies, suppress false positives safely, and verify that the system builds cleanly after configuration.

This project includes:

✔ Initial OWASP scan report (“Before Report”)

✔ Custom suppression.xml file to filter out known false positives

✔ Updated pom.xml with OWASP plugin + suppression rule

✔ Final OWASP scan report (“After Report”)

✔ Java REST service source code

🔍 What This Project Demonstrates
1. Vulnerability Detection

The OWASP plugin scans all dependencies and flags known CVEs (Common Vulnerabilities and Exposures).

2. Vulnerability Suppression

A custom suppression.xml file is used to suppress only verified false positives — not real security risks.

3. Secure Build Process

The Maven build runs successfully after:

Plugin integration

Suppression configuration

Code verification
