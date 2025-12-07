# Authentication Components

This document provides extensive developer documentation for the authentication-related Vue components within the WarrantyBee Web Application. These components are located in the `src/components/auth/` directory and are crucial for user authentication flows, including sign-in, sign-up, password recovery, and multi-factor authentication (MFA).

## Component List

-   [ForgotPassword.vue](#forgotpasswordvue)
-   [MFAChallenge.vue](#mfachallengevue)
-   [SignIn.vue](#signinvue)
-   [SignUp.vue](#signupvue)

---

## ForgotPassword.vue

### Purpose/Description

The `ForgotPassword.vue` component handles the user flow for initiating and completing a password reset. It typically provides an input field for the user's email address to request a password reset link or code, and then another section to enter the received code and set a new password.

### Props

| Prop Name | Type    | Required | Default | Description                                             |
| :-------- | :------ | :------- | :------ | :------------------------------------------------------ |
| `apiUrl`  | String  | `true`   |         | The base URL for the authentication API endpoints.      |
| `recaptchaSiteKey` | String | `true` |         | The reCAPTCHA site key for bot verification. |

### Emits (Events)

| Event Name         | Payload       | Description                                                                     |
| :----------------- | :------------ | :------------------------------------------------------------------------------ |
| `passwordResetRequested` | `{ email: string }` | Emitted when a password reset request has been successfully sent.               |
| `passwordResetSuccess` | `void`        | Emitted when the password has been successfully reset.                          |
| `error`            | `{ message: string }` | Emitted when an error occurs during the password reset process.                 |

### Slots

This component does not currently expose any named slots.

### Usage Example

```vue
<template>
  <ForgotPassword
    :api-url="authService.apiUrl"
    :recaptcha-site-key="recaptchaService.siteKey"
    @passwordResetRequested="handleResetRequest"
    @passwordResetSuccess="handleResetSuccess"
    @error="handleError"
  />
</template>

<script setup>
import ForgotPassword from '@/components/auth/ForgotPassword.vue';
import { authService } from '@/services/api'; // Assuming authService handles API calls
import { recaptchaService } from '@/services/recaptcha'; // Assuming recaptchaService provides site key

const handleResetRequest = (payload) => {
  console.log('Password reset requested for:', payload.email);
  // Optionally show a confirmation message
};

const handleResetSuccess = () => {
  console.log('Password reset successful!');
  // Redirect to sign-in page or show success message
};

const handleError = (error) => {
  console.error('Password reset error:', error.message);
  // Display error message to user
};
</script>
```

### Internal Logic

The component typically manages its internal state to handle different stages of the password reset process (e.g., requesting code, entering code, setting new password). It interacts with the authentication API to:
1.  Send a request to initiate the password reset, providing the user's email and a reCAPTCHA token.
2.  Verify the reset code and new password provided by the user.
Error handling includes displaying user-friendly messages and emitting `error` events.

---

## MFAChallenge.vue

### Purpose/Description

The `MFAChallenge.vue` component is used to challenge a user with a Multi-Factor Authentication (MFA) code, typically after a successful primary authentication (e.g., username and password). It provides an input for the MFA code (e.g., from an authenticator app or sent via SMS/email) and verifies it against the authentication service.

### Props

| Prop Name | Type    | Required | Default | Description                                             |
| :-------- | :------ | :------- | :------ | :------------------------------------------------------ |
| `apiUrl`  | String  | `true`   |         | The base URL for the authentication API endpoints.      |
| `mfaType` | String  | `true`   |         | The type of MFA challenge (e.g., 'TOTP', 'SMS', 'EMAIL'). |
| `userId`  | String  | `true`   |         | The ID of the user who is undergoing the MFA challenge. |

### Emits (Events)

| Event Name    | Payload       | Description                                                 |
| :------------ | :------------ | :---------------------------------------------------------- |
| `mfaSuccess`  | `{ token: string }` | Emitted when the MFA challenge is successfully completed, providing an authentication token. |
| `mfaFailed`   | `{ message: string }` | Emitted when the MFA code is incorrect or an error occurs.  |
| `resendCode`  | `void`        | Emitted when the user requests to resend the MFA code.      |

### Slots

This component does not currently expose any named slots.

### Usage Example

```vue
<template>
  <MFAChallenge
    :api-url="authService.apiUrl"
    :mfa-type="currentUser.mfaType"
    :user-id="currentUser.id"
    @mfaSuccess="handleMfaSuccess"
    @mfaFailed="handleMfaFailed"
    @resendCode="handleResendCode"
  />
</template>

<script setup>
import MFAChallenge from '@/components/auth/MFAChallenge.vue';
import { authService } from '@/services/api';
import { ref } from 'vue';

const currentUser = ref({ id: 'user123', mfaType: 'TOTP' }); // Example user data

const handleMfaSuccess = (payload) => {
  console.log('MFA successful, token:', payload.token);
  // Store token, redirect to dashboard
};

const handleMfaFailed = (error) => {
  console.error('MFA failed:', error.message);
  // Display error to user
};

const handleResendCode = () => {
  console.log('Resending MFA code...');
  // Logic to trigger API call to resend code
};
</script>
```

### Internal Logic

The component typically presents an input field for the MFA code and a submit button. It might also include a "Resend Code" button. It communicates with the authentication API to:
1.  Submit the provided MFA code for verification.
2.  Handle requests to resend MFA codes.
State management for loading indicators and error messages is also handled internally.

---

## SignIn.vue

### Purpose/Description

The `SignIn.vue` component provides the user interface and logic for user authentication using a username/email and password. It allows users to log into the application and handles the communication with the authentication API. It may also include links for "Forgot Password" or "Sign Up".

### Props

| Prop Name | Type    | Required | Default | Description                                             |
| :-------- | :------ | :------- | :------ | :------------------------------------------------------ |
| `apiUrl`  | String  | `true`   |         | The base URL for the authentication API endpoints.      |
| `recaptchaSiteKey` | String | `true` |         | The reCAPTCHA site key for bot verification. |

### Emits (Events)

| Event Name  | Payload       | Description                                                                     |
| :---------- | :------------ | :------------------------------------------------------------------------------ |
| `signInSuccess` | `{ token: string, requiresMfa: boolean }` | Emitted on successful sign-in, providing an authentication token and MFA requirement status. |
| `signInFailed`  | `{ message: string }` | Emitted when sign-in credentials are incorrect or an error occurs.              |
| `forgotPassword` | `void`        | Emitted when the user clicks the "Forgot Password" link.                        |
| `signUp`    | `void`        | Emitted when the user clicks the "Sign Up" link.                                |

### Slots

This component does not currently expose any named slots.

### Usage Example

```vue
<template>
  <SignIn
    :api-url="authService.apiUrl"
    :recaptcha-site-key="recaptchaService.siteKey"
    @signInSuccess="handleSignInSuccess"
    @signInFailed="handleSignInFailed"
    @forgotPassword="goToForgotPassword"
    @signUp="goToSignUp"
  />
</template>

<script setup>
import SignIn from '@/components/auth/SignIn.vue';
import { authService } from '@/services/api';
import { recaptchaService } from '@/services/recaptcha';
import { useRouter } from 'vue-router';

const router = useRouter();

const handleSignInSuccess = (payload) => {
  if (payload.requiresMfa) {
    console.log('MFA required, proceed to MFA challenge.');
    // Redirect to MFA challenge page
  } else {
    console.log('Sign-in successful, token:', payload.token);
    // Store token, redirect to dashboard
    router.push('/dashboard');
  }
};

const handleSignInFailed = (error) => {
  console.error('Sign-in failed:', error.message);
  // Display error message to user
};

const goToForgotPassword = () => {
  console.log('Navigating to forgot password.');
  router.push('/forgot-password');
};

const goToSignUp = () => {
  console.log('Navigating to sign up.');
  router.push('/sign-up');
};
</script>
```

### Internal Logic

The component handles form submission, including validation of email/username and password. It dispatches an API request to authenticate the user and processes the response. It also manages UI states such as loading indicators and error messages. Redirection to MFA challenge or dashboard is handled by the parent component based on emitted events.

---

## SignUp.vue

### Purpose/Description

The `SignUp.vue` component facilitates new user registration. It collects necessary user information (e.g., email, password, name) and sends it to the authentication API to create a new user account. It typically includes password confirmation and validation logic.

### Props

| Prop Name | Type    | Required | Default | Description                                             |
| :-------- | :------ | :------- | :------ | :------------------------------------------------------ |
| `apiUrl`  | String  | `true`   |         | The base URL for the authentication API endpoints.      |
| `recaptchaSiteKey` | String | `true` |         | The reCAPTCHA site key for bot verification. |

### Emits (Events)

| Event Name  | Payload       | Description                                                             |
| :---------- | :------------ | :---------------------------------------------------------------------- |
| `signUpSuccess` | `void`        | Emitted when a new user account is successfully created.                |
| `signUpFailed`  | `{ message: string }` | Emitted when user registration fails due to validation errors or API issues. |
| `signIn`    | `void`        | Emitted when the user clicks a "Sign In" link.                          |

### Slots

This component does not currently expose any named slots.

### Usage Example

```vue
<template>
  <SignUp
    :api-url="authService.apiUrl"
    :recaptcha-site-key="recaptchaService.siteKey"
    @signUpSuccess="handleSignUpSuccess"
    @signUpFailed="handleSignUpFailed"
    @signIn="goToSignIn"
  />
</template>

<script setup>
import SignUp from '@/components/auth/SignUp.vue';
import { authService } from '@/services/api';
import { recaptchaService } from '@/services/recaptcha';
import { useRouter } from 'vue-router';

const router = useRouter();

const handleSignUpSuccess = () => {
  console.log('User registered successfully!');
  // Optionally show a success message and redirect to sign-in
  router.push('/sign-in');
};

const handleSignUpFailed = (error) => {
  console.error('Sign-up failed:', error.message);
  // Display error message to user
};

const goToSignIn = () => {
  console.log('Navigating to sign in.');
  router.push('/sign-in');
};
</script>
```

### Internal Logic

The component manages a form for user input, including client-side validation for fields like email format and password strength/matching. Upon submission, it sends the registration data along with a reCAPTCHA token to the authentication API. It handles loading states and displays appropriate feedback or error messages to the user.
