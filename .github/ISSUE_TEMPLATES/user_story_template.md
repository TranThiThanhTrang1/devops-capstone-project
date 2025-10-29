### Ví Dụ Cụ Thể
Nếu bạn muốn một ví dụ cụ thể hơn, bạn có thể sử dụng mẫu sau:

```markdown
**As a** user  
**I need** to reset my password  
**So that** I can regain access to my account  
      
### Details and Assumptions
* Users may forget their passwords and need a way to recover them.      

### Acceptance Criteria     
```gherkin
Given a user on the login page
When they click on "Forgot Password"
Then they should receive an email with password reset instructions
