# UIBank Account Application Test Plan

## Application Overview

Comprehensive test plan for the UIBank "Apply For A New Account" feature, covering both new user registration and existing user account applications. The application supports creating checking and savings accounts with custom nicknames. Testing includes happy paths, validation scenarios, and edge cases for both authenticated and non-authenticated users.

## Test Scenarios

### 1. User Registration and First Account Creation

**Seed:** `tests/seed.spec.ts`

#### 1.1. New User Registration - Happy Path

**File:** `tests/registration/new-user-registration-happy-path.spec.ts`

**Steps:**
  1. Navigate to UIBank homepage (https://uibank.uipath.com/)
    - expect: Page loads successfully
    - expect: Login section is visible
    - expect: Register For Account link is visible
  2. Click on 'Register For Account' link
    - expect: Navigate to registration page (/register-account)
    - expect: Registration form is displayed
    - expect: All required fields are marked with asterisks
  3. Fill in valid email address (e.g., testuser@example.com)
    - expect: Email field accepts the input
    - expect: No validation errors displayed
  4. Fill in a secure password (e.g., SecurePass123!)
    - expect: Password field masks the input
    - expect: No validation errors
  5. Fill in First Name (e.g., John)
    - expect: First Name field accepts alphabetic input
  6. Fill in Last Name (e.g., Doe)
    - expect: Last Name field accepts alphabetic input
  7. Fill in Middle Name or Initial (e.g., M)
    - expect: Middle Name field accepts the input
  8. Select Sex from dropdown (e.g., Male)
    - expect: Dropdown opens and selection is made successfully
  9. Select Title from dropdown (e.g., Mr)
    - expect: Title dropdown functions correctly
  10. Select Employment Status (e.g., Full-time)
    - expect: Employment Status dropdown functions correctly
  11. Enter Date of Birth in MM/DD/YY format (e.g., 01/15/85)
    - expect: Date field accepts correct format
  12. Select Marital Status (e.g., Single)
    - expect: Marital Status dropdown functions correctly
  13. Enter Number of Dependents (e.g., 0)
    - expect: Numeric spinner field accepts valid number
  14. Enter unique Username (e.g., johndoe123)
    - expect: Username field accepts the input
  15. Check the Privacy Policy agreement checkbox
    - expect: Checkbox becomes checked
    - expect: Register button becomes enabled
  16. Click Register button
    - expect: User registration is successful
    - expect: Navigate to appropriate next step or dashboard

#### 1.2. Registration Form Validation - Required Fields

**File:** `tests/registration/registration-validation-required.spec.ts`

**Steps:**
  1. Navigate to registration page
    - expect: Registration form loads successfully
  2. Leave Email Address field empty and try to proceed
    - expect: Validation error appears for required email field
    - expect: Register button remains disabled
  3. Leave Password field empty and fill other required fields
    - expect: Validation error for required password field
    - expect: Cannot proceed without password
  4. Leave Sex dropdown unselected
    - expect: Validation error for required sex field
  5. Leave Title dropdown unselected
    - expect: Validation error for required title field
  6. Leave Employment Status unselected
    - expect: Validation error for required employment status
  7. Leave Marital Status unselected
    - expect: Validation error for required marital status
  8. Leave Username field empty
    - expect: Validation error for required username field
  9. Leave Privacy Policy checkbox unchecked
    - expect: Register button remains disabled
    - expect: Cannot proceed without privacy policy acceptance

#### 1.3. Registration Input Validation

**File:** `tests/registration/registration-input-validation.spec.ts`

**Steps:**
  1. Enter invalid email format (e.g., 'notanemail')
    - expect: Email validation error appears
    - expect: Error message indicates invalid format
  2. Enter weak password (e.g., '123')
    - expect: Password strength validation triggers appropriate feedback
  3. Enter invalid date format in Date of Birth (e.g., '13/45/99')
    - expect: Date validation error appears
    - expect: Field indicates correct MM/DD/YY format required
  4. Enter negative number in Number of Dependents
    - expect: Field validation prevents negative values
    - expect: Only accepts valid numeric input
  5. Enter special characters in First Name field (e.g., 'John@123')
    - expect: Validation handles special characters appropriately
  6. Try to register with already existing username
    - expect: System indicates username is already taken
    - expect: Provides guidance for selecting unique username

### 2. Account Application for Authenticated Users

**Seed:** `tests/seed.spec.ts`

#### 2.1. Apply for New Checking Account - Happy Path

**File:** `tests/account-application/apply-checking-account-happy-path.spec.ts`

**Steps:**
  1. Navigate to UIBank login page (https://uibank.uipath.com/login)
    - expect: Login page loads successfully
    - expect: Username and password fields are visible
  2. Login with valid credentials (basweety4@gmail.com / Bhuvana)
    - expect: Login successful
    - expect: Navigate to accounts dashboard (/accounts)
    - expect: Welcome message displayed
  3. Click on 'Apply For New Account' button on dashboard
    - expect: Navigate to account application page (/accounts/account-apply)
    - expect: Account application form is displayed
  4. Enter account nickname 'MyCheckingAccount'
    - expect: Nickname field accepts the input
    - expect: No validation errors
  5. Select 'Checking' from account type dropdown
    - expect: Dropdown selection successful
    - expect: 'Checking' option is selected
  6. Click Apply button
    - expect: Application processes successfully
    - expect: Navigate to success page (/accounts/account-create-results)
    - expect: Account ID is generated and displayed
    - expect: Account name matches input
  7. Click 'View Your Accounts' button
    - expect: Navigate back to accounts dashboard
    - expect: New checking account appears in account list
    - expect: Account balance shows $100.00
    - expect: Account is accessible

#### 2.2. Apply for New Savings Account - Happy Path

**File:** `tests/account-application/apply-savings-account-happy-path.spec.ts`

**Steps:**
  1. Login with valid credentials and navigate to accounts dashboard
    - expect: Successfully authenticated and on dashboard
  2. Click 'Apply For New Account' button
    - expect: Navigate to account application form
  3. Enter account nickname 'MySavingsAccount'
    - expect: Nickname input accepted
  4. Select 'Savings' from account type dropdown
    - expect: Savings option selected successfully
  5. Submit the application
    - expect: Application successful
    - expect: New savings account created
    - expect: Success page displays account details
  6. Verify account appears in dashboard
    - expect: New savings account visible in account list
    - expect: Account is functional

#### 2.3. Account Application Form Validation

**File:** `tests/account-application/application-form-validation.spec.ts`

**Steps:**
  1. Navigate to account application form while logged in
    - expect: Account application form loads
  2. Leave account nickname field empty and try to submit
    - expect: Form validation prevents submission
    - expect: Error message for required nickname field
  3. Enter only whitespace in nickname field
    - expect: Validation rejects whitespace-only input
    - expect: Requires meaningful nickname
  4. Enter extremely long nickname (>100 characters)
    - expect: Field enforces character limit
    - expect: Appropriate validation message
  5. Enter special characters in nickname (!@#$%)
    - expect: System handles special characters appropriately
    - expect: Either accepts or provides clear validation
  6. Try to use duplicate nickname of existing account
    - expect: System validates uniqueness
    - expect: Provides feedback for duplicate nickname
  7. Submit form without selecting account type
    - expect: Validation requires account type selection
    - expect: Clear error message displayed

### 3. Login and Authentication Flow

**Seed:** `tests/seed.spec.ts`

#### 3.1. Valid User Login

**File:** `tests/authentication/valid-login.spec.ts`

**Steps:**
  1. Navigate to login page (https://uibank.uipath.com/login)
    - expect: Login page loads
    - expect: Username and password fields visible
    - expect: Sign In button visible
  2. Enter valid username (basweety4@gmail.com)
    - expect: Username field accepts the input
  3. Enter valid password (Bhuvana)
    - expect: Password field masks the input
  4. Click Sign In button
    - expect: Authentication successful
    - expect: Navigate to accounts dashboard
    - expect: User greeting displayed
    - expect: Account information visible
  5. Verify user navigation menu
    - expect: Accounts, Products, Help, Profile, Logout links visible
    - expect: User is in authenticated state

#### 3.2. Invalid Login Credentials

**File:** `tests/authentication/invalid-login.spec.ts`

**Steps:**
  1. Navigate to login page
    - expect: Login form is ready for input
  2. Enter invalid username (wronguser@test.com)
    - expect: Username input accepted
  3. Enter invalid password (wrongpass)
    - expect: Password input accepted
  4. Click Sign In button
    - expect: Authentication fails gracefully
    - expect: Error message displayed
    - expect: User remains on login page
    - expect: No sensitive information leaked
  5. Test with empty credentials
    - expect: Validation prevents submission with empty fields
    - expect: Appropriate error messages

#### 3.3. Password Recovery Process

**File:** `tests/authentication/password-recovery.spec.ts`

**Steps:**
  1. Navigate to login page
    - expect: Login page loads with password recovery option
  2. Click 'Forgot Your Password?' link
    - expect: Navigate to password reset page (/password-request)
    - expect: Password reset form displayed
  3. Test password recovery form functionality
    - expect: Form accepts email input
    - expect: Submission process works correctly
    - expect: Appropriate feedback provided

### 4. Non-authenticated Account Application

**Seed:** `tests/seed.spec.ts`

#### 4.1. Account Application Without Login

**File:** `tests/unauthenticated/account-application-no-login.spec.ts`

**Steps:**
  1. Navigate to homepage without logging in
    - expect: Homepage loads with login section visible
  2. Click 'Apply For Account →' button in Checking and Savings section
    - expect: Navigate to account application page
    - expect: Same form available as authenticated users
  3. Fill out account application form (nickname: 'TestAccount', type: 'Checking')
    - expect: Form accepts input correctly
  4. Submit the application
    - expect: Application processing behavior (redirect to login or account creation)
    - expect: Appropriate user guidance provided

#### 4.2. Homepage Navigation and Call-to-Action

**File:** `tests/unauthenticated/homepage-navigation.spec.ts`

**Steps:**
  1. Visit homepage (https://uibank.uipath.com/)
    - expect: Homepage loads completely
    - expect: All sections visible: login, account promotions, product cards
  2. Verify 'Get Started →' button functionality
    - expect: Button is clickable and leads to appropriate action
  3. Test all product section buttons (Apply For Account, Learn More, Apply For Loan)
    - expect: All buttons navigate to correct pages
    - expect: No broken links
  4. Verify footer links functionality
    - expect: Privacy Policy, Need a Loan, Contact Us links work correctly

### 5. Account Management and Verification

**Seed:** `tests/seed.spec.ts`

#### 5.1. Multiple Account Creation

**File:** `tests/account-management/multiple-accounts.spec.ts`

**Steps:**
  1. Login and create first account (Checking account named 'Primary')
    - expect: First account created successfully
  2. Create second account (Savings account named 'Emergency Fund')
    - expect: Second account created successfully
    - expect: Both accounts visible on dashboard
  3. Create third account (Checking account named 'Business')
    - expect: Third account created successfully
    - expect: All three accounts listed correctly
  4. Verify account details for each account
    - expect: Each account shows correct nickname
    - expect: Each account has unique ID
    - expect: All accounts show $100.00 initial balance

#### 5.2. Account Dashboard Functionality

**File:** `tests/account-management/dashboard-functionality.spec.ts`

**Steps:**
  1. Login and navigate to accounts dashboard
    - expect: Dashboard displays welcome message
    - expect: Account summary visible
    - expect: Apply For New Account option available
  2. Click on individual account links
    - expect: Account details page loads for selected account
    - expect: Account information is accurate
    - expect: Navigation between accounts works
  3. Verify additional services section
    - expect: Transfer Funds, Apply For Loan, and Loan Status options visible
    - expect: Links navigate to appropriate pages

### 6. Cross-browser and Edge Cases

**Seed:** `tests/seed.spec.ts`

#### 6.1. Browser Navigation and State Management

**File:** `tests/edge-cases/browser-navigation.spec.ts`

**Steps:**
  1. Complete login and start account application
    - expect: Account application form loads
  2. Use browser back button during application process
    - expect: Navigation works correctly
    - expect: User session maintained
    - expect: No data loss
  3. Refresh page during application process
    - expect: Page refreshes gracefully
    - expect: Authentication status preserved
    - expect: User can continue or restart process
  4. Open multiple tabs and test session consistency
    - expect: Session works across tabs
    - expect: Actions in one tab reflect in others

#### 6.2. Form Submission Edge Cases

**File:** `tests/edge-cases/form-submission-edge-cases.spec.ts`

**Steps:**
  1. Submit form rapidly multiple times (double-click prevention)
    - expect: System prevents duplicate submissions
    - expect: Only one account created
    - expect: Appropriate feedback given
  2. Test form with very long input values
    - expect: Field length validation works
    - expect: UI handles long text gracefully
  3. Test form with unicode and international characters
    - expect: System handles international characters properly
    - expect: Account nicknames support unicode
  4. Test form submission with JavaScript disabled
    - expect: Basic functionality still works
    - expect: Server-side validation active
