# Week-03-Advanced-Security-Analysis-OWASP-Juice-shop
# Objective

The objective of this implementation is to improve application security by:

- Logging user activities such as search requests, login success, and login failure.
- Capturing full request details for security analysis.
- Storing logs in structured JSON format.
- Detecting potential XSS and SQL injection attempts.

---

# Basic Penetration Testing

Basic penetration testing was performed using Nmap and browser-based testing to identify possible vulnerabilities in the application.
<img width="830" height="482" alt="image" src="https://github.com/user-attachments/assets/4a13e1e0-1fd5-4743-99cf-a4a9b77884b2" />


## Security Observation

- Only one port was open.
- Most ports were closed.
- Security headers were enabled.
- The web application was reachable.

---

# Logging Using Winston

The Winston logging library was implemented for monitoring security events.

## Purpose of Logging

- Detect suspicious activities.
- Store attack attempts.
- Record failed login attempts.
- Monitor search requests.

## Winston Logger Configuration

```ts
import * as winston from 'winston'

export default winston.createLogger({
  level: 'info',

  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),

  transports: [

    new winston.transports.Console({
      level: process.env.NODE_ENV === 'test'
        ? 'error'
        : 'info'
    }),

    new winston.transports.File({
      filename: 'security.log',
      level: 'info'
    })
  ]
}) 
```
# Security Checklist

## Best Practices

- Validate all inputs before processing user data.
- Use HTTPS for secure data transmission.
- Hash and salt passwords before storing them in the database.
- Prevent XSS and injection attacks through input sanitization.
- Log suspicious activities and failed login attempts.
- Use secure authentication and authorization methods.
- Restrict unnecessary open ports and services.
- Store logs securely for monitoring and investigation.
- Use strong password policies for user accounts.
