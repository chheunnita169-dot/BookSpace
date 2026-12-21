<script setup>
import Header from '../components/Header.vue'
import Hero from '../components/Hero.vue'
import BookCard from '../components/BookCard.vue'
import Footer from '../components/Footer.vue'
</script>

<template>

<Header />

<Hero />

<section class="container mx-auto py-12">

<h2 class="text-3xl font-bold mb-8">
Featured Books
</h2>

<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">

<BookCard />
<BookCard />
<BookCard />
<BookCard />

</div>

</section>

<Footer />

</template>