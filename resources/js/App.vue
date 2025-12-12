<template>
  <div id="app">
    <!-- Navbar -->
    <nav class="navbar">
      <div class="brand">
        <h1>Claire Toys</h1>
      </div>
      <ul class="nav-links">
        <li><a href="#" @click.prevent="currentPage = 'landing'" :class="{ active: currentPage === 'landing' }">Home</a></li>
        <li><a href="#" @click.prevent="currentPage = 'about'" :class="{ active: currentPage === 'about' }">About</a></li>
        <li><a href="#" @click.prevent="currentPage = 'products'" :class="{ active: currentPage === 'products' }">Products</a></li>
        <li><a href="#" @click.prevent="currentPage = 'contact'" :class="{ active: currentPage === 'contact' }">Contact</a></li>
      </ul>
    </nav>

    <main>
      <!-- Home Page -->
      <section v-if="currentPage === 'landing'" class="landing-page">
        <div class="hero">
          <img src="https://i.pinimg.com/1200x/14/aa/7f/14aa7f0f93c9ffc04076bfb6e38b603c.jpg" alt="Claire Toys">
          <div class="hero-text">
            <h2>Welcome to Claire Toys!</h2>
            <p>Fun, colorful, and safe toys that spark imagination for kids of all ages!</p>
            <button @click="currentPage='products'" class="btn-primary">See Products</button>
          </div>
        </div>
      </section>

      <!-- About Page -->
      <section v-if="currentPage === 'about'" class="about-page">
        <h2>About Claire Toys</h2>
        <p>For over a decade, Claire Toys has been inspiring kids to learn and play through safe, colorful, and creative toys. Every toy is designed to spark imagination and fun.</p>
        <div class="about-cards">
          <div class="card">
            <img src="https://i.pinimg.com/1200x/4d/1c/22/4d1c220d416d3a850fbd263f7cdc0fca.jpg" alt="Safe">
            <h3>Safe & Durable</h3>
            <p>Toys that pass all safety standards for worry-free fun.</p>
          </div>
          <div class="card">
            <img src="https://i.pinimg.com/1200x/83/d5/88/83d588ca0166d2d5c8681bb0341b12f6.jpg" alt="Creative Play">
            <h3>Creative Play</h3>
            <p>Designed to engage kids’ imagination and skills.</p>
          </div>
          <div class="card">
            <img src="https://i.pinimg.com/1200x/4d/1c/22/4d1c220d416d3a850fbd263f7cdc0fca.jpg" alt="Educational">
            <h3>Educational</h3>
            <p>Learning made fun through interactive toys and games.</p>
          </div>
        </div>
      </section>

      <!-- Products Page -->
      <section v-if="currentPage === 'products'" class="products-page">
        <h2>Our Products</h2>
        <div class="product-grid">
          <div class="product-card">
            <img src="https://i.pinimg.com/1200x/4f/9f/56/4f9f568edc93f4d35ee62200cb61e683.jpg" alt="Blocks">
            <h3>Building Blocks</h3>
            <p>Encourages creativity and problem-solving skills.</p>
          </div>
          <div class="product-card">
            <img src="https://i.pinimg.com/1200x/21/ff/af/21ffafc671d9050bafb220cfdceb8c39.jpg" alt="Stuffed Animals">
            <h3>Stuffed Animals</h3>
            <p>Soft and cuddly companions for playtime.</p>
          </div>
          <div class="product-card">
            <img src="https://i.pinimg.com/736x/ee/36/83/ee36834caf6cca0f023fe3a1c015560a.jpg" alt="Art Kits">
            <h3>Art & Craft Kits</h3>
            <p>Fun DIY projects to inspire young artists.</p>
          </div>
          <div class="product-card">
            <img src="https://i.pinimg.com/1200x/00/0d/11/000d11d205e365f4d8d30cfc0af8c65f.jpg" alt="Games">
            <h3>Educational Games</h3>
            <p>Learn while having fun with family and friends.</p>
          </div>
        </div>
      </section>

      <!-- Contact Page -->
      <section v-if="currentPage === 'contact'" class="contact-page">
        <h2>Contact Us</h2>
        <div class="contact-grid">
          <div class="contact-card">
            <h3>Email</h3>
            <p>info@clairetoys.com</p>
          </div>
          <div class="contact-card">
            <h3>Phone</h3>
            <p>+1 234 567 890</p>
          </div>
          <div class="contact-card">
            <h3>Address</h3>
            <p>123 Toy Street, Fun City</p>
          </div>
        </div>
        
      </section>
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      currentPage: 'landing'
    }
  }
}
</script>

<style scoped>
/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #ff8c94;
  padding: 1rem 2rem;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.brand h1 {
  color: #fff;
  font-family: 'Comic Sans MS', sans-serif;
  font-size: 2rem;
  text-shadow: 1px 1px 2px #00000050;
}

.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
}

.nav-links li a {
  color: #fff;
  font-weight: bold;
  text-decoration: none;
  font-size: 1.1rem;
  transition: all 0.3s;
}

.nav-links li a.active,
.nav-links li a:hover {
  color: #ffe066;
}

/* General Page */
main {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

/* Landing Page */
.landing-page {
  min-height: 80vh; /* reduce from 100vh to shrink vertically */
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #ffe6e6, #ffb3b3);
  border-radius: 12px;
  padding: 2rem; /* optional: gives space around the pink box */
  max-width: 1000px; /* limit the width of the pink section */
  margin: 0 auto; /* center horizontally */
}

.hero {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  max-width: 1000px;
  width: 100%;
  text-align: center;
}

.hero-text h2 {
  font-size: 3rem;
  color: #ff4d6d;
  margin-bottom: 1rem;
}

.hero-text p {
  font-size: 1.4rem;
  max-width: 450px;
  margin: 0 auto 1.5rem;
}

.btn-primary {
  background-color: #ff4d6d;
  color: #fff;
  border: none;
  padding: 0.8rem 2rem;
  border-radius: 12px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-primary:hover {
  transform: scale(1.05);
}

.hero img {
  width: 500px;
  height: 350px;
  object-fit: cover;
  border-radius: 16px;
}

/* About Page */
.about-page {
  background-color: #fff7e6;
  padding: 3rem 2rem;
  border-radius: 16px;
  text-align: center;
}

.about-page h2 {
  font-size: 2.8rem;
  color: #ff6f61;
  margin-bottom: 1rem;
}

.about-page p {
  font-size: 1.3rem;
  max-width: 750px;
  margin: 1rem auto 2rem;
}

.about-cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2rem;
}

.card {
  background-color: #fff;
  padding: 1rem;
  border-radius: 16px;
  width: 260px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  text-align: center;
}

.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 1rem;
}

.card h3 {
  color: #ff6f61;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.card p {
  font-size: 1rem;
}

/* Products Page */
.products-page {
  padding: 2rem;
}

.products-page h2 {
  font-size: 2.8rem;
  color: #ff6f61;
  text-align: center;
  margin-bottom: 2rem;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 2rem;
  justify-items: center;
}

.product-card {
  background-color: #fff0f0;
  padding: 1rem;
  border-radius: 16px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  transition: transform 0.2s;
  text-align: center;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-card img {
  width: 180px;
  height: 180px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 1rem;
}

.product-card h3 {
  color: #ff4d6d;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.product-card p {
  font-size: 1rem;
  color: #555;
}

/* Contact Page */
.contact-page {
  background: linear-gradient(135deg, #ffe066, #ff6f61);
  padding: 3rem 2rem;
  border-radius: 16px;
  color: #fff;
  text-align: center;
}

.contact-page h2 {
  font-size: 2.8rem;
  margin-bottom: 2rem;
}

.contact-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 2rem;
}

.contact-card {
  background: rgba(255, 255, 255, 0.2);
  padding: 1rem 2rem;
  border-radius: 16px;
  min-width: 180px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.contact-card h3 {
  margin-bottom: 0.5rem;
  font-size: 1.2rem;
}

.contact-card p {
  margin: 0;
  font-size: 1.1rem;
}

.contact-image {
  margin-top: 1rem;
}

.contact-image img {
  width: 500px;
  height: 300px;
  border-radius: 16px;
  object-fit: cover;
}
</style>
