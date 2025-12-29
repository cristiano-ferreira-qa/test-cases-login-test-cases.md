# Login – Manual Test Cases

## Test Case 01 – Valid Login

**ID:** TC-LOGIN-001  
**Type:** Functional  
**Priority:** High  

### Preconditions
- User is registered
- Login page is accessible

### Steps
1. Open the login page
2. Enter a valid email
3. Enter a valid password
4. Click the "Login" button

### Expected Result
User should be successfully logged in and redirected to the dashboard.

---

## Test Case 02 – Invalid Password

**ID:** TC-LOGIN-002  
**Type:** Negative  
**Priority:** Medium  

### Steps
1. Open the login page
2. Enter a valid email
3. Enter an invalid password
4. Click "Login"

### Expected Result
An error message should be displayed informing invalid credentials.
