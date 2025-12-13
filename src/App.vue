<script setup lang="ts">
import { ref, computed } from 'vue'
import CatCard, { type Cat } from './components/CatCard.vue'

const attaquants: Cat[] = [
  {
    id: 1,
    name: 'Archibait',
    categorie: 'Attaquant',
    power: 83,
    description:
      "Il a l'air mignon sur la miniature, mais en vrai c'est une arnaque : il est aigri.",
    path: '/images/cat-aigri.jpg',
  },
  {
    id: 2,
    name: 'Gucci',
    categorie: 'Attaquant',
    power: 75,
    description: "Égérie pour L'Oréal. Il ne marche pas, il défile.",
    path: '/images/cat-star.jpg',
  },
  {
    id: 3,
    name: 'Ping',
    categorie: 'Attaquant',
    power: 95,
    description: "Mords d'abord, miaule ensuite. Attention aux doigts.",
    path: '/images/cat-cros.jpg',
  },
]

const defenseurs: Cat[] = [
  {
    id: 4,
    name: 'Vynil',
    categorie: 'Defenseur',
    power: 102,
    description: "Ne t'entend pas, il a son casque. Une défense hermétique sur le beat.",
    path: '/images/cat-music.jpg',
  },
  {
    id: 5,
    name: 'Mochi',
    categorie: 'Defenseur',
    power: 79,
    description: "Immunité diplomatique. L'ennemi n'ose pas frapper une bouille pareille.",
    path: '/images/cat-gym.jpg',
  },
  {
    id: 6,
    name: 'Snorly',
    categorie: 'Defenseur',
    power: 84,
    description: 'Bloque le passage en faisant la sieste. Impossible à déplacer (12kg).',
    path: '/images/cat-dodo.jpg',
  },
]

const soigneurs: Cat[] = [
  {
    id: 7,
    name: 'Salem',
    categorie: 'Soigneur',
    power: 92,
    description:
      'Maître des arts mystiques. Il remonte le temps pour annuler tes erreurs tactiques.',
    path: '/images/cat-mage.jpg',
  },
  {
    id: 8,
    name: 'Aloe',
    categorie: 'Soigneur',
    power: 91,
    description: '100% Bio. Apaise les brûlures, les griffures et les ego blessés.',
    path: '/images/cat-fleur.jpg',
  },
  {
    id: 9,
    name: 'Swiffer',
    categorie: 'Soigneur',
    power: 83,
    description: 'Maniaque de la toilette. Il attrape la poussière et rend tes PV brillants.',
    path: '/images/cat-lavage.jpg',
  },
]

const selection = ref<{ attaquant: Cat | null; defenseur: Cat | null; soigneur: Cat | null }>({
  attaquant: null,
  defenseur: null,
  soigneur: null,
})

const choixCat = (cat: Cat) => {
  if (cat.categorie === 'Attaquant') {
    if (selection.value.attaquant?.id === cat.id) {
      selection.value.attaquant = null
    } else {
      selection.value.attaquant = cat
    }
  }
  if (cat.categorie === 'Defenseur') {
    if (selection.value.defenseur?.id === cat.id) {
      selection.value.defenseur = null
    } else {
      selection.value.defenseur = cat
    }
  }
  if (cat.categorie === 'Soigneur') {
    if (selection.value.soigneur?.id === cat.id) {
      selection.value.soigneur = null
    } else {
      selection.value.soigneur = cat
    }
  }
}

const powerTotale = computed(() => {
  let total = 0
  if (selection.value.attaquant) total += selection.value.attaquant.power
  if (selection.value.defenseur) total += selection.value.defenseur.power
  if (selection.value.soigneur) total += selection.value.soigneur.power
  return total
})

const equipe = computed(() => {
  return selection.value.attaquant && selection.value.defenseur && selection.value.soigneur
})

const nbEquipe = computed(() => {
  let count = 0
  if (selection.value.attaquant) count++
  if (selection.value.defenseur) count++
  if (selection.value.soigneur) count++
  return count
})
</script>

<template>
  <div class="container">
    <h1>Composition d'équipe</h1>

    <div class="summary" :class="{ complete: equipe }">
      <h2>Puissance de l'équipe : {{ powerTotale }} ⚡</h2>
      <p v-if="!equipe">
        Il manque des membres (
        {{ 3 - nbEquipe }} )
      </p>
      <p v-else>🔥 Équipe prête au combat ! 🔥</p>
    </div>

    <div class="columns">
      <div class="col">
        <h3>⚔️ Attaquants</h3>
        <CatCard
          v-for="cat in attaquants"
          :key="cat.id"
          :cat="cat"
          :isSelected="selection.attaquant?.id === cat.id"
          @select="choixCat"
        />
      </div>

      <div class="col">
        <h3>🛡️ Defenseurs</h3>
        <CatCard
          v-for="cat in defenseurs"
          :key="cat.id"
          :cat="cat"
          :isSelected="selection.defenseur?.id === cat.id"
          @select="choixCat"
        />
      </div>

      <div class="col">
        <h3>🧪 Soigneurs</h3>
        <CatCard
          v-for="cat in soigneurs"
          :key="cat.id"
          :cat="cat"
          :isSelected="selection.soigneur?.id === cat.id"
          @select="choixCat"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
  font-family: sans-serif;
}

@media (max-width: 768px) {
  .columns {
    flex-direction: column;
  }
}
</style>
