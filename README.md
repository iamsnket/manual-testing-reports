Manual QA Report - Field Force Connect (Auth Module)

Tested Sign Up, Login, OTP Login, and Forgot Password flows on test.fieldforceconnect.com.

Results
- 43 test cases executed: 41 passed (95.3%), 2 failed (4.7%)
- 14 field validation rules checked
- 4 bugs logged (1 Medium, 3 Low)

Key Findings
- Sign Up allowed invalid names (TC_SU_05) and already registered users (TC_SU_08) to trigger OTP
- Set Password screen needs UI/button polish (BUG_02), plus minor login/dropdown fixes (BUG_01, BUG_03, BUG_04)

File
- Manual - Machine Test.xlsx (Test Cases, Field Validations, Bug Report)
