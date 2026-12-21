<template>
  <div
    class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-5"
  >
    <div class="bg-white rounded-xl shadow-xl max-w-3xl w-full p-6">
      <div class="flex flex-col md:flex-row gap-6">
        <!-- Image -->

        <img
          :src="book.image"
          :alt="book.title"
          class="w-full md:w-64 h-80 object-cover rounded-lg"
        />

        <!-- Information -->

        <div>
          <h2 class="text-3xl font-bold mb-3">
            {{ book.title }}
          </h2>

          <p>
            <strong>Author:</strong>
            {{ book.author }}
          </p>

          <p>
            <strong>Category:</strong>
            {{ book.category }}
          </p>

          <p class="text-blue-600 font-bold text-xl mt-2">${{ book.price }}</p>

          <p class="mt-4 text-gray-600">
            {{ book.description }}
          </p>

          <button
            @click="closeDetails"
            class="mt-6 bg-red-600 text-white px-5 py-2 rounded"
          >
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  book: Object,
});

const emit = defineEmits(["close"]);

function closeDetails() {
  emit("close");
}
</script>
