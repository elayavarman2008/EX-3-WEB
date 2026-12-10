# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

<<<<<<< HEAD
## PROGRAM
=======

```
<!DOCTYPE html>
<html>
<head>
    <title>Add Student</title>
</head>
<body>

    <h1>Add Student</h1>

    <form method="POST">
        {% csrf_token %}

        Name:
        <input type="text" name="name" required>
        <br><br>

        Age:
        <input type="number" name="age" required>
        <br><br>

        Email:
        <input type="email" name="email" required>
        <br><br>

        Course:
        <input type="text" name="course" required>
        <br><br>

        <button type="submit">Add Student</button>
    </form>

    <br>
    <a href="/">Back</a>

</body>
</html>
```
```
<!DOCTYPE html>
<html>
<head>
    <title>Student Management</title>
</head>
<body>

    <h1>Student Management System</h1>

    <a href="/add/">Add Student</a>

    <h2>Student Records</h2>

    <table border="1" cellpadding="10">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Age</th>
            <th>Email</th>
            <th>Course</th>
            <th>Action</th>
        </tr>

        {% for student in students %}
        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.age }}</td>
            <td>{{ student.email }}</td>
            <td>{{ student.course }}</td>

            <td>
                <a href="/update/{{ student.id }}/">Edit</a>
                <a href="/delete/{{ student.id }}/">Delete</a>
            </td>
        </tr>
        {% endfor %}

    </table>

    </body>
    </html>
```
```
<!DOCTYPE html>
<html>
<head>
    <title>Update Student</title>
</head>
<body>

    <h1>Update Student</h1>

    <form method="POST">
        {% csrf_token %}

        Name:
        <input type="text" name="name"
               value="{{ student.name }}" required>
        <br><br>

        Age:
        <input type="number" name="age"
               value="{{ student.age }}" required>
        <br><br>

        Email:
        <input type="email" name="email"
               value="{{ student.email }}" required>
        <br><br>

        Course:
        <input type="text" name="course"
               value="{{ student.course }}" required>
        <br><br>

        <button type="submit">Update Student</button>
    </form>

    <br>
    <a href="/">Back</a>

    </body>
    </html>
```






## OUTPUT

<<<<<<< HEAD
=======
<img width="2012" height="781" alt="image" src="https://github.com/user-attachments/assets/eb1a2bc7-87ee-423d-9e2b-6443d29215df" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.
