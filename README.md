* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: #f8f9fa;
    color: #333;
}

/* Navigation */
header {
    background-color: #850000;
    position: sticky;
    top: 0;
    z-index: 100;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 6%;
}

.logo {
    color: white;
    font-size: 27px;
    font-weight: bold;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 22px;
}

.navbar ul li a {
    color: white;
    text-decoration: none;
    font-size: 15px;
}

.navbar ul li a:hover {
    color: #ffcccc;
}

/* Home */
.hero {
    min-height: 480px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 60px 20px;
    background: linear-gradient(135deg, #650000, #d71920);
    color: white;
}

.hero-content {
    max-width: 800px;
}

.hero h1 {
    font-size: 43px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 18px;
    line-height: 1.7;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    background-color: white;
    color: #a00000;
    padding: 13px 25px;
    margin: 8px;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
}

.btn.secondary {
    background-color: #222;
    color: white;
}

.btn:hover {
    transform: translateY(-3px);
}

/* General Sections */
section:not(.hero) {
    padding: 65px 8%;
    text-align: center;
}

section h2 {
    color: #990000;
    font-size: 30px;
    margin-bottom: 30px;
}

/* Dashboard */
.dashboard-container {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.card {
    background-color: white;
    padding: 35px;
    width: 240px;
    border-radius: 12px;
    box-shadow: 0 3px 15px rgba(0,0,0,0.1);
}

.card h3 {
    color: #c00000;
    font-size: 35px;
    margin-bottom: 10px;
}

/* Forms */
form {
    max-width: 500px;
    margin: auto;
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 3px 15px rgba(0,0,0,0.1);
}

input, select {
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 15px;
}

button {
    background-color: #a00000;
    color: white;
    padding: 13px 25px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 16px;
    margin-top: 10px;
}

button:hover {
    background-color: #d00000;
}

/* Find Donors */
#find input, #find select {
    max-width: 250px;
    margin: 10px;
}

/* About */
#about p {
    max-width: 800px;
    margin: auto;
    line-height: 1.9;
    font-size: 17px;
}

/* Footer */
footer {
    background-color: #222;
    color: white;
    text-align: center;
    padding: 30px;
    line-height: 2;
}

/* Mobile Responsive */
@media (max-width: 768px) {
    .navbar {
        flex-direction: column;
        gap: 18px;
    }

    .navbar ul {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero h1 {
        font-size: 30px;
    }

    .dashboard-container {
        flex-direction: column;
        align-items: center;
    }
}
