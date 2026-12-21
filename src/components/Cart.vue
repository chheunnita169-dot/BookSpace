<template>
  <div class="mt-12 bg-white rounded-xl shadow-lg p-6">
    <h2 class="text-3xl font-bold mb-6">Shopping Cart</h2>

    <p v-if="cart.length === 0" class="text-gray-500">Your cart is empty.</p>

    <div
      v-for="item in cart"
      :key="item.id"
      class="border-b py-4 flex justify-between items-center"
    >
      <div>
        <h3 class="font-bold text-lg">
          {{ item.title }}
        </h3>

        <p>Price: ${{ item.price }}</p>
      </div>

      <div class="flex items-center gap-3">
        <button @click="decrease(item)" class="bg-gray-300 px-3 py-1 rounded">
          -
        </button>

        <span class="font-bold">
          {{ item.quantity }}
        </span>

        <button
          @click="increase(item)"
          class="bg-green-600 text-white px-3 py-1 rounded"
        >
          +
        </button>

        <button
          @click="removeItem(item.id)"
          class="bg-red-600 text-white px-3 py-1 rounded"
        >
          Remove
        </button>
      </div>
    </div>

    <div class="mt-6">
      <p class="text-xl">
        Total Books:

        <span class="font-bold">
          {{ totalBooks }}
        </span>
      </p>

      <p class="text-2xl text-blue-600 font-bold">
        Total Price: ${{ totalPrice }}
      </p>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  cart: Array,
});

// Increase quantity

function increase(item) {
  item.quantity++;
}

// Decrease quantity

function decrease(item) {
  if (item.quantity > 1) {
    item.quantity--;
  }
}

// Remove item

function removeItem(id) {
  const index = props.cart.findIndex((item) => item.id === id);

  props.cart.splice(index, 1);
}

// Total number of books

const totalBooks = computed(() => {
  return props.cart.reduce(
    (total, item) => total + item.quantity,

    0,
  );
});

// Total price

const totalPrice = computed(() => {
  return props.cart
    .reduce(
      (total, item) => total + item.price * item.quantity,

      0,
    )
    .toFixed(2);
});
</script>
