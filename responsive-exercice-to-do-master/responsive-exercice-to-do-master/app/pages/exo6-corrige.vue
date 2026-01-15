<!-- components/Exo6-bug.vue — EXO 6 VERSION CORRIGÉE -->
<template>
  <section class="bg-slate-100 py-6">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 bg-white shadow-lg border border-slate-300">
      <!-- Header responsive -->
      <header class="px-4 sm:px-6 lg:px-8 py-4 border-b border-slate-300">
        <div class="flex items-center justify-between gap-4 mb-4">
          <div class="flex items-center gap-3">
            <div class="h-10 w-10 bg-slate-900 text-white flex items-center justify-center text-lg font-bold rounded-lg">
              E6
            </div>
            <div>
              <h1 class="text-xl sm:text-2xl font-bold text-slate-900">
                Masonry & Filtres
              </h1>
              <p class="text-xs text-slate-500">
                Menu et cartes responsive
              </p>
            </div>
          </div>
        </div>

        <!-- Navigation responsive -->
        <nav class="flex flex-wrap gap-3 sm:gap-6 text-xs sm:text-sm font-semibold">
          <a href="#" class="text-slate-900 hover:text-blue-600">Accueil</a>
          <a href="#" class="text-slate-500 hover:text-slate-900">Contenus</a>
          <a href="#" class="text-slate-500 hover:text-slate-900">Statistiques</a>
          <a href="#" class="text-slate-500 hover:text-slate-900">Paramètres</a>
        </nav>
      </header>

      <!-- Barre de filtres responsive et scrollable -->
      <div class="px-4 sm:px-6 lg:px-8 py-4 border-b border-slate-300">
        <p class="text-xs text-slate-500 mb-3">
          Filtres contenus (scroll sur mobile)
        </p>

        <div class="overflow-x-auto">
          <div class="flex gap-2 sm:gap-3 min-w-min">
            <button class="px-3 sm:px-4 py-2 bg-slate-900 text-white text-xs font-semibold rounded-lg hover:bg-slate-800 whitespace-nowrap">
              Tous
            </button>
            <button class="px-3 sm:px-4 py-2 bg-slate-200 text-slate-700 text-xs font-semibold rounded-lg hover:bg-slate-300 whitespace-nowrap">
              Articles longs
            </button>
            <button class="px-3 sm:px-4 py-2 bg-slate-200 text-slate-700 text-xs font-semibold rounded-lg hover:bg-slate-300 whitespace-nowrap">
              Courtes notes
            </button>
            <button class="px-3 sm:px-4 py-2 bg-slate-200 text-slate-700 text-xs font-semibold rounded-lg hover:bg-slate-300 whitespace-nowrap">
              Analyses
            </button>
            <button class="px-3 sm:px-4 py-2 bg-slate-200 text-slate-700 text-xs font-semibold rounded-lg hover:bg-slate-300 whitespace-nowrap">
              Rapports
            </button>
            <button class="px-3 sm:px-4 py-2 bg-slate-200 text-slate-700 text-xs font-semibold rounded-lg hover:bg-slate-300 whitespace-nowrap">
              Archives
            </button>
          </div>
        </div>
      </div>

      <!-- Contenu principal -->
      <div class="px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
        <h2 class="text-lg sm:text-xl font-bold text-slate-900 mb-6">
          Contenus recommandés
        </h2>

        <!-- Grille responsive masonry-like -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <article
            v-for="card in cards"
            :key="card.id"
            class="bg-slate-50 border border-slate-200 rounded-lg overflow-hidden hover:shadow-lg transition-shadow flex flex-col"
          >
            <!-- Image responsive -->
            <div class="h-40 sm:h-48 w-full bg-gradient-to-br from-slate-400 to-slate-600"></div>

            <div class="p-4 flex flex-col flex-1">
              <p class="text-xs uppercase tracking-wide text-slate-500 mb-2">
                {{ card.category }}
              </p>
              <h3 class="text-sm font-semibold text-slate-900 mb-2 line-clamp-2">
                {{ card.title }}
              </h3>
              <p class="text-xs text-slate-600 mb-3 line-clamp-2 flex-1">
                {{ card.description }}
              </p>

              <!-- Graphique engagment -->
              <div class="pt-3 border-t border-slate-200">
                <p class="text-xs text-slate-600 mb-2">Engagement</p>
                <div class="flex h-2 gap-1">
                  <div class="flex-1 bg-emerald-400 rounded-sm"></div>
                  <div class="flex-1 bg-amber-400 rounded-sm"></div>
                  <div class="flex-1 bg-red-400 rounded-sm"></div>
                  <div class="flex-1 bg-slate-300 rounded-sm"></div>
                </div>
              </div>
            </div>
          </article>
        </div>

        <p class="mt-6 text-xs text-slate-600">
          ✓ Grille responsive, filtres scrollables, cartes adaptées à tous les appareils.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const cards = [
  {
    id: 1,
    title: 'Analyse approfondie de la navigation mobile',
    category: 'Analyse',
    description:
      'Un tour d\'horizon des patterns de navigation mobile utilisés par les grands médias, avec un focus sur l\'ergonomie.',
  },
  {
    id: 2,
    title: 'Résumé quotidien des flux de dépêches',
    category: 'Note courte',
    description:
      'Une synthèse très courte des flux de dépêches reçus sur les dernières 24h, filtrée par pertinence.',
  },
  {
    id: 3,
    title: 'Rapport mensuel de performance éditoriale',
    category: 'Rapport',
    description:
      'Visualisation des volumes de publication, engagement, temps de lecture, et répartition par thématique.',
  },
  {
    id: 4,
    title: 'Étude comparative des newsletters politiques',
    category: 'Analyse',
    description:
      'Comparaison des formats, des fréquences d\'envoi, et des niveaux d\'engagement sur plusieurs newsletters.',
  },
  {
    id: 5,
    title: 'Fiche mémo : bonnes pratiques responsive',
    category: 'Mémo',
    description:
      'Une fiche synthétique pour se rappeler des pièges classiques en responsive design sur des pages riches en contenu.',
  },
  {
    id: 6,
    title: 'Archive : premiers prototypes de PolitWire',
    category: 'Archive',
    description:
      'Retour sur les tout premiers prototypes de la plateforme, avec captures d\'écran et commentaires.',
  },
]
</script>
