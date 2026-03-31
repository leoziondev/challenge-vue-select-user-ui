<script setup lang="ts"></script>

<template>
  <div class="bg-slate-950 w-full min-h-screen flex flex-col items-center justify-center">
    <div class="max-w-300 w-full flex flex-col items-center justify-center py-24 border border-slate-900 rounded-lg bg-background shadow-lg shadow-teal-500/10">
      <h1 class="text-teal-300 font-bold text-3xl mb-6">Select your role</h1>
      <p class="mb-10 text-white/55">To start your proect we need to customize your preferences</p>
      <div class="flex flex-col sm:flex-row gap-10">
        <div class="px-15 pt-12 pb-14 border border-slate-900 rounded-lg bg-slate-950 cursor-pointer">
          <img src="./assets/img-01.svg" alt="" class="max-w-37.5 w-full">
          <p class="mt-4 text-md text-center text-white">UI/UX Designer</p>
        </div>
        <div class="px-15 pt-12 pb-14 border border-slate-900 rounded-lg bg-slate-950 cursor-pointer">
          <img src="./assets/img-02.svg" alt="" class="max-w-37.5 w-full">
          <p class="mt-4 text-md text-center text-white">Web Developer</p>
        </div>
        <div class="px-15 pt-12 pb-14 border border-slate-900 rounded-lg bg-slate-950 cursor-pointer">
          <img src="./assets/img-03.svg" alt="" class="max-w-37.5 w-full">
          <p class="mt-4 text-md text-center text-white">Graphic Designer</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
