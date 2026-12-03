<template>
  <modals-modal v-model="show" name="collections" :processing="processing" :width="500" :height="'unset'">
    <template #outer>
      <div class="absolute top-0 left-0 p-5 w-2/3 overflow-hidden pointer-events-none">
        <p class="text-3xl text-white truncate">{{ title }}</p>
      </div>
    </template>

    <div ref="container" class="w-full rounded-lg bg-bg box-shadow-md overflow-y-auto overflow-x-hidden" style="max-height: 80vh">
      <div v-if="show" class="w-full h-full">
        <div class="py-4 px-4">
          <h1 v-if="!showBatchCollectionModal" class="text-2xl">{{ $strings.LabelAddToCollection }}</h1>
          <h1 v-else class="text-2xl">{{ $getString('LabelAddToCollectionBatch', [selectedBookIds.length]) }}</h1>
        </div>
        <div v-if="showFilter" class="px-4 pb-2">
          <ui-text-input v-model="filterText" :placeholder="$strings.PlaceholderSearch" clearable class="w-full text-sm" />
        </div>
        <div class="w-full overflow-y-auto overflow-x-hidden max-h-96">
          <!-- Skip the list animation while filtering so hundreds of rows don't animate out at once -->
          <transition-group :name="filterTextNormalized ? 'list-instant' : 'list-complete'" tag="div">
            <template v-for="item in sortedCollections">
              <modals-collections-collection-item :key="item.collection.id" :collection="item.collection" :is-book-included="item.isBookIncluded" :book-cover-aspect-ratio="bookCoverAspectRatio" :class="{ 'list-complete-item': !filterTextNormalized }" @add="addToCollection" @remove="removeFromCollection" @close="show = false" />
            </template>
          </transition-group>
        </div>
        <div v-if="filterTextNormalized && collections.length && !sortedCollections.length" class="flex h-16 items-center justify-center text-center px-2">
          <p class="text-gray-200">{{ $strings.MessageNoResults }}</p>
        </div>
        <div v-if="collectionsLoaded && !collections.length" class="flex h-32 items-center justify-center text-center px-2">
          <div>
            <p class="text-xl mb-2">{{ $strings.MessageNoCollections }}</p>
            <div class="text-sm flex items-center justify-center text-gray-200">
              <p>{{ $strings.MessageBookshelfNoCollectionsHelp }}</p>
              <ui-tooltip :text="$strings.LabelClickForMoreInfo" class="inline-flex ml-2">
                <a href="https://audiobookshelf.org/docs/documentation/libraries/common-content/playlists" target="_blank" class="inline-flex">
                  <span class="material-symbols text-xl w-5 text-gray-200">help_outline</span>
                </a>
              </ui-tooltip>
            </div>
          </div>
        </div>

        <div class="w-full h-px bg-white/10" />
        <form @submit.prevent="submitCreateCollection">
          <div class="flex px-4 py-2 items-center text-center border-b border-white/10 text-white/80">
            <div class="grow px-2">
              <ui-text-input v-model="newCollectionName" :placeholder="$strings.PlaceholderNewCollection" class="w-full" />
            </div>
            <ui-btn type="submit" color="bg-success" :padding-x="4" class="h-10">{{ $strings.ButtonCreate }}</ui-btn>
          </div>
        </form>
      </div>
    </div>
  </modals-modal>
</template>

<script>
// Same collator options the server uses for sort=name, used to place new or renamed collections in the list.
// The browser locale can differ from the server's, so positions may shift slightly when the modal is reopened.
const nameCollator = new Intl.Collator(undefined, { numeric: true, sensitivity: 'base' })

// Show the name filter input when there are more collections than this
const FILTER_MIN_COLLECTIONS = 10

export default {
  data() {
    return {
      newCollectionName: '',
      processing: false,
      // Light collections (first 2 books + libraryItemIds), kept local because
      // pages/collection/_id.vue reads libraries.collections and needs expanded books
      collections: [],
      collectionsLoaded: false,
      loadRequestId: 0,
      filterText: ''
    }
  },
  watch: {
    show(newVal) {
      if (newVal) {
        this.filterText = ''
        this.loadCollections()
        this.newCollectionName = ''
      } else {
        this.pendingSocketEvents = []
        this.$store.commit('setSelectedLibraryItem', null)
      }
    }
  },
  computed: {
    show: {
      get() {
        return this.$store.state.globals.showCollectionsModal
      },
      set(val) {
        this.$store.commit('globals/setShowCollectionsModal', val)
      }
    },
    title() {
      if (this.showBatchCollectionModal) {
        return this.$getString('MessageItemsSelected', [this.selectedBookIds.length])
      }
      return this.selectedLibraryItem ? this.selectedLibraryItem.media.metadata.title : ''
    },
    bookCoverAspectRatio() {
      return this.$store.getters['libraries/getBookCoverAspectRatio']
    },
    selectedLibraryItem() {
      return this.$store.state.selectedLibraryItem
    },
    selectedLibraryItemId() {
      return this.selectedLibraryItem ? this.selectedLibraryItem.id : null
    },
    selectedIds() {
      if (this.showBatchCollectionModal) return this.selectedBookIds
      return this.selectedLibraryItemId ? [this.selectedLibraryItemId] : []
    },
    showFilter() {
      return this.collections.length > FILTER_MIN_COLLECTIONS
    },
    filterTextNormalized() {
      if (!this.showFilter) return ''
      return this.normalizeForFilter(this.filterText)
    },
    sortedCollections() {
      const included = []
      const notIncluded = []
      for (const collection of this.collections) {
        if (this.filterTextNormalized && !this.normalizeForFilter(collection.name).includes(this.filterTextNormalized)) continue

        // In batch mode only show collection added if all books are in the collection
        const collectionItemIds = new Set(collection.libraryItemIds)
        const isBookIncluded = this.selectedIds.length > 0 && this.selectedIds.every((id) => collectionItemIds.has(id))
        if (isBookIncluded) included.push({ collection, isBookIncluded })
        else notIncluded.push({ collection, isBookIncluded })
      }
      // Collections that include the book(s) first, otherwise keep the server order (natural sort by name)
      return included.concat(notIncluded)
    },
    showBatchCollectionModal() {
      return this.$store.state.globals.showBatchCollectionModal
    },
    selectedBookIds() {
      return (this.$store.state.globals.selectedMediaItems || []).map((i) => i.id)
    },
    currentLibraryId() {
      return this.$store.state.libraries.currentLibraryId
    }
  },
  methods: {
    normalizeForFilter(str) {
      return (str || '')
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .toLowerCase()
        .trim()
    },
    /**
     * Mirrors the server sort name (sortingIgnorePrefix), used to insert new collections in place
     *
     * @param {string} name
     * @returns {string}
     */
    getSortName(name) {
      name = name || ''
      if (!this.$store.getters['getServerSetting']('sortingIgnorePrefix')) return name
      const prefixes = this.$store.getters['getServerSetting']('sortingPrefixes') || []
      const nameLower = name.toLowerCase()
      const prefix = prefixes.find((p) => nameLower.startsWith(`${p} `))
      return prefix ? name.slice(prefix.length + 1) : name
    },
    /**
     * Convert a list collection (light or legacy) or an expanded collection (mutation response, socket payload)
     * to the light shape used by this modal: first 2 books for the cover, numBooks and all libraryItemIds.
     *
     * @param {Object} collection
     * @returns {Object} frozen to avoid Vue 2 deep observation
     */
    toLightCollection(collection) {
      const books = collection.books || []
      return Object.freeze({
        ...collection,
        books: books.slice(0, 2),
        numBooks: collection.numBooks ?? books.length,
        libraryItemIds: collection.libraryItemIds || books.map((b) => b.id)
      })
    },
    /**
     * Add or replace a collection in the local list, keeping the natural name order for new or renamed collections
     *
     * @param {Object} collection
     */
    upsertCollection(collection) {
      if (!collection?.id || collection.libraryId !== this.currentLibraryId) return
      const lightCollection = this.toLightCollection(collection)
      const index = this.collections.findIndex((c) => c.id === lightCollection.id)
      if (index >= 0 && this.collections[index].name === lightCollection.name) {
        this.collections.splice(index, 1, lightCollection)
        return
      }

      const collections = index >= 0 ? this.collections.filter((c) => c.id !== lightCollection.id) : this.collections.slice()
      const sortName = this.getSortName(lightCollection.name)
      let insertIndex = collections.findIndex((c) => nameCollator.compare(this.getSortName(c.name), sortName) > 0)
      if (insertIndex < 0) insertIndex = collections.length
      collections.splice(insertIndex, 0, lightCollection)
      this.collections = collections
    },
    removeLocalCollection(collectionId) {
      this.collections = this.collections.filter((c) => c.id !== collectionId)
    },
    /**
     * Patch the local list from an add/remove response (expanded collection)
     *
     * @param {string} collectionId
     * @param {Object|null} updatedCollection
     */
    handleCollectionResponse(collectionId, updatedCollection) {
      if (updatedCollection === null) {
        // Server returns null when the user can no longer see any book in the collection
        this.removeLocalCollection(collectionId)
      } else {
        this.upsertCollection(updatedCollection)
      }
    },
    collectionAddedOrUpdated(collection) {
      if (!this.show) return
      if (!this.collectionsLoaded) {
        // The list response may have been built before this change, replay it once the list has loaded
        this.pendingSocketEvents.push({ removed: false, collection })
        return
      }
      this.upsertCollection(collection)
    },
    collectionRemoved(collection) {
      if (!this.show || !collection?.id) return
      if (!this.collectionsLoaded) {
        this.pendingSocketEvents.push({ removed: true, collection })
        return
      }
      this.removeLocalCollection(collection.id)
    },
    /**
     * Apply socket events received while the list was loading, in the order they arrived.
     * Replaying a change the list already includes is harmless.
     */
    replayPendingSocketEvents() {
      const events = this.pendingSocketEvents
      this.pendingSocketEvents = []
      for (const { removed, collection } of events) {
        if (removed) this.removeLocalCollection(collection.id)
        else this.upsertCollection(collection)
      }
    },
    loadCollections() {
      const requestId = ++this.loadRequestId
      this.processing = true
      this.collections = []
      this.collectionsLoaded = false
      this.pendingSocketEvents = []
      this.$axios
        .$get(`/api/libraries/${this.currentLibraryId}/collections?books=minified&bookLimit=2&include=libraryitemids&sort=name`)
        .then((data) => {
          if (requestId !== this.loadRequestId) return
          this.collections = (data?.results || []).map((c) => this.toLightCollection(c))
          this.collectionsLoaded = true
          this.replayPendingSocketEvents()
        })
        .catch((error) => {
          if (requestId !== this.loadRequestId) return
          this.pendingSocketEvents = []
          console.error('Failed to get collections', error)
          this.$toast.error(this.$strings.ToastFailedToLoadData)
        })
        .finally(() => {
          if (requestId !== this.loadRequestId) return
          this.processing = false
        })
    },
    removeFromCollection(collection) {
      if (!this.selectedLibraryItemId && !this.selectedBookIds.length) return
      this.processing = true

      if (this.showBatchCollectionModal) {
        // BATCH Remove books
        this.$axios
          .$post(`/api/collections/${collection.id}/batch/remove`, { books: this.selectedBookIds })
          .then((updatedCollection) => {
            console.log(`Books removed from collection`, updatedCollection)
            this.handleCollectionResponse(collection.id, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to remove books from collection', error)
            this.$toast.error(this.$strings.ToastRemoveFailed)
            this.processing = false
          })
      } else {
        // Remove single book
        this.$axios
          .$delete(`/api/collections/${collection.id}/book/${this.selectedLibraryItemId}`)
          .then((updatedCollection) => {
            console.log(`Book removed from collection`, updatedCollection)
            this.handleCollectionResponse(collection.id, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to remove book from collection', error)
            this.$toast.error(this.$strings.ToastRemoveFailed)
            this.processing = false
          })
      }
    },
    addToCollection(collection) {
      if (!this.selectedLibraryItemId && !this.selectedBookIds.length) return
      this.processing = true

      if (this.showBatchCollectionModal) {
        // BATCH Add books
        this.$axios
          .$post(`/api/collections/${collection.id}/batch/add`, { books: this.selectedBookIds })
          .then((updatedCollection) => {
            console.log(`Books added to collection`, updatedCollection)
            this.handleCollectionResponse(collection.id, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to add books to collection', error)
            this.$toast.error(this.$strings.ToastCollectionItemsAddFailed)
            this.processing = false
          })
      } else {
        if (!this.selectedLibraryItemId) return

        this.$axios
          .$post(`/api/collections/${collection.id}/book`, { id: this.selectedLibraryItemId })
          .then((updatedCollection) => {
            console.log(`Book added to collection`, updatedCollection)
            this.handleCollectionResponse(collection.id, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to add book to collection', error)
            this.$toast.error(this.$strings.ToastCollectionItemsAddFailed)
            this.processing = false
          })
      }
    },
    submitCreateCollection() {
      if (!this.newCollectionName || (!this.selectedLibraryItemId && !this.selectedBookIds.length)) {
        return
      }
      this.processing = true

      var books = this.showBatchCollectionModal ? this.selectedBookIds : [this.selectedLibraryItemId]
      var newCollection = {
        books: books,
        libraryId: this.currentLibraryId,
        name: this.newCollectionName
      }

      this.$axios
        .$post('/api/collections', newCollection)
        .then((data) => {
          console.log('New Collection Created', data)
          this.upsertCollection(data)
          this.processing = false
          this.newCollectionName = ''
        })
        .catch((error) => {
          console.error('Failed to create collection', error)
          var errMsg = error.response ? error.response.data || '' : ''
          this.$toast.error(errMsg)
          this.processing = false
        })
    }
  },
  created() {
    // Socket events received while the list is loading. Not reactive, socket payloads include all books.
    this.pendingSocketEvents = []
  },
  mounted() {
    if (this.$root.socket) {
      this.$root.socket.on('collection_added', this.collectionAddedOrUpdated)
      this.$root.socket.on('collection_updated', this.collectionAddedOrUpdated)
      this.$root.socket.on('collection_removed', this.collectionRemoved)
    }
  },
  beforeDestroy() {
    if (this.$root.socket) {
      this.$root.socket.off('collection_added', this.collectionAddedOrUpdated)
      this.$root.socket.off('collection_updated', this.collectionAddedOrUpdated)
      this.$root.socket.off('collection_removed', this.collectionRemoved)
    }
  }
}
</script>
