(Auto-generated content)
## Overview
This guide explains how to utilize the user authentication system, session management, and user classes when developing task activities and main activity features.

## 1. Getting the Current User

In any activity, you can get the current logged-in user like this:

```java
// Initialize session manager
SessionManager sessionManager = new SessionManager(this);

// Get current user session
UserSession currentSession = sessionManager.getCurrentSession();
if (currentSession != null) {
    String username = currentSession.getUsername();
    boolean isAdmin = currentSession.isAdmin();
    int userId = currentSession.getUserId();
    
    // Use the user info as needed
    Log.i("TASK_MANAGER", "Current user: " + username + " (Admin: " + isAdmin + ")");
}
```

## 2. User Classes Available

### UserSession Class (Main class to use):
- `getUsername()` - Gets the username string
- `getUserId()` - Gets the unique user ID (for database foreign keys)
- `isAdmin()` - Returns true if user has admin privileges
- `isValid()` - Checks if session is still valid
- `isExpired()` - Checks if session has expired

### User Entity Class (Database entity):
- Contains full user data from database
- Access via repository if you need full user details

## 3. Session Management Pattern

Every activity should follow this pattern:

```java
public class YourActivity extends AppCompatActivity {
    private SessionManager sessionManager;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Initialize session manager
        sessionManager = new SessionManager(this);
        
        // Check if user is logged in
        if (!sessionManager.isLoggedIn()) {
            // Redirect to login if not authenticated
            Intent loginIntent = LoginActivity.loginIntentFactory(this);
            startActivity(loginIntent);
            finish();
            return;
        }
        
        // Continue with normal activity setup...
    }
    
    @Override
    protected void onResume() {
        super.onResume();
        
        // Re-check session validity when activity resumes
        if (!sessionManager.isLoggedIn()) {
            Intent loginIntent = LoginActivity.loginIntentFactory(this);
            startActivity(loginIntent);
            finish();
        }
    }
}
```

## 4. Task Database Integration

When creating/managing tasks, use the current user ID:

```java
UserSession session = sessionManager.getCurrentSession();
if (session != null) {
    int currentUserId = session.getUserId();
    
    // Create a new task assigned to current user
    Task newTask = new Task("Task Title", "Description", "In Progress", currentUserId);
    
    // Or filter tasks by current user
    // repository.getTasksByUserId(currentUserId);
}
```

## 5. Admin vs Regular User Handling

```java
UserSession session = sessionManager.getCurrentSession();
if (session != null && session.isAdmin()) {
    // Show admin-only features
    // - View all users' tasks
    // - Delete any task
    // - User management features
    adminOnlyButton.setVisibility(View.VISIBLE);
} else {
    // Show regular user features
    // - View only own tasks
    // - Edit only own tasks
    adminOnlyButton.setVisibility(View.GONE);
}
```

## 6. Repository Access Pattern

```java
// Get repository instance (handles database)
TaskManagerRepository repository = TaskManagerRepository.getRepository(getApplication());

// Get current user's full details if needed
UserSession session = sessionManager.getCurrentSession();
repository.getUserByUserName(session.getUsername()).thenAccept(user -> {
    // Handle full user object
    if (user != null) {
        // Use full user details
    }
});
```

## 7. Key Integration Points

### For Task Activities:
- Always check session validity first
- Use `session.getUserId()` for task assignments
- Filter tasks based on user role (admin sees all, user sees own)
- Show/hide features based on `session.isAdmin()`

### For Main Activity Dashboard:
- Display username using `session.getUsername()`
- Show role indicator if admin
- Load tasks based on user permissions
- Provide logout functionality using `sessionManager.destroySession()`

## 8. Default Users Available

Your app comes with these test accounts:
- **Admin**: username=`admin`, password=`admin123`
- **Regular User**: username=`user`, password=`user123`

## 9. Error Handling

Always check for null sessions:

```java
UserSession session = sessionManager.getCurrentSession();
if (session == null) {
    // Session expired or invalid - redirect to login
    Intent loginIntent = LoginActivity.loginIntentFactory(this);
    startActivity(loginIntent);
    finish();
    return;
}
```

## 10. Logout Implementation

```java
private void performLogout() {
    sessionManager.destroySession();
    Intent loginIntent = LoginActivity.loginIntentFactory(this);
    startActivity(loginIntent);
    finish();
}
```

## 11. UI Examples

### Display Current User in Activity:
```java
private void displayCurrentUser() {
    UserSession session = sessionManager.getCurrentSession();
    if (session != null) {
        String displayText = "Logged in as: " + session.getUsername();
        if (session.isAdmin()) {
            displayText += " (Admin)";
        }
        usernameTextView.setText(displayText);
    }
}
```

### Task List Filtering:
```java
private void loadTasks() {
    UserSession session = sessionManager.getCurrentSession();
    if (session != null) {
        if (session.isAdmin()) {
            // Admin sees all tasks
            repository.getAllTasks().thenAccept(tasks -> {
                // Update UI with all tasks
            });
        } else {
            // Regular user sees only their tasks
            repository.getTasksByUserId(session.getUserId()).thenAccept(tasks -> {
                // Update UI with user's tasks
            });
        }
    }
}
```

## 12. Database Schema

### User Table:
- `id` (Primary Key)
- `username` (Unique)
- `password` (Hashed)
- `displayName`
- `isAdmin` (Boolean)
- `passwordSalt`
- `createdTimestamp`

### Task Table:
- `taskId` (Primary Key)
- `title`
- `description`
- `status`
- `assignedUserId` (Foreign Key to User.id)

## 13. Important Notes

- Sessions are automatically persisted and restored on app restart
- Sessions expire after 24 hours for security
- Always use `sessionManager.isLoggedIn()` to check session validity
- Use `session.getUserId()` for database foreign key relationships
- Admin users can access all features; regular users have restricted access
- Database is created automatically with default users on first run

## 🔧 Quick Start Checklist

1. ✅ Initialize `SessionManager` in your activity
2. ✅ Check `sessionManager.isLoggedIn()` before proceeding
3. ✅ Get current user with `sessionManager.getCurrentSession()`
4. ✅ Use `session.getUserId()` for task assignments
5. ✅ Check `session.isAdmin()` for permission-based features
6. ✅ Implement session validation in `onResume()`
7. ✅ Handle logout with `sessionManager.destroySession()`

This system provides secure session management, automatic session validation, and easy access to current user information throughout your app!
