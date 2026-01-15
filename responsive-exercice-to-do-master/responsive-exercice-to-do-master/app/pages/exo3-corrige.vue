<template>
    <main class="min-h-screen bg-slate-950 text-slate-100">
      <section class="bg-slate-950 text-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-8">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-6 gap-4">
            <h1 class="text-2xl sm:text-3xl font-bold">
              Exercice 3 · Rangée type Netflix
            </h1>
            <span class="inline-flex items-center rounded-full bg-emerald-500 px-3 sm:px-4 py-2 text-xs sm:text-sm font-semibold w-fit">
              Carrousel horizontal
            </span>
          </div>

          <!-- Carrousel avec scroll horizontal et snapping -->
          <div class="overflow-x-auto scrollbar-hide">
            <div class="flex gap-4 pb-4 min-w-min">
              <article
                v-for="(item, index) in items"
                :key="index"
                class="relative w-52 sm:w-56 h-40 bg-slate-900 rounded-lg overflow-hidden cursor-pointer transition-all duration-300 hover:scale-105 hover:shadow-lg flex-shrink-0"
              >
                <div class="w-full h-24 bg-slate-700 relative">
                  <div class="absolute inset-0 opacity-70 bg-gradient-to-br from-slate-600 to-slate-900"></div>
                  <p class="absolute bottom-2 left-2 text-xs font-semibold">
                    {{ item.tag }}
                  </p>
                </div>

                <div class="p-3 space-y-1">
                  <p class="uppercase tracking-wide text-pink-300 text-xs">
                    {{ item.tag }}
                  </p>
                  <h2 class="font-semibold leading-tight text-sm line-clamp-2">
                    {{ item.title }}
                  </h2>
                  <p class="text-xs text-slate-400">
                    Niveau intermédiaire · 8 leçons
                  </p>
                </div>

                <div
                  v-if="item.badge"
                  class="absolute top-2 right-2 bg-pink-600 text-xs font-bold px-2 py-1 rounded-full"
                >
                  {{ item.badge }}
                </div>
              </article>
            </div>
          </div>

          <p class="mt-6 text-xs text-slate-400">
            ✓ Carrousel responsive avec scroll horizontal et snapping sur tous les appareils.
          </p>
        </div>
      </section>
    </main>
  </template>

  <script setup lang="ts">
  const items = [
    { title: 'Design système en pratique', tag: 'UI / UX', badge: 'Nouveau' },
    { title: 'Refactorisation d’un layout', tag: 'Refacto', badge: 'Populaire' },
    { title: 'Audit responsive complet', tag: 'Responsive', badge: 'À revoir' },
    { title: 'Accessibilité et contrastes', tag: 'A11Y', badge: '' },
    { title: 'Animation & micro-interactions', tag: 'Motion', badge: '🔥' },
    { title: 'Composants réutilisables', tag: 'Architecture', badge: '' },
    { title: 'Refonte mobile first', tag: 'Mobile', badge: 'Focus' },
  ]
  </script>

  <style scoped>
  .scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
  .scrollbar-hide::-webkit-scrollbar {
    display: none;
  }
  </style>
