<template>
  <div
    class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition"
  >
    <img :src="book.image" :alt="book.title" class="w-full h-72 object-cover" />

    <div class="p-5">
      <h3 class="text-xl font-bold">
        {{ book.title }}
      </h3>

      <p class="text-gray-600">Author: {{ book.author }}</p>

      <p class="text-gray-600">Category: {{ book.category }}</p>

      <p class="text-blue-600 font-bold text-lg">${{ book.price }}</p>

      <div class="flex gap-3 mt-5">
        <button
          @click="viewDetails"
          class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded"
        >
          View Details
        </button>

        <button class="bg-green-600 text-white px-4 py-2 rounded">
          Add Cart
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  book: Object,
});

const emit = defineEmits(["view-details"]);

function viewDetails() {
  emit(
    "view-details",

    props.book,
  );
}
</script>
