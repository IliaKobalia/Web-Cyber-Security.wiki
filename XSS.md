# XSS (Cross-Site Scripting)

## Introduction

**Cross-Site Scripting (XSS)** is a vulnerability in web applications that allows attackers to inject malicious code, typically JavaScript, into web pages viewed by other users. Unlike SQL injection, which targets the server, XSS targets end-users and their browsers. It is one of the most common vulnerabilities in web applications.

## Types of XSS

There are several types of XSS attacks, which differ in how and where the malicious code is injected.

1. **Stored XSS**:  
   The malicious script is stored on the server (e.g., in a database or another data store) and executed every time the page with that script is loaded by a user.

   **Example**: If an application allows users to submit comments and it doesn't filter or escape HTML content, an attacker can submit a comment with JavaScript that will run every time someone views the comment.

2. **Reflected XSS**:  
   The malicious code is reflected in the server's response immediately after sending the request. The script isn't stored but executed through manipulation of the URL or query parameters.

   **Example**: An attacker sends a link with malicious code in a URL parameter. When the user clicks on this link, the server reflects and executes the code.

3. **DOM-based XSS**:  
   The malicious code is executed via manipulation of the DOM (Document Object Model) on the client-side, without sending it back to the server.

   **Example**: An attacker can inject a script that manipulates the DOM elements on the page in the user's browser.

## How XSS Works

The malicious code in an XSS attack typically consists of JavaScript that can perform various actions such as:
- Stealing cookies.
- Hijacking user sessions.
- Modifying page content.
- Redirecting users to fake websites.

Here’s an example of a simple XSS:

```html
<script>alert('XSS Attack!');</script>
```

An attacker might insert this code into an input field that will be rendered on the page without escaping. When the page loads in the victim’s browser, the code gets executed, displaying a pop-up with the message.


## How to Prevent XSS

Preventing XSS is a multi-step process, involving the following key measures:

1. **Escape User Input**:  
Before displaying user-provided data on a webpage, ensure that special characters like `<`, `>`, `"`, `'`, and others are escaped so that the browser does not interpret them as HTML or JavaScript.

   For instance, if a user inputs:
   ```html
   <script>alert('XSS Attack');</script>

   // The application should render it as:
   &lt;script&gt;alert('XSS Attack');&lt;/script&gt;
   ```

2. **Use Content Security Policy (CSP):**:  
CSP is a security mechanism that allows you to control which resources can be loaded and executed on your site, significantly reducing the risk of XSS attacks by restricting where scripts can be loaded from.

3. **Sanitize Input:**:  
Use input sanitization libraries to remove or encode dangerous characters or code from user input before it’s rendered. Libraries like OWASP's Java HTML Sanitizer can help prevent malicious code from being processed.

4. **Validate Input:**:  
Always validate input to ensure that it adheres to expected formats (e.g., an email address, URL, or a name). This reduces the risk of injecting malicious scripts through input fields.

5. **Use HTTP-Only Cookies:**: 
For session cookies, set the HTTPOnly flag to prevent client-side JavaScript from accessing cookies, which reduces the chances of stealing session data through XSS.


### Conclusion
XSS is a critical security vulnerability that can have severe consequences if exploited. By implementing practices such as input escaping, using CSP, and properly sanitizing and validating user input, you can significantly reduce the risk of XSS attacks and protect your users from malicious exploits.