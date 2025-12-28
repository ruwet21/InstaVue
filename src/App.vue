<script setup>
import { ref, reactive } from "vue"; // 1. Import reactivity yang dibutuhkan

// State untuk data foto
const photos = ref([
  {
    id: 1,
    url: "https://picsum.photos/200",
    title: "Sunset View",
    likes: 0,
  },
  {
    id: 2,
    url: "https://picsum.photos/200/300?random=2",
    title: "Mountain Hike",
    likes: 0,
  },
]);

// State untuk filter mode (boolean: true = grayscale, false = normal)
const isGrayscale = ref(false); // 2. Definisikan reactive state awal

// Function untuk menambah like pada foto tertentu
const handleLike = (photoId) => {
  // Cari foto berdasarkan ID
  const targetPhoto = photos.value.find((p) => p.id === photoId);
  if (targetPhoto) {
    targetPhoto.likes++; // 3. Update jumlah likes
  }
};

// Function untuk toggle filter mode
const toggleFilter = () => {
  isGrayscale.value = !isGrayscale.value;
};
</script>

<template>
  <div class="min-h-screen bg-gray-50 p-8 font-sans">
    <div class="flex justify-between items-center mb-8 max-w-2xl mx-auto">
      <h1 class="text-3xl font-extrabold text-gray-800">📸 InstaVue</h1>

      <button
        @click="toggleFilter"
        :class="
          isGrayscale
            ? 'bg-gray-800 text-white'
            : 'bg-white text-gray-800 border'
        "
        class="px-4 py-2 rounded-full shadow transition-colors font-medium cursor-pointer"
      >
        {{ isGrayscale ? "Mode: B&W" : "Mode: Color" }}
      </button>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 max-w-2xl mx-auto">
      <div
        v-for="photo in photos"
        :key="photo.id"
        class="bg-white p-4 rounded-xl shadow-lg hover:shadow-xl transition-shadow"
      >
        <div class="overflow-hidden rounded-lg mb-4">
          <img
            :src="photo.url"
            :alt="photo.title"
            class="w-full h-48 object-cover transition-all duration-500"
            :class="{ grayscale: isGrayscale }"
          />
        </div>

        <div class="flex justify-between items-end">
          <div>
            <h3 class="font-bold text-lg">{{ photo.title }}</h3>
            <p class="text-gray-500 text-sm">
              {{ photo.likes }} orang menyukai ini
            </p>
          </div>

          <button
            @click.stop="handleLike(photo.id)"
            class="flex items-center gap-1 text-pink-500 hover:text-pink-600 transition-transform active:scale-95"
          >
            <span class="text-2xl">❤️</span>
            <span class="font-bold">Like</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
