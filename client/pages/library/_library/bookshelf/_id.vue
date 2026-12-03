<template>
  <div class="page" :class="streamLibraryItem ? 'streaming' : ''">
    <app-book-shelf-toolbar :page="id || ''" />
    <app-lazy-bookshelf :page="id || ''" />
  </div>
</template>

<script>
// Collection sort keys offered in the toolbar, plus the aliases the server accepts
const collectionsSortKeys = ['name', 'numBooks', 'addedAt', 'lastUpdate', 'totalDuration']
const collectionsSortAliases = { createdAt: 'addedAt', updatedAt: 'lastUpdate' }

export default {
  async asyncData({ params, query, store, redirect }) {
    var libraryId = params.library
    var libraryData = await store.dispatch('libraries/fetch', libraryId)
    if (!libraryData) {
      return redirect('/oops?message=Library not found')
    }

    // Apply the sort/filter from the URL query to the user settings for this page
    if (query.filter || query.sort || query.desc) {
      const sortDesc = query.desc == '0' ? false : query.desc == '1' ? true : undefined
      let settingsUpdate = null
      if (params.id === 'collections') {
        // Ignore unknown sort keys so they are not saved to the user settings
        const collectionsSortBy = collectionsSortAliases[query.sort] || query.sort
        settingsUpdate = {
          collectionsSortBy: collectionsSortKeys.includes(collectionsSortBy) ? collectionsSortBy : undefined,
          collectionsSortDesc: sortDesc
        }
      } else if (params.id === 'authors') {
        settingsUpdate = {
          authorSortBy: query.sort || undefined,
          authorSortDesc: sortDesc
        }
      } else {
        const isSeries = params.id === 'series'
        settingsUpdate = {
          [isSeries ? 'seriesFilterBy' : 'filterBy']: query.filter || undefined,
          [isSeries ? 'seriesSortBy' : 'orderBy']: query.sort || undefined,
          [isSeries ? 'seriesSortDesc' : 'orderDesc']: sortDesc
        }
      }
      store.dispatch('user/updateUserSettings', settingsUpdate)
    }

    // Redirect podcast libraries
    const library = libraryData.library
    if (library.mediaType === 'podcast' && (params.id === 'collections' || params.id === 'series' || params.id === 'authors')) {
      return redirect(`/library/${libraryId}`)
    }

    return {
      id: params.id || '',
      libraryId
    }
  },
  data() {
    return {}
  },
  computed: {
    streamLibraryItem() {
      return this.$store.state.streamLibraryItem
    }
  },
  methods: {}
}
</script>
