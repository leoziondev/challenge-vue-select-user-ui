<template>
  <div class="font-display bg-slate-950 w-full min-h-screen flex flex-col items-center justify-center">
    <div class="max-w-300 w-full flex flex-col items-center justify-center py-24 border border-slate-900 rounded-lg bg-background shadow-lg shadow-teal-500/10">
      <h1 class="text-teal-300 font-bold text-3xl mb-6">Select your role</h1>
      <p class="mb-10 text-white/55">To start your proect we need to customize your preferences</p>
      <div class="flex flex-col sm:flex-row gap-10" v-if="roles">
        <RoleCard
          v-for="(role, index) in roles"
          :key="role.title"
          :title="role.title"
          :image="role.image"
          :active="role.active"
          @click="selectRole(index)"
        />
      </div>
      <div class="flex gap-3 my-10">
        <span
          v-for="n in 4"
          :key="n"
          class="w-3 h-3 rounded-full bg-slate-900" 
          :class="{'bg-teal-300!' : n === 3}" 
        />
      </div>
      <BaseButton
        label="Next"
        :disabled="!isRoleSelected"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import IMG01 from './assets/img-01.svg'
import IMG02 from './assets/img-02.svg'
import IMG03 from './assets/img-03.svg'
import RoleCard from './components/RoleCard.vue'
import BaseButton from './components/BaseButton.vue'

const roles = ref([
  {
    title: 'UI/UX Designer',
    image: IMG01,
    active: false
  },
  {
    title: 'Web Developer',
    image: IMG02,
    active: false
  },
  {
    title: 'Graphic Designer',
    image: IMG03,
    active: false
  },
])

function selectRole(index: number) {
  const role = roles.value[index]

  if (role.active) {
    role.active = false
    return
  }

  roles.value.forEach((role) => (role.active = false))
  role.active = true
}

const isRoleSelected = computed(() => {
  return roles.value.some((role) => role.active)
})
</script>

<style scoped></style>
