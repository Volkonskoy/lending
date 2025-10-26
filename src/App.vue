<template>
  <div class="container">
    <nav-bar></nav-bar>
    <main-section></main-section>
    <client-section></client-section>
    <help-section></help-section>
    <about-section></about-section>
    <products-section></products-section>
    <reviews-section></reviews-section>
    <Footer></Footer>
  </div>
</template>

<script>
  import NavBar from './components/NavBar.vue';
  import MainSection from './components/MainSection.vue';
  import ClientSection from './components/ClientSection.vue';
  import HelpSection from './components/HelpSection/HelpSection.vue';
  import AboutSection from './components/AboutSection.vue';
  import ProductsSection from './components/ProductsSection.vue';
  import ReviewsSection from './components/ReviewsSection.vue';
  import Footer from './components/Footer.vue';

  export default {
    components: {
      NavBar, 
      MainSection, 
      ClientSection, 
      HelpSection, 
      AboutSection, 
      ProductsSection,
      ReviewsSection,
      Footer
    }
  }
</script>

<style>
  .container {
    max-width: 1260px;
    width: 100%;
    margin: 0 auto;
    padding-bottom: 30px;
  }
</style>