# ColibaoCRUD - User Management System

A Java Swing-based CRUD (Create, Read, Update, Delete) application for user management with MySQL database integration.

## Features

### Complete CRUD Operations:
- **CREATE**: Add new users with username, password, and user level
- **READ**: Display all users in a table format
- **UPDATE**: Modify existing user information
- **DELETE**: Remove users from the database

### Additional Features:
- **Search Functionality**: Real-time search by username
- **Data Validation**: 
  - Required field validation
  - Password confirmation
  - Duplicate username prevention
- **User Interface**:
  - Clean, intuitive Swing interface
  - Table selection for editing
  - Confirmation dialogs for destructive operations
- **User Levels**: Admin, Manager, User

## Prerequisites

1. **Java Development Kit (JDK)** - Version 8 or higher
2. **MySQL Database Server**
3. **MySQL Connector/J** - JDBC driver for MySQL

## Database Setup

1. Start your MySQL server
2. Execute the SQL commands in `database_setup.sql`:
   ```sql
   -- This will create the 'colibao' database and 'users' table
   -- It also includes sample data for testing
   ```

## Configuration

Update the database connection details in `SqlConnection.java`:
```java
private static final String URL = "jdbc:mysql://localhost:3306/colibao";
private static final String USER = "root";        // Your MySQL username
private static final String PASS = "";           // Your MySQL password
```

## How to Use

### Starting the Application
1. Compile and run the `crudpage.java` file
2. The application window will open showing the User Maintenance interface

### Adding New Users
1. Click the **"ADD NEW"** button to enter add mode
2. Fill in the required fields:
   - Username (must be unique within the table)
   - Password
   - Confirm Password
   - User Level (Admin/Manager/User)
3. Click **"ADD TO TABLE"** to add the user to the table
4. Repeat steps 2-3 to add multiple users
5. Click **"SAVE"** to save all table data to the database

### Updating an Existing User
1. Click on a user row in the table to select it
2. The form fields will populate with the user's current information
3. Modify the fields as needed
4. Click **"UPDATE"** or **"SAVE"** to apply changes

### Deleting a User
1. Click on a user row in the table to select it
2. Click the **"DELETE"** button
3. Confirm the deletion in the dialog box

### Searching for Users
- Type in the "Search Username" field
- The table will filter results in real-time as you type
- Leave the search field empty to show all users

## Button Functions

- **ADD NEW / ADD TO TABLE**: 
  - First click: Enter add mode and clear form
  - Second click: Add user data to table (validation included)
- **SAVE**: Save ALL table data to database (replaces existing data)
- **UPDATE**: Update the selected user with form data directly in database
- **DELETE**: Remove the selected user from database immediately
- **CLOSE**: Exit the application (with confirmation)

## New UI Improvements

- **Modern Color Scheme**: Professional blue header with improved contrast
- **Enhanced Typography**: Bold labels and better font sizing
- **Visual Feedback**: Button colors change based on mode (ADD NEW vs ADD TO TABLE)
- **Bordered Panels**: Clear section separation with titled borders
- **Better Table Styling**: Improved row highlighting and grid appearance

## File Structure

```
ColibaoCRUD/
├── src/colibaocrud/
│   ├── ColibaoCRUD.java      # Main application class
│   ├── crudpage.java         # Main CRUD interface
│   ├── crudpage.form         # NetBeans form file
│   ├── loginpage.java        # Login interface
│   ├── loginpage.form        # NetBeans form file
│   └── SqlConnection.java    # Database connection handler
├── database_setup.sql        # Database schema and sample data
└── README.md                # This file
```

## Error Handling

The application includes comprehensive error handling for:
- Database connection issues
- SQL execution errors
- Input validation errors
- User-friendly error messages displayed via dialog boxes

## Security Notes

- Passwords are stored in plain text (consider implementing encryption for production use)
- SQL injection protection through PreparedStatements
- Input validation and sanitization

## Troubleshooting

1. **Database Connection Issues**:
   - Verify MySQL server is running
   - Check database credentials in SqlConnection.java
   - Ensure MySQL Connector/J is in classpath

2. **Table Not Found**:
   - Run the database_setup.sql script
   - Verify the database and table exist

3. **Compilation Issues**:
   - Ensure MySQL Connector/J JAR is added to project
   - Check Java version compatibility

## Future Enhancements

- Password encryption
- Role-based access control
- Export/Import functionality
- Advanced search filters
- User activity logging