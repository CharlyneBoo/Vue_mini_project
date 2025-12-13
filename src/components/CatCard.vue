<script setup lang="ts">
export interface Cat {
  id: number
  name: string
  categorie: 'Attaquant' | 'Defenseur' | 'Soigneur'
  power: number
  description: string
  path: string
}

defineProps<{
  cat: Cat
  isSelected: boolean
}>()

const emit = defineEmits<{
  (e: 'select', cat: Cat): void
}>()
</script>

<template>
  <div class="card" :class="{ active: isSelected }" @click="emit('select', cat)">
    <div class="card-header">
      <span class="name">{{ cat.name }}</span>
      <span class="power">{{ cat.power }} ⚡</span>
    </div>

    <div class="image-container">
      <img class="picture" :src="cat.path" :alt="cat.name" />
    </div>

    <p class="desc">{{ cat.description }}</p>
  </div>
</template>

<style scoped>
.card {
  background-color: #252525;
  border-radius: 6px;
  padding: 12px;
  margin-bottom: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
  border: 2px solid transparent;
}

.card:hover {
  background-color: var(--bg-hover);
}

.card.active {
  background-color: var(--bg-hover);
  border-color: var(--accent-green);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.name {
  font-weight: 700;
  font-size: 0.95rem;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 70%;
}

.power {
  color: var(--accent-green);
  font-weight: 700;
  font-size: 0.9rem;
}

.image-container {
  width: 100%;
  aspect-ratio: 1 / 1;
  margin-bottom: 8px;
  border-radius: 4px;
  overflow: hidden;
  background-color: #000;
}

.picture {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* --- LA DESCRIPTION --- */
.desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  line-height: 1.3;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-top: 0;
}
</style>
