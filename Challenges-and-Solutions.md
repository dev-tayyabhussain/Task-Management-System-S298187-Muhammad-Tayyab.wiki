CORS Policy Error in Django & React
 Challenge:
When making API calls from React to Django, CORS policy errors were encountered.

 Solution:
Installed and configured django-cors-headers in Django to allow cross-origin requests.


***
Role-Based Access Control (RBAC) for Users
Challenge:
Standard users should only view and add tasks.
Admin users should have full CRUD access.
Solution:
Implemented Django permissions to restrict access based on user roles.

***

Database Design Complexity 
Challenge:
Managing tasks under multiple projects while ensuring user-task relationships required a clear database schema design.

Solution:
Used foreign keys and Many-to-One relationships in Django models.
Ensured cascading delete to prevent orphaned records.

