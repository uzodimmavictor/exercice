<template>
  <section class="bg-slate-100 py-8">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 bg-white shadow-lg border border-slate-300">
      <!-- Header -->
      <div class="px-4 sm:px-6 lg:px-8 py-6 border-b border-slate-300 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <h1 class="text-2xl sm:text-4xl font-bold text-slate-900">
            Tableau de bord responsive
          </h1>
          <p class="text-xs text-slate-500 mt-1">
            Exercice 4 – Version corrigée
          </p>
        </div>
        <button class="px-6 sm:px-8 py-2 sm:py-3 bg-slate-900 text-white text-sm sm:text-base font-semibold rounded-lg hover:bg-slate-800 transition-colors whitespace-nowrap">
          Nouvelle vue
        </button>
      </div>

      <!-- Tabs scrollables responsive -->
      <div class="px-4 sm:px-6 lg:px-8 border-b-2 border-slate-300 overflow-x-auto">
        <div class="flex gap-4 sm:gap-8 text-xs sm:text-sm font-semibold uppercase tracking-wide min-w-min py-4">
          <button class="pb-3 border-b-2 border-blue-600 text-blue-600 whitespace-nowrap">
            Vue principale
          </button>
          <button class="pb-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 whitespace-nowrap">
            Détails
          </button>
          <button class="pb-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 whitespace-nowrap">
            Performances
          </button>
          <button class="pb-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 whitespace-nowrap">
            Paramètres avancés
          </button>
          <button class="pb-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 whitespace-nowrap">
            Historique
          </button>
        </div>
      </div>

      <!-- Contenu principal responsive -->
      <div class="px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
        <!-- Grille responsive -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6 mb-8">
          <!-- Carte 1 -->
          <div class="bg-slate-50 border border-slate-300 p-4 rounded-lg">
            <h2 class="text-base sm:text-lg font-bold mb-2">Activité</h2>
            <p class="text-xs text-slate-600 mb-3">
              Dernières actions utilisateurs.
            </p>
            <ul class="space-y-2 text-xs leading-relaxed">
              <li>• Marc a modifié un layout.</li>
              <li>• Julie a cassé la version mobile.</li>
              <li>• Antoine a poussé en production.</li>
              <li>• Clara a re-codé la grille.</li>
              <li>• Luc a supprimé les breakpoints.</li>
            </ul>
          </div>

          <!-- Carte 2 -->
          <div class="bg-slate-50 border border-slate-300 p-4 rounded-lg">
            <h2 class="text-base sm:text-lg font-bold mb-2">Statistiques</h2>
            <p class="text-xs text-slate-600 mb-4">
              Aperçu rapide (responsive).
            </p>
            <div class="grid grid-cols-3 gap-2 text-center">
              <div>
                <p class="font-semibold text-slate-800 text-sm">Sessions</p>
                <p class="text-base font-bold">1 248</p>
              </div>
              <div>
                <p class="font-semibold text-slate-800 text-sm">Utilisateurs</p>
                <p class="text-base font-bold">326</p>
              </div>
              <div>
                <p class="font-semibold text-slate-800 text-sm">Conversions</p>
                <p class="text-base font-bold">4,3%</p>
              </div>
            </div>
          </div>

          <!-- Carte 3 -->
          <div class="bg-slate-50 border border-slate-300 p-4 rounded-lg">
            <h2 class="text-base sm:text-lg font-bold mb-3">Filtres</h2>
            <form class="space-y-3 text-xs">
              <div class="flex flex-col">
                <label class="mb-1 font-medium">Période</label>
                <select class="border border-slate-300 px-2 py-1 rounded text-sm">
                  <option>7 jours</option>
                  <option>30 jours</option>
                  <option>90 jours</option>
                </select>
              </div>
              <div class="flex flex-col">
                <label class="mb-1 font-medium">Vue</label>
                <select class="border border-slate-300 px-2 py-1 rounded text-sm">
                  <option>Desktop</option>
                  <option>Mobile</option>
                  <option>Tablet</option>
                </select>
              </div>
              <div class="flex flex-col gap-2">
                <label class="flex items-center space-x-2">
                  <input type="checkbox" class="rounded" />
                  <span>Inclure les erreurs</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input type="checkbox" class="rounded" />
                  <span>Données brutes</span>
                </label>
              </div>
              <button
                type="button"
                class="mt-2 w-full bg-slate-900 text-white py-2 text-xs font-semibold rounded-lg hover:bg-slate-800"
              >
                Appliquer
              </button>
            </form>
          </div>
        </div>

        <!-- Tableau responsive -->
        <div class="border border-slate-300 rounded-lg overflow-hidden">
          <div class="bg-slate-900 text-white px-4 sm:px-6 py-3 text-base sm:text-lg font-semibold">
            Détails des événements
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-xs sm:text-sm">
              <thead class="bg-slate-100 border-b border-slate-300">
                <tr>
                  <th class="text-left px-4 py-2 font-semibold">Date</th>
                  <th class="text-left px-4 py-2 font-semibold">Utilisateur</th>
                  <th class="text-left px-4 py-2 font-semibold">Action</th>
                  <th class="text-left px-4 py-2 font-semibold">Résultat</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2">2025-09-12</td>
                  <td class="px-4 py-2">Marc</td>
                  <td class="px-4 py-2">Modif layout</td>
                  <td class="px-4 py-2">Casse mobile</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2">2025-09-13</td>
                  <td class="px-4 py-2">Julie</td>
                  <td class="px-4 py-2">Ajout tabs</td>
                  <td class="px-4 py-2">Scroll h.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2">2025-09-14</td>
                  <td class="px-4 py-2">Antoine</td>
                  <td class="px-4 py-2">Suppression BP</td>
                  <td class="px-4 py-2">Version figée</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <p class="mt-4 text-xs text-slate-500">
          ✓ Tableau de bord entièrement responsive : grille adaptative, tabs scrollables, hauteurs flexibles.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>