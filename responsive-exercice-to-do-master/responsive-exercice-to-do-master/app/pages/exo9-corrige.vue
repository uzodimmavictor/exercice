<!-- components/Exo9-corrige.vue — EXO 9 VERSION CORRIGÉE (performante) -->
<script setup lang="ts">
import { ref, computed } from 'vue'

type LogEntry = {
  id: number
  user: string
  action: string
  context: string
  timeAgo: string
}

// Génère la liste (150 entrées)
const users = ['Marc', 'Julie', 'Antoine', 'Clara', 'Luc', 'Emma', 'Rachid', 'Sofia']
const actions = [
  'a ouvert une page',
  'a modifié un layout',
  'a cassé la version mobile',
  'a lancé un test',
  'a revert un commit',
  'a créé un nouvel exercice',
  'a changé un breakpoint',
]
const contexts = [
  'Exercice 1',
  'Exercice 2',
  'Exercice 3',
  'Exercice 4',
  'Page d\'accueil',
  'Dashboard',
  'Section mobile',
]

const allLogs: LogEntry[] = Array.from({ length: 150 }, (_, i) => ({
  id: i + 1,
  user: users[i % users.length]!,
  action: actions[i % actions.length]!,
  context: contexts[i % contexts.length]!,
  timeAgo: `${(i % 12) + 1} min`,
}))

// Pagination
const currentPage = ref(1)
const itemsPerPage = 10

const paginatedLogs = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  return allLogs.slice(start, end)
})

const totalPages = computed(() => Math.ceil(allLogs.length / itemsPerPage))

const goToPage = (page: number) => {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
  }
}
</script>

<template>
  <section class="bg-slate-100 py-6">
    <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8 bg-white shadow-2xl border border-slate-300 rounded-lg overflow-hidden">
      <!-- Header optimisé -->
      <header class="px-6 sm:px-8 py-6 bg-gradient-to-r from-slate-900 via-slate-800 to-slate-900 text-white">
        <h1 class="text-2xl sm:text-3xl font-bold mb-1">
          Exercice 9 – Journal d'activité optimisé
        </h1>
        <p class="text-sm text-slate-200">
          Cette page utilise la pagination pour afficher 150 entrées efficacement, sans charger tout d'un coup.
        </p>
      </header>

      <!-- Barre d'infos -->
      <div class="px-6 sm:px-8 py-3 bg-slate-900 text-slate-100 flex items-center justify-between flex-wrap gap-2">
        <p class="text-xs">
          📊 Affichage optimisé : {{ itemsPerPage }} entrées par page sur {{ allLogs.length }} total.
        </p>
        <span class="text-xs bg-emerald-600 px-2 py-1 rounded-full font-semibold">
          ✓ Performance optimisée
        </span>
      </div>

      <!-- Liste paginée -->
      <main class="px-6 sm:px-8 py-6">
        <h2 class="text-lg sm:text-xl font-semibold text-slate-900 mb-6">
          Journal d'activité (page {{ currentPage }} / {{ totalPages }})
        </h2>

        <div class="space-y-2 mb-6">
          <article
            v-for="log in paginatedLogs"
            :key="log.id"
            class="flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-4 bg-slate-50 border border-slate-200 rounded-lg px-4 py-3 hover:bg-slate-100 transition-colors"
          >
            <!-- Badge index -->
            <div class="h-8 w-8 flex items-center justify-center rounded-full bg-blue-100 border border-blue-300 text-xs font-bold text-blue-700 flex-shrink-0">
              #{{ log.id }}
            </div>

            <!-- Détails -->
            <div class="flex-1 text-xs sm:text-sm">
              <p class="mb-1">
                <span class="font-semibold text-slate-900">{{ log.user }}</span>
                <span class="text-slate-600">{{ log.action }}</span>
                <span class="text-slate-500">dans</span>
                <span class="font-medium text-emerald-600">{{ log.context }}</span>
              </p>
              <p class="text-xs text-slate-500">
                Entrée paginée pour une meilleure performance au chargement.
              </p>
            </div>

            <!-- Temps -->
            <div class="text-xs text-slate-500 text-right flex-shrink-0">
              il y a {{ log.timeAgo }}
            </div>
          </article>
        </div>

        <!-- Pagination -->
        <div class="flex items-center justify-center gap-2 mt-8 pt-6 border-t border-slate-200">
          <button
            @click="goToPage(currentPage - 1)"
            :disabled="currentPage === 1"
            class="px-3 py-2 rounded-lg bg-slate-200 text-slate-900 text-sm font-semibold disabled:opacity-50 disabled:cursor-not-allowed hover:bg-slate-300 transition-colors"
          >
            ← Précédent
          </button>

          <div class="flex gap-1">
            <button
              v-for="page in totalPages"
              :key="page"
              @click="goToPage(page)"
              :class="{
                'bg-blue-600 text-white': currentPage === page,
                'bg-slate-200 text-slate-900 hover:bg-slate-300': currentPage !== page,
              }"
              class="w-8 h-8 rounded-lg text-sm font-semibold transition-colors"
            >
              {{ page }}
            </button>
          </div>

          <button
            @click="goToPage(currentPage + 1)"
            :disabled="currentPage === totalPages"
            class="px-3 py-2 rounded-lg bg-slate-200 text-slate-900 text-sm font-semibold disabled:opacity-50 disabled:cursor-not-allowed hover:bg-slate-300 transition-colors"
          >
            Suivant →
          </button>
        </div>

        <p class="mt-6 text-xs text-slate-600 text-center">
          ✓ Pagination efficace : seules les entrées visibles sont rendues, améliorant la performance et la réactivité.
        </p>
      </main>
    </div>
  </section>
</template>
