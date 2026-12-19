# Ex.06 Book Front Cover Page Design
## Date: 8.12.2026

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
```
<!DOCTYPE html>
<html>
<head>
    <title>Book Cover</title>

    <style>
        body {
            background-color: #f5e6d3;
            font-family: Arial, sans-serif;
            text-align: center;
        }

        .cover {
            width: 350px;
            height: 480px;
            background-color: #355c50;
            color: white;
            margin: 50px auto;
            padding: 20px;
            border: 5px solid #d6b878;
            box-sizing: border-box;
        }

        h1 {
            font-size: 35px;
            margin-top: 50px;
        }

        img {
            width: 180px;
            height: 170px;
            object-fit: cover;
            border-radius: 10px;
        }

        p {
            font-size: 18px;
            margin-top: 30px;
        }

        .author {
            margin-top: 45px;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="cover">

        <h1>THE MAGIC OF NATURE</h1>

        <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=400"
             alt="Beautiful nature">

        <p>A Beautiful Journey Through Nature</p>

        <p class="author">By Prethal Sri</p>

    </div>

</body>
</html>
```


## OUTPUT:

<img width="553" height="593" alt="image" src="https://github.com/user-attachments/assets/40d807cb-a8dd-422c-82ce-25e30457ec66" />

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
