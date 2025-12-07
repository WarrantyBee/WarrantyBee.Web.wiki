This document provides extensive developer documentation for the top-level page components within the WarrantyBee Web Application. These components are located in the `src/pages/` directory and typically serve as wrappers for other components, defining the layout and overall structure for specific views of the application.

## Page List

-   [AuthPage.vue](#authpagevue)
-   [DashboardPage.vue](#dashboardpagevue)
-   [NotFoundPage.vue](#notfoundpagevue)
-   [ProfilePage.vue](#profilepagevue)

---

## AuthPage.vue

### Purpose/Description

The `AuthPage.vue` serves as a container for all authentication-related components, such as `SignIn.vue`, `SignUp.vue`, `ForgotPassword.vue`, and `MFAChallenge.vue`. Its primary role is to provide a consistent layout and styling for the authentication flows and to manage the transitions between different authentication sub-components, often driven by routing.

### Key Components Used

-   `SignIn.vue`
-   `SignUp.vue`
-   `ForgotPassword.vue`
-   `MFAChallenge.vue`
-   Potentially a common authentication header/footer component.

### Route

Typically mapped to routes like `/login`, `/register`, `/forgot-password`, `/mfa-challenge`. The `AuthPage` itself might have nested routes to render the specific authentication components.

### Props

Pages generally do not receive props directly in the same way components do, as they are typically rendered via `router-view`. Any dynamic data would usually come from route parameters, global state (Pinia), or API calls within the page or its child components.

### Emits

Pages typically do not emit events to their parent, as they are top-level views. Interactions are usually handled via router navigation or global state updates.

### Usage Example

```vue
<!-- In src/App.vue or a layout component -->
<template>
  <router-view />
</template>

<!-- Example router configuration (src/router/index.js) -->
const routes = [
  {
    path: '/auth',
    component: AuthPage,
    children: [
      { path: 'signin', component: SignIn },
      { path: 'signup', component: SignUp },
      { path: 'forgot-password', component: ForgotPassword },
      { path: 'mfa', component: MFAChallenge },
    ],
  },
  // ... other routes
];
```

### Internal Logic/Flow

The `AuthPage` primarily focuses on layout and conditionally rendering the appropriate authentication component based on the current route. It might include logic for:
-   Applying specific authentication-related styling.
-   Handling global authentication state changes (e.g., redirecting authenticated users away from auth pages).
-   Passing necessary `apiUrl` and `recaptchaSiteKey` props down to its children components.

---

## DashboardPage.vue

### Purpose/Description

The `DashboardPage.vue` is the central hub for authenticated users, providing an overview of their warranty information. It typically displays a summary of active warranties, upcoming expirations, recent activities, and navigation to more detailed sections of the application. This page is usually accessible only after successful authentication.

### Key Components Used

-   Various data display components (e.g., `WarrantyCard.vue`, `ActivityFeed.vue`).
-   Navigation components (e.g., `MenuBar.vue` or a sidebar).
-   Data visualization components (e.g., charts for warranty status).

### Route

Typically mapped to the `/dashboard` route, often as the default landing page after login.

### Props

N/A (as explained above for pages).

### Emits

N/A (as explained above for pages).

### Usage Example

```vue
<!-- In src/App.vue or a layout component -->
<template>
  <MenuBar /> <!-- Global navigation -->
  <router-view /> <!-- Renders DashboardPage -->
</template>

<!-- Example router configuration (src/router/index.js) -->
const routes = [
  {
    path: '/dashboard',
    component: DashboardPage,
    meta: { requiresAuth: true }, // Example meta field for route guard
  },
  // ... other routes
];
```

### Internal Logic/Flow

The `DashboardPage` is responsible for:
-   Fetching and displaying summary data related to user warranties.
-   Orchestrating the display of various dashboard widgets or components.
-   Handling user interactions within the dashboard (e.g., navigating to view a specific warranty).
-   Interacting with global state (Pinia stores) to display user-specific information.

---

## NotFoundPage.vue

### Purpose/Description

The `NotFoundPage.vue` is a generic page displayed when a user navigates to a URL that does not match any defined routes in the application. It typically informs the user that the requested page could not be found and often provides links back to the home page or other relevant sections.

### Key Components Used

-   Might include a simple navigation link component.

### Route

Typically mapped as a catch-all route, often using a wildcard path like `/:pathMatch(.*)*`.

### Props

N/A.

### Emits

N/A.

### Usage Example

```vue
<!-- In src/App.vue or a layout component -->
<template>
  <router-view />
</template>

<!-- Example router configuration (src/router/index.js) -->
const routes = [
  // ... other routes
  {
    path: '/:pathMatch(.*)*', // Catch-all route
    name: 'NotFound',
    component: NotFoundPage,
  },
];
```

### Internal Logic/Flow

This page is generally static or contains minimal dynamic logic, focusing on presenting a user-friendly "page not found" message.

---

## ProfilePage.vue

### Purpose/Description

The `ProfilePage.vue` allows authenticated users to view and manage their personal profile information, such as name, email, password settings, and potentially other user-specific preferences or settings. It provides forms for updating this information and interacts with the API to persist changes.

### Key Components Used

-   Form components for displaying and editing user details.
-   Components for changing password, managing MFA settings, etc.

### Route

Typically mapped to a route like `/profile` or `/settings/profile`.

### Props

N/A.

### Emits

N/A.

### Usage Example

```vue
<!-- In src/App.vue or a layout component -->
<template>
  <MenuBar />
  <router-view />
</template>

<!-- Example router configuration (src/router/index.js) -->
const routes = [
  {
    path: '/profile',
    component: ProfilePage,
    meta: { requiresAuth: true },
  },
  // ... other routes
];
```

### Internal Logic/Flow

The `ProfilePage` is responsible for:
-   Fetching the current user's profile data from the API or global state.
-   Displaying this data in editable forms.
-   Handling form submissions, including client-side validation.
-   Sending update requests to the API.
-   Providing feedback to the user on success or failure of updates.
-   Potentially integrating sub-components for specific profile management tasks (e.g., `ChangePassword.vue`).