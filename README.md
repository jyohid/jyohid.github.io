
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AutoShow By Jyohid</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #080808;
    color: white;
}

header {
    background: #111;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #ff3131;
    font-size: 28px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: red;
}

.hero {
    min-height: 420px;
    background:
    linear-gradient(#0008,#0009),
    url("https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=1400")
    center/cover;
    display: flex;
    align-items: center;
    padding: 8%;
}

.hero h1 {
    font-size: 48px;
    margin-bottom: 15px;
}

.hero p {
    margin-bottom: 25px;
    color: #ddd;
}

.btn {
    background: #ff3131;
    color: white;
    border: none;
    padding: 12px 22px;
    border-radius: 5px;
    cursor: pointer;
    text-decoration: none;
}

.section {
    padding: 55px 8%;
}

.section h2 {
    text-align: center;
    font-size: 32px;
    margin-bottom: 35px;
}

.search {
    display: block;
    width: 100%;
    max-width: 450px;
    padding: 13px;
    margin: 0 auto 30px;
    background: #191919;
    color: white;
    border: 1px solid #555;
    border-radius: 5px;
}

.cars {
    display: grid;
    grid-template-columns:
    repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
}

.car {
    background: #181818;
    border-radius: 10px;
    overflow: hidden;
    transition: .3s;
    padding-bottom: 20px;
    text-align: center;
}

.car:hover {
    transform: translateY(-7px);
}

.car img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.car h3 {
    margin: 18px 0 10px;
}

.car p {
    color: #bbb;
}

.price {
    color: #ff3131 !important;
    font-size: 19px;
    margin: 15px;
}

.about {
    background: #151515;
    padding: 55px 10%;
    text-align: center;
    line-height: 1.8;
}

.about h2 {
    margin-bottom: 20px;
}

footer {
    background: black;
    padding: 25px;
    text-align: center;
    color: #aaa;
}

footer span {
    color: #ff3131;
}

@media(max-width:600px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav a {
        margin: 0 7px;
    }

    .hero h1 {
        font-size: 35px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>
    <div class="logo">AUTO SHOW</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#cars">Cars</a>
        <a href="#about">About</a>
    </nav>
</header>

<!-- HOME -->
<section class="hero" id="home">
    <div>
        <h1>DRIVE YOUR<br>DREAM CAR</h1>
        <p>Luxury Cars | Premium Cars | SUV Collection</p>
        <a href="#cars" class="btn">Explore Cars</a>
    </div>
</section>

<!-- CAR COLLECTION -->
<section class="section" id="cars">

    <h2>OUR VEHICLE COLLECTION</h2>

    <input
        type="text"
        id="search"
        class="search"
        placeholder="Search your favourite vehicle..."
    >

    <div class="cars" id="carList">

        <!-- SWIFT -->
        <div class="car">
            <img
            src="https://images.unsplash.com/photo-1583121274602-3e2820c69888?w=700"
            alt="Swift Car">

            <h3>Maruti Suzuki Swift</h3>
            <p>Premium Hatchback</p>
            <p class="price">₹6 - 10 Lakh</p>

            <button class="btn"
            onclick="showCar('Maruti Suzuki Swift')">
            View Details</button>
        </div>

        <!-- GLANZA -->
        <div class="car">
            <img
            src="https://images.unsplash.com/photo-1494976388531-d1058494cdd8?w=700"
            alt="Toyota Glanza">

            <h3>Toyota Glanza</h3>
            <p>Premium Hatchback</p>
            <p class="price">₹7 - 10 Lakh</p>

            <button class="btn"
            onclick="showCar('Toyota Glanza')">
            View Details</button>
        </div>

        <!-- FORTUNER -->
        <div class="car">
            <img
            src="https://images.unsplash.com/photo-1519641471654-76ce0107ad1b?w=700"
            alt="Toyota Fortuner">

            <h3>Toyota Fortuner</h3>
            <p>Luxury SUV</p>
            <p class="price">₹35 - 50 Lakh</p>

            <button class="btn"
            onclick="showCar('Toyota Fortuner')">
            View Details</button>
        </div>

        <!-- HONDA CITY -->
        <div class="car">
            <img
            src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=700"
            alt="Honda City">

            <h3>Honda City</h3>
            <p>Premium Sedan</p>
            <p class="price">₹12 - 17 Lakh</p>

            <button class="btn"
            onclick="showCar('Honda City')">
            View Details</button>
        </div>

        <!-- JEEP -->
        <div class="car">
            <img
            src="https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?w=700"
            alt="Jeep Compass">

            <h3>Jeep Compass</h3>
            <p>Premium SUV</p>
            <p class="price">₹18 - 30 Lakh</p>

            <button class="btn"
            onclick="showCar('Jeep Compass')">
            View Details</button>
        </div>

    </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">

    <h2>ABOUT AUTOSHOW</h2>

    <p>
        Welcome to AutoShow!
        Discover amazing vehicles,
        premium hatchbacks, luxury sedans
        and powerful SUVs in one place.
    </p>

    <br>

    <p>Website Owner: <b>Jyohid</b></p>

    <p>Designed and Developed by Jyohid</p>

</section>

<!-- FOOTER -->
<footer>
    <p>© 2026 AutoShow. All Rights Reserved.</p>
    <p>Created by <span>JYOHID</span></p>
</footer>

<!-- JAVASCRIPT -->
<script>

function showCar(name) {
    alert(
        "Welcome to AutoShow!\n\n" +
        "Selected Vehicle: " + name +
        "\n\nThank you for visiting!"
    );
}

// SEARCH VEHICLES
document.getElementById("search")
.addEventListener("input", function() {

    let searchValue = this.value.toLowerCase();

    let cars = document.querySelectorAll(".car");

    cars.forEach(function(car) {

        let carName =
        car.querySelector("h3").textContent.toLowerCase();

        if (carName.includes(searchValue)) {
            car.style.display = "block";
        } else {
            car.style.display = "none";
        }

    });

});

</script>

</body>
</html>
