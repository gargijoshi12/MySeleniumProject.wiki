Static code analysis is a method of examining and evaluating source code without executing it, using automated tools to detect bugs, security vulnerabilities, coding-standard violations, and maintainability issues. These tools parse code and apply configurable rules, patterns, and heuristics to produce actionable findings early in the development lifecycle, supporting code reviews, continuous integration, and other Code Quality Practices.    
 - Early defect detection (before runtime or deployment)  
 - Rule-based checks with configurable and custom rulesets  
 - Security vulnerability identification (e.g., OWASP-related issues)  
 - Style and convention enforcement to maintain consistency  
 - Semantic, control-flow, and data-flow analysis for deeper checks  
 - Integration with IDEs, CI/CD pipelines, and version control  
 - Scalability for large codebases and incremental analysis  
 - Reporting, dashboards, and actionable remediation guidance  
 - False-positive management and suppression mechanisms  
 - Multi-language and framework support (via plugins or built-in analyzers)
Rule-Based Checks: Analyzers compare your code against a set of predefined "rules" (e.g., "Variables must be camelCase" or "Never use eval()").

Category | Description | Example
-- | -- | --
Bugs | Logical errors that will cause a crash or wrong result. | Null pointer dereference, infinite loops.
Style/Conventions | Consistency issues that make code hard to read. | Indentation errors, missing semicolons.
Security | Vulnerabilities that could be exploited. | Hardcoded passwords, SQL injection risks.
Maintainability | "Code Smells" that make future changes difficult. | Functions that are too long, "Dead" (unused) code.

## 3. Running Tools & Interpreting Output
You can run these tools in two main ways:
In the IDE: Extensions like ESLint (JS), SonarLint (General), or SpotBugs (Java) underline issues in red/yellow as you type.
Via CLI/Reports: Tools like SonarQube generate a dashboard.
The "Quality Gate": A pass/fail summary based on your team's standards.3. Running Tools & Interpreting Output
You can run these tools in two main ways:
In the IDE: Extensions like ESLint (JS), SonarLint (General), or SpotBugs (Java) underline issues in red/yellow as you type.
Via CLI/Reports: Tools like SonarQube generate a dashboard.
The "Quality Gate": A pass/fail summary based on your team's standards.

5. Supporting Code Reviews
Static analysis should be your first line of defense in a Pull Request (PR): 
Automate the "Boring" Stuff: Don't waste human time pointing out missing spaces or naming conventions; let the tool do it.
Focus on Logic: Humans should review intent and architecture, while the report handles syntax and security patterns.
Remediation Path: Good reports (like SonarQube) provide "Why is this an issue?" sections—use these to learn the "why" behind the fix.