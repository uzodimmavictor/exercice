<!-- components/Exo8.vue — EXO 8 VERSION CORRIGÉE -->
<template>
  <section class="bg-slate-100 py-6">
    <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8 bg-white shadow-lg border border-slate-300 p-6 sm:p-8 rounded-lg">
      <header class="mb-8">
        <h1 class="text-2xl sm:text-3xl font-bold text-slate-900">
          Exercice 8 – Accordéon accessible
        </h1>
        <p class="text-sm text-slate-600 mt-2">
          Un accordéon vrai et accessible : navigation au clavier, aria-expanded, sémantique propre.
        </p>
      </header>

      <div class="space-y-3">
        <!-- Items d'accordéon avec état géré -->
        <div
          v-for="item in items"
          :key="item.id"
          class="border border-slate-300 rounded-lg overflow-hidden"
        >
          <!-- Bouton accordéon accessible -->
          <button
            :aria-expanded="expandedId === item.id"
            :aria-controls="`panel-${item.id}`"
            @click="toggleAccordion(item.id)"
            class="w-full px-4 sm:px-6 py-4 text-left flex items-center justify-between bg-slate-50 hover:bg-slate-100 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-all"
          >
            <span class="text-sm sm:text-base font-semibold text-slate-900">
              {{ item.title }}
            </span>
            <span
              class="text-xl text-slate-600 transition-transform duration-300"
              :class="{ 'rotate-45': expandedId === item.id }"
            >
              +
            </span>
          </button>

          <!-- Contenu accordéon avec animation -->
          <transition
            enter-active-class="transition-all duration-300 ease-out"
            leave-active-class="transition-all duration-300 ease-in"
            enter-from-class="max-h-0 overflow-hidden opacity-0"
            enter-to-class="max-h-96 overflow-hidden opacity-100"
            leave-from-class="max-h-96 overflow-hidden opacity-100"
            leave-to-class="max-h-0 overflow-hidden opacity-0"
          >
            <div
              v-show="expandedId === item.id"
              :id="`panel-${item.id}`"
              class="px-4 sm:px-6 py-4 bg-white border-t border-slate-200 text-xs sm:text-sm text-slate-700 leading-relaxed"
            >
              {{ item.content }}
            </div>
          </transition>
        </div>
      </div>

      <p class="mt-8 text-xs sm:text-sm text-slate-600">
        ✓ Accordéon entièrement accessible : clavier, aria-*, sémantique HTML5, animations fluides.
      </p>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const expandedId = ref<number | null>(null)

const toggleAccordion = (id: number) => {
  expandedId.value = expandedId.value === id ? null : id
}

const items = [
  {
    id: 1,
    title: 'Pourquoi utiliser un accordéon dans une page de cours ?',
    content:
      'Les accordéons permettent de structurer des contenus longs (FAQ, consignes, documentation) sans surcharger la page. Ils sont très présents dans les interfaces modernes. Un accordéon bien implémenté améliore la lisibilité et l\'expérience utilisateur, notamment sur les appareils mobiles où l\'espace est limité.',
  },
  {
    id: 2,
    title: 'Qu\'est-ce qu\'un accordéon accessible ?',
    content:
      'Un accordéon accessible repose sur de vrais boutons (<button>), des attributs aria-expanded et aria-controls, des identifiants uniques pour lier le bouton et le panneau, et une gestion propre du focus clavier. Le but est que la navigation soit possible sans souris, et que les lecteurs d\'écran annoncent correctement l\'état ouvert/fermé.',
  },
  {
    id: 3,
    title: 'Que doivent faire vos étudiant·e·s dans cet exercice ?',
    content:
      'Ils doivent transformer une liste statique en un véritable accordéon : rendre les titres cliquables de façon accessible, permettre d\'ouvrir/fermer les panneaux, supprimer les hauteurs fixes qui tronquent le texte, améliorer la lisibilité sur mobile, et ajouter des animations fluides au clic.',
  },
]
</script>
