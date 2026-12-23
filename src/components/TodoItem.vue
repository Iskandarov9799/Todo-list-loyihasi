<script setup>
defineProps({
  text: { type: String, required: true }
})
defineEmits(['delete'])
</script>

<template>
  <li class="item">
    <span class="text">{{ text }}</span>
    <button class="delete" type="button" aria-label="Delete" @click="$emit('delete')">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor"
        stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 6h18M8 6V4h8v2M19 6l-1 15H6L5 6M10 11v6M14 11v6" />
      </svg>
    </button>
  </li>
</template>

<style scoped>
.item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 5px 10px;
  background: #cddfe4;
  border: 1px solid #a9b4b8;
  border-radius: 5px;
}

.text {
  font-size: 15px;
  min-width: 0;
  overflow-wrap: anywhere;
}

.delete {
  flex-shrink: 0;
  width: 40px;
  height: 38px;
  display: grid;
  place-items: center;
  border: none;
  border-radius: 5px;
  background: #1f24a0;
  color: #fff;
  cursor: pointer;
}

.delete:hover {
  background: #15197a;
}
</style>
