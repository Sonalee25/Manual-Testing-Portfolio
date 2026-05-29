# Login Page Test Cases

---

## TC_LOGIN_001 — Verify Login with Valid Credentials

### Preconditions

User should be on login page.

### Test Steps

1. Enter valid username
2. Enter valid password
3. Click Login button

### Test Data

Username: standard_user
Password: secret_sauce

### Expected Result

User should successfully login and navigate to inventory page.

### Actual Result

(To be filled during execution)

### Status

Pass

---

## TC_LOGIN_002 — Verify Login with Invalid Password

### Preconditions

User should be on login page.

### Test Steps

1. Enter valid username
2. Enter invalid password
3. Click Login button

### Test Data

Username: standard_user
Password: wrong_password

### Expected Result

Proper error message should display.

### Actual Result

(To be filled during execution)

### Status

Pass

---

## TC_LOGIN_003 — Verify Login with Empty Username

### Preconditions

User should be on login page.

### Test Steps

1. Keep username empty
2. Enter password
3. Click Login button

### Expected Result

Username required error message should display.

### Actual Result

(To be filled during execution)

### Status

Pass

---

## TC_LOGIN_004 — Verify Login with Empty Password

### Preconditions

User should be on login page.

### Test Steps

1. Enter username
2. Keep password empty
3. Click Login button

### Expected Result

Password required error message should display.

### Actual Result

(To be filled during execution)

### Status

Pass
