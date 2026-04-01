<template>
    <button 
        class="bg-teal-500 hover:bg-teal-400 duration-150 py-2.5 px-10 text-lg rounded-lg font-medium cursor-pointer disabled:bg-slate-800 disabled:cursor-not-allowed"
        :disabled="disabled"
    >
        <slot>{{ label }}</slot>
    </button>
</template>

<script setup lang="ts">

defineProps<{
    label: string;
    disabled: boolean;
}>()

</script>