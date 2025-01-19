# CSRF (Cross-Site Request Forgery)

## Introduction

**Cross-Site Request Forgery (CSRF)** is a web application vulnerability that allows attackers to trick authenticated users into performing unwanted actions on a web application. This type of attack exploits the trust that a website has in a user’s browser and can lead to actions being executed without the user's consent, such as changing account settings, transferring funds, or other sensitive operations.

## How CSRF Works

A CSRF attack typically works by exploiting the fact that browsers automatically include authentication cookies or session tokens in requests to a website. An attacker crafts a malicious request that appears legitimate and tricks the victim into executing it, often using methods like phishing emails, malicious links, or embedded code in third-party websites.

### Example Workflow

1. The victim is logged into a web application (e.g., a banking site).
2. The attacker sends the victim a link or embeds a malicious form in a third-party website.
3. When the victim interacts with the link or form, the browser sends the request, including the authentication cookies.
4. The web application processes the request as if it came from the authenticated user.

Here’s a simple example of a malicious form used in a CSRF attack:

```html
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="amount" value="1000">
  <input type="hidden" name="to_account" value="attacker_account">
  <button type="submit">Click me!</button>
</form>
```

If the victim submits the form while logged into the bank’s website, the request will be processed as an authorized action.


## Impact of CSRF

A successful CSRF attack can lead to:
- Unauthorized fund transfers.
- Changing account details (e.g., email or password).
- Submitting forms or creating new records on behalf of the user.

The severity depends on the actions the attacker can trick the victim into performing and the privileges of the compromised account.


## How to Prevent CSRF

Mitigating CSRF involves implementing security measures that ensure the authenticity of user requests. Key prevention techniques include:

1. **CSRF Tokens**:  
Generate unique tokens for each user session and include them in forms or requests. The server validates the token to ensure the request is legitimate.
   ```html
   <form action="/submit" method="POST">
     <input type="hidden" name="csrf_token" value="unique_token">
     <button type="submit">Submit</button>
   </form>
   ```

2. **SameSite Cookies:**
Use the SameSite attribute for cookies to prevent them from being sent with cross-origin requests. This reduces the risk of attackers leveraging cookies in cross-site attacks.
   ```html
   Set-Cookie: sessionid=abc123; SameSite=Strict; Secure; HttpOnly
   ```

3. **User Authentication and Revalidation:**
Require users to reauthenticate or confirm sensitive actions, such as changing account details or transferring funds.


4. **Verify Referer Header:**
Validate the Referer or Origin headers to ensure requests come from trusted sources. While not foolproof, this adds an additional layer of verification.


5. **Use Secure HTTP Methods:** 
For sensitive actions, use HTTP methods like POST instead of GET to prevent attackers from embedding malicious actions in URLs.


6. **Content Security Policy (CSP):** 
CSP can help prevent the execution of malicious scripts or iframes that attackers might use to initiate CSRF attacks.



## Conclusion

CSRF is a dangerous vulnerability that exploits the trust between users and web applications. By implementing robust security measures like CSRF tokens, SameSite cookies, and request validation, developers can significantly reduce the risk of these attacks. Regular security audits and adherence to best practices are essential to ensure web application safety.
