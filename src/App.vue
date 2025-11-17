<script setup>
import AnimatedNavbar from './components/AnimatedNavbar.vue'

const navbarItems = [
  { id: 'section1', label: 'Home' },
  { id: 'section2', label: 'About' },
  { id: 'section3', label: 'Services' },
  { id: 'section4', label: 'Portfolio' },
  { id: 'section5', label: 'Contact' }
]
</script>

<template>
  <div class="app">
    <AnimatedNavbar :items="navbarItems" />
    
    <!-- Main Content with 5 Sections -->
    <main class="main-content">
      <section id="section1" class="section">
        <h2>Section 1: Home</h2>
        <p>Welcome to the home section of the landing page.</p>
      </section>

      <section id="section2" class="section">
        <h2>Section 2: About</h2>
        <p>This is the about section of the landing page.</p>
      </section>

      <section id="section3" class="section">
        <h2>Section 3: Services</h2>
        <p>This is the services section of the landing page.</p>
      </section>

      <section id="section4" class="section">
        <h2>Section 4: Portfolio</h2>
        <p>This is the portfolio section of the landing page.</p>
      </section>

      <section id="section5" class="section">
        <h2>Section 5: Contact</h2>
        <p>This is the contact section of the landing page.</p>
      </section>
    </main>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  min-height: 100vh;
}

/* Main Content Styles */
.main-content {
  margin-top: 0; /* Navbar handles spacing */
}

.section {
  min-height: 100vh;
  padding: 4rem 2rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.section:nth-child(odd) {
  background-color: #f8f9fa;
}

.section:nth-child(even) {
  background-color: #ffffff;
}

.section h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: #2c3e50;
}

.section p {
  font-size: 1.2rem;
  color: #7f8c8d;
  max-width: 600px;
}

/* Responsive Design */
@media (max-width: 768px) {
  .section h2 {
    font-size: 2rem;
  }

  .section p {
    font-size: 1rem;
  }
}
</style>
