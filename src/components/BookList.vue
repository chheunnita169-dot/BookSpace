<template>
  <section class="container mx-auto px-6 py-12">
    <h2 class="text-4xl font-bold text-center mb-10">Book Collection</h2>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
      <BookCard
        v-for="book in books"
        :key="book.id"
        :book="book"
        @view-details="showDetails"
      />
    </div>

    <!-- Detail Modal -->

    <BookDetails
      v-if="selectedBook"
      :book="selectedBook"
      @close="closeDetails"
    />
  </section>
</template>

<script setup>
import { ref } from "vue";

import BookCard from "./BookCard.vue";

import BookDetails from "./BookDetails.vue";

const selectedBook = ref(null);

const books = [
  {
    id: 1,

    title: "The Great Gatsby",

    author: "F. Scott Fitzgerald",

    category: "Novel",

    price: 12.99,

    image: "https://picsum.photos/300/400?1",

    description: "A classic novel about love, wealth and the American dream.",
  },

  {
    id: 2,

    title: "Clean Code",

    author: "Robert C. Martin",

    category: "Programming",

    price: 29.99,

    image: "https://picsum.photos/300/400?2",

    description:
      "A programming book about writing clean and maintainable code.",
  },

  {
    id: 3,

    title: "Atomic Habits",

    author: "James Clear",

    category: "Self Help",

    price: 19.99,

    image: "https://picsum.photos/300/400?3",

    description: "A book about building good habits and improving yourself.",
  },

  {
    id: 4,

    title: "Harry Potter",

    author: "J.K Rowling",

    category: "Fantasy",

    price: 15.99,

    image: "https://picsum.photos/300/400?4",

    description: "A fantasy story about a young wizard and his adventure.",
  },
];

function showDetails(book) {
  selectedBook.value = book;
}

function closeDetails() {
  selectedBook.value = null;
}
</script>
