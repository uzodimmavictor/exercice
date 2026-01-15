<!-- components/Exo5-corrige.vue — EXO 5 VERSION CORRIGÉE -->
<template>
  <section class="bg-slate-100 min-h-screen py-6">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 bg-white shadow-lg border border-slate-300">
      <!-- Header sticky responsive -->
      <header class="sticky top-0 left-0 w-full bg-slate-900 text-white px-4 sm:px-6 lg:px-8 py-4 z-20 border-b border-slate-700">
        <h1 class="text-2xl sm:text-3xl font-bold">
          Liste des utilisateurs
        </h1>
        <p class="text-xs text-slate-300 mt-1">
          Affichage responsive avec sticky header
        </p>
      </header>

      <!-- Contenu avec flex responsive -->
      <div class="flex flex-col lg:flex-row gap-6 p-4 sm:p-6 lg:p-8">
        <!-- Aside sticky responsive -->
        <aside class="w-full lg:w-80 lg:sticky lg:top-24 h-fit bg-slate-50 border border-slate-300 p-4 rounded-lg lg:rounded-lg">
          <h2 class="text-lg sm:text-xl font-bold mb-3">
            Résumé équipe
          </h2>
          <p class="text-xs text-slate-600 mb-4">
            Cette colonne reste visible en scrollant sur desktop et se situe au-dessus sur mobile.
          </p>

          <div class="space-y-3 text-sm">
            <div class="flex justify-between items-center pb-2 border-b border-slate-200">
              <span>Total utilisateurs</span>
              <span class="font-bold">128</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-slate-200">
              <span>Actifs</span>
              <span class="font-bold text-emerald-600">96</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-slate-200">
              <span>En pause</span>
              <span class="font-bold text-amber-600">18</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-slate-200">
              <span>Inactifs</span>
              <span class="font-bold text-red-600">14</span>
            </div>
          </div>

          <div class="mt-6">
            <label class="block text-sm font-semibold mb-2">Filtrer par rôle</label>
            <select class="w-full border border-slate-400 px-3 py-2 text-sm rounded-lg hover:border-slate-500 focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option>Tous</option>
              <option>Design</option>
              <option>Développement</option>
              <option>Produit</option>
            </select>
          </div>
        </aside>

        <!-- Main content responsive -->
        <main class="flex-1 border border-slate-200 rounded-lg overflow-hidden">
          <div class="bg-slate-50 px-4 sm:px-6 py-4 border-b border-slate-200">
            <h2 class="text-lg sm:text-xl font-bold">
              Utilisateurs
            </h2>
          </div>

          <ul class="divide-y divide-slate-200 max-h-[600px] overflow-y-auto">
            <li
              v-for="user in users"
              :key="user.id"
              class="flex flex-col sm:flex-row sm:items-center gap-4 p-4 sm:p-6 hover:bg-slate-50 transition-colors"
            >
              <img
                :src="user.avatar"
                :alt="user.name"
                class="w-12 h-12 sm:w-14 sm:h-14 rounded-full object-cover bg-slate-300 flex-shrink-0"
              />
              <div class="flex-1 min-w-0">
                <p class="text-sm sm:text-base font-bold text-slate-900">
                  {{ user.name }}
                </p>
                <p class="text-xs sm:text-sm text-slate-600">
                  {{ user.role }} · {{ user.team }}
                </p>
              </div>
              <div class="text-xs sm:text-sm text-slate-600">
                <p>{{ user.status }}</p>
                <p class="text-slate-500">{{ user.lastActive }}</p>
              </div>
            </li>
          </ul>
        </main>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const users = [
  {
    id: 1,
    name: 'Luc Jean',
    role: 'IA Artist',
    team: 'IA Start-up',
    status: 'Actif',
    lastActive: 'il y a 2 h',
    avatar: 'https://images.pexels.com/photos/614810/pexels-photo-614810.jpeg',
  },
  {
    id: 2,
    name: 'Julie Martin',
    role: 'UI Designer',
    team: 'Design System',
    status: 'Actif',
    lastActive: 'il y a 15 min',
    avatar: 'https://images.pexels.com/photos/415829/pexels-photo-415829.jpeg',
  },
  {
    id: 3,
    name: 'Antoine Durand',
    role: 'Développeur Frontend',
    team: 'Interface',
    status: 'En pause',
    lastActive: 'hier',
    avatar: 'https://images.pexels.com/photos/2379004/pexels-photo-2379004.jpeg',
  },
  {
    id: 4,
    name: 'Clara Rossi',
    role: 'Data Analyst',
    team: 'Insights',
    status: 'Actif',
    lastActive: 'il y a 5 min',
    avatar: 'https://images.pexels.com/photos/1181519/pexels-photo-1181519.jpeg',
  },
  {
    id: 5,
    name: 'Luc Moreau',
    role: 'DevOps Engineer',
    team: 'Infrastructure',
    status: 'Inactif',
    lastActive: 'il y a 10 j',
    avatar: 'https://images.pexels.com/photos/712513/pexels-photo-712513.jpeg',
  },
]
</script>
