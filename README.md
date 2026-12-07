# Ex.06 Book Front Cover Page Design
## Date:26018825

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
<!DOCTYPE html>
<html>
<head>
    <title>Book Front Cover</title>
    {% load static %}
    <link rel="stylesheet" href="{% static 'bookcover/style.css' %}">
</head>
<body>

    <div class="book-cover">

        <p class="top-text">A JOURNEY THROUGH KNOWLEDGE</p>

        <h1>THE WORLD<br>OF<br>WONDERS</h1>

        <div class="line"></div>

        <p class="subtitle">
            Discover the beauty of learning
            and the secrets of the universe.
        </p>

        <div class="book-image">
            <img src="{% static 'bookcover/images/book.jpg' %}" alt="Book">
        </div>

        <p class="author">BY JOHN SMITH</p>

        <p class="bottom-text">LEARN • EXPLORE • DREAM</p>

    </div>

</body>
</html>



## OUTPUT:
<img width="1338" height="852" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/96765f46-0958-402c-b33d-e8a204ec07cb" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
