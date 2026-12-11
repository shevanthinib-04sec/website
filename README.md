# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
# HOME
```
<!DOCTYPE html>
<html>
<head>
    <title>AAHARAM - Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Header Section -->
<header>
    <h1>🍽️ AAHARAM</h1>
    <p>Taste That Feels Like Home!</p>
</header>

<!-- Navigation Bar -->
<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<!-- Welcome Section -->
<section class="hero">
    <h2>Welcome to AAHARAM</h2>
    <p>Enjoy fresh, tasty and delicious food with us.</p>
    <a href="menu.html" class="btn">
        Explore Our Menu
    </a>
</section>

<!-- About Section -->
<section class="about">
    <h2>About Our Restaurant</h2>

    <p>
        AAHARAM is a family restaurant offering
        delicious food, friendly service and a pleasant
        dining experience. We serve fresh and tasty food
        prepared with love and care.
    </p>
</section>

<!-- Features Section -->
<section class="features">
    <h2>Why Choose Us?</h2>

    <div class="food-container">

        <div class="food">
            <h3>🍕 Fresh Food</h3>
            <p>Fresh ingredients and delicious taste.</p>
        </div>

        <div class="food">
            <h3>🛵 Fast Delivery</h3>
            <p>Quick and safe home delivery.</p>
        </div>

        <div class="food">
            <h3>😊 Best Service</h3>
            <p>Friendly service and happy moments.</p>
        </div>

    </div>
</section>

<!-- Footer -->
<footer>
    <p>© 2026 AAHARAM Hotel & Restaurant.
    All Rights Reserved.</p>
</footer>

</body>
</html>
```
# MENU
```
<!DOCTYPE html>
<html>
<head>
    <title>AAHARAM - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Header Section -->
<header>
    <h1>🍽️ AAHARAM</h1>
    <p>Our Delicious Food Menu</p>
</header>

<!-- Navigation Bar -->
<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<!-- Food Menu Section -->
<section>
    <h2>Our Food Menu</h2>

    <div class="food-container">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=500"
                 alt="Paneer Butter Masala">
            <h3>Paneer Butter Masala</h3>
            <p>₹180</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500"
                 alt="Paneer Pizza">
            <h3>Paneer Pizza</h3>
            <p>₹250</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500"
                 alt="Chicken Burger">
            <h3>Chicken Burger</h3>
            <p>₹120</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=500"
                 alt="Idli with Coconut Chutney">
            <h3>Idli with Coconut Chutney</h3>
            <p>₹90</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=500"
                 alt="Veg Samosa">
            <h3>Veg Samosa</h3>
            <p>₹40</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=500"
                 alt="Chocolate Ice Cream">
            <h3>Chocolate Ice Cream</h3>
            <p>₹80</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=500"
                 alt="Paneer Roast">
            <h3>Paneer Roast</h3>
            <p>₹50</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=500"
                 alt="Butter Chicken">
            <h3>Butter Chicken</h3>
            <p>₹220</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500"
                 alt="Cheese Pizza">
            <h3>Cheese Pizza</h3>
            <p>₹160</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=500"
                 alt="Vanilla Ice Cream">
            <h3>Caramelised Vanilla Ice Cream</h3>
            <p>₹70</p>
        </div>

    </div>
</section>

<!-- Footer -->
<footer>
    <p>© 2026 AAHARAM Hotel & Restaurant.
    All Rights Reserved.</p>
</footer>

</body>
</html>
```
# CONTACT
```<!DOCTYPE html>
<html>
<head>
    <title>AAHARAM - Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Header Section -->
<header>
    <h1>🍽️ AAHARAM</h1>
    <p>We Would Love to Hear From You!</p>
</header>

<!-- Navigation Bar -->
<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<!-- Contact Information Section -->
<section>
    <h2>Contact Us</h2>

    <div class="contact-info">

        <h3>📧 Email</h3>
        <p>aaharam@example.com</p>

        <h3>📞 Phone</h3>
        <p>9876543210</p>

        <h3>📍 Location</h3>
        <p>Chennai, Tamil Nadu</p>

    </div>
</section>

<!-- Feedback Section -->
<section>
    <h2>Send Your Feedback</h2>

    <form id="contactForm">

        <input type="text"
               placeholder="Your Name"
               required>

        <input type="email"
               placeholder="Your Email"
               required>

        <textarea placeholder="Write Your Message"
                  rows="5"
                  required></textarea>

        <button type="submit" class="btn">
            Submit Feedback
        </button>

    </form>

    <p id="feedbackMessage"></p>

</section>

<!-- Footer -->
<footer>
    <p>© 2026 AAHARAM Hotel & Restaurant.
    All Rights Reserved.</p>
</footer>

<!-- JavaScript File -->
<script src="script.js"></script>

</body>
</html>
```
# ADMINISTRATION
```
<!DOCTYPE html>
<html>
<head>
    <title>AAHARAM - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Header Section -->
<header>
    <h1>🍽️ AAHARAM</h1>
    <p>Administration Dashboard</p>
</header>

<!-- Navigation Bar -->
<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<!-- Admin Dashboard -->
<section>
    <h2>Admin Dashboard</h2>

    <p>Welcome to AAHARAM Administration!</p>

    <div class="food-container">

        <div class="food">
            <h3>Total Food Items</h3>
            <h2 id="foodCount">10</h2>
        </div>

        <div class="food">
            <h3>Total Orders</h3>
            <h2>25</h2>
        </div>

        <div class="food">
            <h3>Customers</h3>
            <h2>40</h2>
        </div>

    </div>
</section>

<!-- Add New Food Item -->
<section class="admin-form">

    <h2>Add New Food Item</h2>

    <form id="foodForm">

        <input type="text"
               id="foodName"
               placeholder="Enter Food Name"
               required>

        <input type="number"
               id="foodPrice"
               placeholder="Enter Food Price"
               required min="1">

        <button type="submit" class="btn">
            Add Food Item
        </button>

    </form>

    <!-- Food Management -->
    <h2>Food Management</h2>

    <ul id="foodList">

        <li>Paneer Butter Masala - ₹180</li>
        <li>Cheese Pizza - ₹250</li>
        <li>Veg Burger - ₹120</li>
        <li>Masala Dosa - ₹90</li>
        <li>Veg Samosa - ₹40</li>
        <li>Vanilla Ice Cream - ₹80</li>
        <li>Soft Idli - ₹50</li>
        <li>Chicken Curry - ₹220</li>
        <li>Veg Pasta - ₹160</li>
        <li>Chocolate Donut - ₹70</li>

    </ul>

</section>

<!-- Footer -->
<footer>
    <p>© 2026 AAHARAM Hotel & Restaurant.
    All Rights Reserved.</p>
</footer>

<!-- JavaScript File -->
<script src="script.js"></script>

</body>
</html>
```
# STYLE.CSS
```
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background-color: #fffaf0;
    color: #333;
    text-align: center;
    font-size: 13px;
}

header {
    background-color: #922900;
    color: white;
    padding: 10px;
}

header h1 {
    font-size: 22px;
    margin-bottom: 4px;
}

header p {
    font-size: 12px;
}

nav {
    background-color: #333;
    padding: 9px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 12px;
    font-size: 12px;
    font-weight: bold;
}

nav a:hover {
    color: orange;
}

section {
    padding: 18px 12px;
}

section h2 {
    color: #873719;
    font-size: 19px;
    margin-bottom: 12px;
}

.hero {
    background: linear-gradient(
        rgba(0,0,0,0.55),
        rgba(0,0,0,0.55)
    ), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1400");
    background-size: cover;
    background-position: center;
    color: white;
    padding: 55px 15px;
}

.hero h2 {
    color: white;
    font-size: 24px;
}

.hero p {
    margin: 10px;
}

.btn {
    display: inline-block;
    background-color: #922900;
    color: white;
    padding: 8px 14px;
    border: none;
    border-radius: 4px;
    text-decoration: none;
    font-size: 12px;
    cursor: pointer;
}

.btn:hover {
    background-color: #c34b18;
}

.about {
    background-color: #fff0d8;
}

.about p {
    max-width: 650px;
    margin: auto;
    line-height: 1.5;
    font-size: 13px;
}

.food-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    margin: 12px auto;
    max-width: 1000px;
}

.food {
    background-color: #fff0dc;
    width: 155px;
    padding: 9px;
    border-radius: 8px;
    box-shadow: 0 2px 5px #ccc;
}

.food img {
    width: 100%;
    height: 90px;
    object-fit: cover;
    border-radius: 5px;
}

.food h3 {
    color: #873719;
    font-size: 13px;
    margin: 7px 0;
}

.food p {
    font-size: 12px;
    font-weight: bold;
}

.admin-form form,
#contactForm {
    display: flex;
    flex-direction: column;
    gap: 8px;
    width: 90%;
    max-width: 320px;
    margin: 12px auto;
}

input, textarea {
    padding: 8px;
    font-size: 12px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

.contact-info {
    background-color: #fff0dc;
    padding: 15px;
    max-width: 350px;
    margin: auto;
    border-radius: 8px;
}

.contact-info h3 {
    color: #873719;
    margin: 8px;
    font-size: 14px;
}

#foodList {
    list-style: none;
    max-width: 350px;
    margin: auto;
}

#foodList li {
    background-color: white;
    padding: 7px;
    margin: 4px;
    text-align: left;
    border-radius: 4px;
    font-size: 12px;
}

footer {
    background-color: #333;
    color: white;
    padding: 9px;
    margin-top: 10px;
    font-size: 11px;
}

@media (max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 5px;
    }

    .food {
        width: 140px;
    }
}
```
# JS
```
// Add new food items in Administration page

const foodForm = document.getElementById("foodForm");

if (foodForm) {
    foodForm.addEventListener("submit", function(event) {
        event.preventDefault();

        const name = document.getElementById("foodName").value;
        const price = document.getElementById("foodPrice").value;

        const foodList = document.getElementById("foodList");

        const li = document.createElement("li");
        li.textContent = name + " - ₹" + price;

        foodList.appendChild(li);

        const count = document.getElementById("foodCount");
        count.textContent = foodList.children.length;

        foodForm.reset();

        alert("Food item added successfully!");
    });
}


// Contact form feedback message

const contactForm = document.getElementById("contactForm");

if (contactForm) {
    contactForm.addEventListener("submit", function(event) {
        event.preventDefault();

        document.getElementById("feedbackMessage").textContent =
            "Thank you! Your feedback has been submitted.";

        contactForm.reset();
    });
}
```
# OUTPUT:
# HOME
<img width="1920" height="1020" alt="Screenshot 2026-12-11 220229" src="https://github.com/user-attachments/assets/69fc75f7-9c36-4e0d-a983-f516694a7831" />
# MENU
<img width="1920" height="1020" alt="Screenshot 2026-12-11 220309" src="https://github.com/user-attachments/assets/db1b34df-677e-4a98-87d8-38e3bb7b502d" />
# CONTACT
#<img width="1920" height="1020" alt="Screenshot 2026-12-11 220421" src="https://github.com/user-attachments/assets/8328b2c6-d810-4533-90e7-b2b0e992ac13" />
# ADMINISTRATION
<img width="1920" height="1020" alt="Screenshot 2026-12-11 220335" src="https://github.com/user-attachments/assets/d6d0aa61-ce9f-417b-9b55-90ad303d10ff" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
