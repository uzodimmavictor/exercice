<!-- components/Exo7-corrige.vue — EXO 7 VERSION CORRIGÉE (performante) -->
<template>
  <main class="bg-slate-100 py-6">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 bg-white shadow-lg border border-slate-300">
      <!-- Hero avec image optimisée -->
      <header class="flex flex-col md:flex-row">
        <div class="flex-1 p-6 sm:p-8 flex flex-col justify-center">
          <h1 class="text-2xl sm:text-3xl font-bold text-slate-900 mb-2">
            Exercice 7 – Page optimisée
          </h1>
          <p class="text-sm text-slate-600 mb-4">
            Cette page utilise le lazy loading pour charger les images seulement quand elles sont proches de la zone visible.
          </p>
          <p class="text-xs text-slate-500">
            Imaginez un contexte mobile avec un réseau lent : cette approche améliore drastiquement l'expérience.
          </p>
        </div>
        <div class="flex-1 h-64 md:h-auto bg-slate-300">
          <img
            src="https://images.pexels.com/photos/2706379/pexels-photo-2706379.jpeg"
            alt="Illustration hero"
            class="w-full h-full object-cover"
          />
        </div>
      </header>

      <!-- Section de cartes avec lazy loading -->
      <section class="px-6 sm:px-8 py-8">
        <h2 class="text-xl font-semibold text-slate-900 mb-6">
          Articles & contenus (lazy loading activé)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <article
            v-for="item in items"
            :key="item.id"
            class="bg-slate-50 border border-slate-200 rounded-lg overflow-hidden hover:shadow-lg transition-shadow flex flex-col"
          >
            <!-- Image avec lazy loading -->
            <div class="h-40 bg-slate-300 overflow-hidden">
              <img
                :src="item.image"
                :alt="item.title"
                class="w-full h-full object-cover"
                loading="lazy"
              />
            </div>
            <div class="p-4 flex flex-col flex-1">
              <p class="text-xs uppercase tracking-wide text-slate-500 mb-1">
                {{ item.category }}
              </p>
              <h3 class="text-sm font-semibold text-slate-900 mb-2 line-clamp-2">
                {{ item.title }}
              </h3>
              <p class="text-xs text-slate-600 flex-1 mb-3 line-clamp-3">
                {{ item.description }}
              </p>
              <p class="text-xs text-slate-500">
                ⏱️ {{ item.readTime }} min
              </p>
            </div>
          </article>
        </div>
      </section>

      <!-- Section lourde avec lazy loading -->
      <section class="px-6 sm:px-8 pb-8">
        <h2 class="text-xl font-semibold text-slate-900 mb-3">
          Section "analyses lourdes"
        </h2>
        <p class="text-sm text-slate-600 mb-6">
          Cette section est chargée progressivement. Les images ne se chargent que lorsqu'elles deviennent proches de la zone visible.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div class="bg-slate-50 border border-slate-200 p-4 rounded-lg flex flex-col sm:flex-row gap-4">
            <img
              src="https://images.pexels.com/photos/6476584/pexels-photo-6476584.jpeg"
              alt="Analyse 1"
              class="w-full sm:w-32 h-24 object-cover rounded flex-shrink-0"
              loading="lazy"
            />
            <div class="flex-1">
              <h3 class="text-sm font-semibold mb-1">
                Rapport détaillé sur les temps de chargement
              </h3>
              <p class="text-xs text-slate-600">
                Étude complète des temps de chargement sur différentes configurations réseau et devices.
              </p>
            </div>
          </div>

          <div class="bg-slate-50 border border-slate-200 p-4 rounded-lg flex flex-col sm:flex-row gap-4">
            <img
              src="https://images.pexels.com/photos/6476589/pexels-photo-6476589.jpeg"
              alt="Analyse 2"
              class="w-full sm:w-32 h-24 object-cover rounded flex-shrink-0"
              loading="lazy"
            />
            <div class="flex-1">
              <h3 class="text-sm font-semibold mb-1">
                Comparaison des stratégies de lazy loading
              </h3>
              <p class="text-xs text-slate-600">
                Panorama des approches possibles pour différer le chargement des ressources non critiques.
              </p>
            </div>
          </div>
        </div>

        <p class="mt-6 text-xs text-slate-600">
          ✓ Images optimisées avec lazy loading natif pour une meilleure performance.
        </p>
      </section>
    </div>
  </main>
</template>

<script setup lang="ts">
const items = [
  {
    id: 1,
    title: 'Observer le comportement des utilisateurs',
    category: 'Analyse',
    description:
      'Comment la latence et la lenteur de chargement impactent les taux de rebond sur les pages riches.',
    readTime: 7,
    image: 'https://images.pexels.com/photos/1181671/pexels-photo-1181671.jpeg',
  },
  {
    id: 2,
    title: 'Comprendre les priorités de chargement',
    category: 'Performance',
    description:
      'Décider quelles ressources doivent être chargées immédiatement, et lesquelles peuvent attendre.',
    readTime: 5,
    image: 'https://images.pexels.com/photos/1181467/pexels-photo-1181467.jpeg',
  },
  {
    id: 3,
    title: 'Structurer une homepage orientée performance',
    category: 'Design',
    description:
      'Réorganiser le contenu pour limiter le poids de la partie visible au premier rendu.',
    readTime: 6,
    image: 'https://images.pexels.com/photos/196655/pexels-photo-196655.jpeg',
  },
  {
    id: 4,
    title: 'Quand le lazy loading devient indispensable',
    category: 'Performance',
    description:
      'Cas concrets où le lazy loading d\'images et de sections lourdes change radicalement l\'expérience.',
    readTime: 4,
    image: 'https://images.pexels.com/photos/196644/pexels-photo-196644.jpeg',
  },
  {
    id: 5,
    title: 'Éviter les pièges du faux "infinite scroll"',
    category: 'UX',
    description:
      'Comprendre quand la charge progressive est utile, et quand elle complique l\'expérience.',
    readTime: 8,
    image: 'https://images.pexels.com/photos/1181263/pexels-photo-1181263.jpeg',
  },
  {
    id: 6,
    title: 'Construire des pages pédagogiques performantes',
    category: 'Pédagogie',
    description:
      'Appliquer ces principes dans des contextes d\'enseignement, comme vos exercices de responsive.',
    readTime: 9,
    image: 'https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg',
  },
]
</script>
