<template>
    <div 
        class="px-15 pt-12 pb-14 border border-slate-900 rounded-lg bg-slate-950 cursor-pointer"
        :class="{'shadow-lg shadow-teal-300/20' : active}"
    >
        <img :src="image" alt="title" class="max-w-37.5 w-full">
        <p
            class="mt-4 text-sm text-center"
            :class="{
                'text-teal-300' : active,
                'text-white' : !active
            }"    
        >{{ title }}</p>
    </div>
</template>

<script setup lang="ts">

defineProps<{
    title: string;
    image: string;
    active: boolean;
}>()

</script>