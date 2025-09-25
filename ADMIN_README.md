<<<<<<< Updated upstream
# Admin Panel Documentation

## Overview
The Trust Spot Hub admin panel provides comprehensive management capabilities for all front-end content and functionality. The admin panel is accessible at `/admin` and requires authentication.

## Features

### 🔐 Authentication
- **Login URL**: `/admin/login`
- **Demo Credentials**: 
  - Username: `admin`
  - Password: `admin123`
- Session-based authentication with localStorage
- Automatic redirect to login for protected routes

### 📊 Dashboard (`/admin`)
- **Analytics Overview**: Total casinos, blog posts, users, and featured content
- **Recent Activity**: Latest casinos and blog posts
- **Quick Actions**: Direct access to common tasks
- **Real-time Statistics**: Live data from the admin context

### 🏢 Casino Management (`/admin/casinos`)
- **CRUD Operations**: Add, edit, delete casinos
- **Bulk Import**: CSV file upload for multiple casinos
- **Export Functionality**: Download casino data as CSV
- **Advanced Filtering**: Search, filter by status, sort by various criteria
- **Status Management**: Toggle active/inactive and featured status
- **Real-time Updates**: Changes reflect immediately on front-end

#### CSV Import Features:
- **Template Download**: Pre-formatted CSV template with all required fields
- **Validation**: Comprehensive data validation with detailed error reporting
- **Progress Tracking**: Real-time import progress with success/error counts
- **Error Handling**: Detailed validation errors with row-specific feedback

### 📝 Content Management (`/admin/content`)
- **Blog Posts**: Create, edit, publish, and manage blog content
- **Homepage Sections**: Enable/disable and reorder homepage content blocks
- **Content Organization**: Category-based filtering and sorting
- **Publishing Control**: Draft/published status management
- **View Analytics**: Track post views and engagement

### 👥 User Management (`/admin/users`)
- **Role-Based Access**: Admin, Moderator, and Editor roles
- **User CRUD**: Add, edit, and manage admin users
- **Permission System**: Different access levels for different roles
- **Activity Tracking**: Last login and creation timestamps
- **Status Management**: Activate/deactivate user accounts

## Data Management

### Global State Management
- **AdminContext**: Centralized state management for all admin operations
- **Real-time Updates**: Changes propagate immediately across the application
- **Data Persistence**: Mock data storage with localStorage integration
- **Type Safety**: Full TypeScript support with comprehensive interfaces

### Data Types
- **Casino**: Complete casino information including ratings, bonuses, games, etc.
- **BlogPost**: Blog content with metadata, categories, and publishing status
- **User**: Admin user accounts with roles and permissions
- **HomepageSection**: Configurable homepage content blocks

## User Roles & Permissions

### 🔑 Admin
- Full access to all features
- User management and role assignment
- System configuration
- Analytics and reporting
- All CRUD operations

### 👨‍💼 Moderator
- Casino and content management
- Blog post publishing
- Content moderation
- Analytics viewing
- Limited user management

### ✏️ Editor
- Content creation and editing
- Blog post management
- Basic casino information updates
- Limited analytics access
- No user management

## Technical Implementation

### Architecture
- **React 18** with TypeScript
- **React Router** for navigation
- **Context API** for state management
- **Shadcn/ui** components for consistent UI
- **Tailwind CSS** for styling
- **Responsive Design** for all screen sizes

### Key Components
- `AdminLayout`: Main layout with sidebar navigation
- `AdminDashboard`: Analytics and overview
- `AdminCasinos`: Casino management interface
- `AdminContent`: Content management system
- `AdminUsers`: User management interface
- `CSVUpload`: Bulk import functionality
- `AdminContext`: Global state management

### Security Features
- **Route Protection**: Authentication required for all admin routes
- **Session Management**: Token-based authentication
- **Input Validation**: Comprehensive data validation
- **Error Handling**: Graceful error management
- **CSRF Protection**: Secure form handling

## Usage Instructions

### Getting Started
1. Navigate to `/admin/login`
2. Use demo credentials: `admin` / `admin123`
3. Access the dashboard for an overview
4. Use the sidebar to navigate between sections

### Managing Casinos
1. Go to **Casinos** section
2. Use **Add Casino** for individual entries
3. Use **Import CSV** for bulk operations
4. Filter and search as needed
5. Edit or delete using the actions menu

### Content Management
1. Go to **Content** section
2. Switch between **Blog Posts** and **Homepage Sections**
3. Create new posts or manage existing content
4. Control publishing status and visibility

### User Administration
1. Go to **Users** section
2. Add new admin users with appropriate roles
3. Manage existing user permissions
4. Monitor user activity and status

## Best Practices

### Data Management
- Always validate data before importing
- Use the CSV template for bulk imports
- Regularly backup important data
- Test changes in a staging environment

### Security
- Use strong passwords for admin accounts
- Regularly review user permissions
- Monitor admin activity logs
- Keep the system updated

### Performance
- Use filters to manage large datasets
- Export data for offline analysis
- Monitor system performance
- Optimize images and content

## Troubleshooting

### Common Issues
- **Login Issues**: Clear localStorage and try again
- **Import Errors**: Check CSV format and validation messages
- **Permission Errors**: Verify user role and permissions
- **Data Not Updating**: Refresh the page or check console for errors

### Support
- Check browser console for error messages
- Verify data format and validation rules
- Ensure proper authentication and permissions
- Contact system administrator for persistent issues

## Future Enhancements

### Planned Features
- **Advanced Analytics**: More detailed reporting and insights
- **API Integration**: Real backend API integration
- **File Management**: Image and media upload capabilities
- **Audit Logs**: Detailed activity tracking
- **Email Notifications**: Automated alerts and updates
- **Advanced Search**: Full-text search across all content
- **Bulk Operations**: Mass edit and update capabilities
- **Custom Fields**: Configurable data fields for different content types

---

*This admin panel provides a comprehensive solution for managing the Trust Spot Hub casino review website with an intuitive interface and powerful features.*
=======
# Admin Panel Documentation

## Overview
The Trust Spot Hub admin panel provides comprehensive management capabilities for all front-end content and functionality. The admin panel is accessible at `/admin` and requires authentication.

## Features

### 🔐 Authentication
- **Login URL**: `/admin/login`
- **Demo Credentials**: 
  - Username: `admin`
  - Password: `admin123`
- Session-based authentication with localStorage
- Automatic redirect to login for protected routes

### 📊 Dashboard (`/admin`)
- **Analytics Overview**: Total casinos, blog posts, users, and featured content
- **Recent Activity**: Latest casinos and blog posts
- **Quick Actions**: Direct access to common tasks
- **Real-time Statistics**: Live data from the admin context

### 🏢 Casino Management (`/admin/casinos`)
- **CRUD Operations**: Add, edit, delete casinos
- **Bulk Import**: CSV file upload for multiple casinos
- **Export Functionality**: Download casino data as CSV
- **Advanced Filtering**: Search, filter by status, sort by various criteria
- **Status Management**: Toggle active/inactive and featured status
- **Real-time Updates**: Changes reflect immediately on front-end

#### CSV Import Features:
- **Template Download**: Pre-formatted CSV template with all required fields
- **Validation**: Comprehensive data validation with detailed error reporting
- **Progress Tracking**: Real-time import progress with success/error counts
- **Error Handling**: Detailed validation errors with row-specific feedback

### 📝 Content Management (`/admin/content`)
- **Blog Posts**: Create, edit, publish, and manage blog content
- **Homepage Sections**: Enable/disable and reorder homepage content blocks
- **Content Organization**: Category-based filtering and sorting
- **Publishing Control**: Draft/published status management
- **View Analytics**: Track post views and engagement

### 👥 User Management (`/admin/users`)
- **Role-Based Access**: Admin, Moderator, and Editor roles
- **User CRUD**: Add, edit, and manage admin users
- **Permission System**: Different access levels for different roles
- **Activity Tracking**: Last login and creation timestamps
- **Status Management**: Activate/deactivate user accounts

## Data Management

### Global State Management
- **AdminContext**: Centralized state management for all admin operations
- **Real-time Updates**: Changes propagate immediately across the application
- **Data Persistence**: Mock data storage with localStorage integration
- **Type Safety**: Full TypeScript support with comprehensive interfaces

### Data Types
- **Casino**: Complete casino information including ratings, bonuses, games, etc.
- **BlogPost**: Blog content with metadata, categories, and publishing status
- **User**: Admin user accounts with roles and permissions
- **HomepageSection**: Configurable homepage content blocks

## User Roles & Permissions

### 🔑 Admin
- Full access to all features
- User management and role assignment
- System configuration
- Analytics and reporting
- All CRUD operations

### 👨‍💼 Moderator
- Casino and content management
- Blog post publishing
- Content moderation
- Analytics viewing
- Limited user management

### ✏️ Editor
- Content creation and editing
- Blog post management
- Basic casino information updates
- Limited analytics access
- No user management

## Technical Implementation

### Architecture
- **React 18** with TypeScript
- **React Router** for navigation
- **Context API** for state management
- **Shadcn/ui** components for consistent UI
- **Tailwind CSS** for styling
- **Responsive Design** for all screen sizes

### Key Components
- `AdminLayout`: Main layout with sidebar navigation
- `AdminDashboard`: Analytics and overview
- `AdminCasinos`: Casino management interface
- `AdminContent`: Content management system
- `AdminUsers`: User management interface
- `CSVUpload`: Bulk import functionality
- `AdminContext`: Global state management

### Security Features
- **Route Protection**: Authentication required for all admin routes
- **Session Management**: Token-based authentication
- **Input Validation**: Comprehensive data validation
- **Error Handling**: Graceful error management
- **CSRF Protection**: Secure form handling

## Usage Instructions

### Getting Started
1. Navigate to `/admin/login`
2. Use demo credentials: `admin` / `admin123`
3. Access the dashboard for an overview
4. Use the sidebar to navigate between sections

### Managing Casinos
1. Go to **Casinos** section
2. Use **Add Casino** for individual entries
3. Use **Import CSV** for bulk operations
4. Filter and search as needed
5. Edit or delete using the actions menu

### Content Management
1. Go to **Content** section
2. Switch between **Blog Posts** and **Homepage Sections**
3. Create new posts or manage existing content
4. Control publishing status and visibility

### User Administration
1. Go to **Users** section
2. Add new admin users with appropriate roles
3. Manage existing user permissions
4. Monitor user activity and status

## Best Practices

### Data Management
- Always validate data before importing
- Use the CSV template for bulk imports
- Regularly backup important data
- Test changes in a staging environment

### Security
- Use strong passwords for admin accounts
- Regularly review user permissions
- Monitor admin activity logs
- Keep the system updated

### Performance
- Use filters to manage large datasets
- Export data for offline analysis
- Monitor system performance
- Optimize images and content

## Troubleshooting

### Common Issues
- **Login Issues**: Clear localStorage and try again
- **Import Errors**: Check CSV format and validation messages
- **Permission Errors**: Verify user role and permissions
- **Data Not Updating**: Refresh the page or check console for errors

### Support
- Check browser console for error messages
- Verify data format and validation rules
- Ensure proper authentication and permissions
- Contact system administrator for persistent issues

## Future Enhancements

### Planned Features
- **Advanced Analytics**: More detailed reporting and insights
- **API Integration**: Real backend API integration
- **File Management**: Image and media upload capabilities
- **Audit Logs**: Detailed activity tracking
- **Email Notifications**: Automated alerts and updates
- **Advanced Search**: Full-text search across all content
- **Bulk Operations**: Mass edit and update capabilities
- **Custom Fields**: Configurable data fields for different content types

---

*This admin panel provides a comprehensive solution for managing the Trust Spot Hub casino review website with an intuitive interface and powerful features.*
>>>>>>> Stashed changes
