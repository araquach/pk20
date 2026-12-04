<template>
  <div id="main">
    <div class="main container" :class="{ 'main--home': $route.name === 'home' }">
      <div v-if="!isLinkTree" class="mobile-site-header">
        <Header/>
        <div class="mobile-site-actions">
          <HomeActions salon="sloane" :icon-only="showActionIconsOnly" header-mobile />
        </div>
      </div>
      <transition name="fade" mode="out-in">
        <RouterView/>
      </transition>
      <div v-if="!isLinkTree">
        <Footer/>
      </div>
    </div>
  </div>
</template>

<script>
  import Header from "./components/Header"
  import Footer from "./components/Footer";
  import HomeActions from "./components/HomeActions";

  export default {
    components: {Footer, Header, HomeActions },

    data() {
      return { actionsCollapsed: false }
    },

    computed: {
      showActionIconsOnly() {
        return this.$route.name !== 'home' && this.actionsCollapsed
      },
      isLinkTree() {
        if (this.$route.name === 'link-tree' || this.$route.name === 'links') {
          return true
        }
      }
    },

    watch: {
      $route() {
        this.actionsCollapsed = false
      }
    },

    mounted() {
      this.updateActionState()
      window.addEventListener('scroll', this.updateActionState, { passive: true })
    },

    beforeDestroy() {
      window.removeEventListener('scroll', this.updateActionState)
    },

    methods: {
      updateActionState() {
        if (window.scrollY > 48) this.actionsCollapsed = true
        else if (window.scrollY <= 8) this.actionsCollapsed = false
      }
    },

    created() {
      this.$store.dispatch('loadNewsItems')
      this.$store.commit('UPDATE_SALON', {
        id: 2,
        name: 'Sloane The Salon',
        logo: 'https://9dd4398ac4d52ba12cab-f1aee8fa44b57276f7c290953cbe1cf5.ssl.cf5.rackcdn.com/logos/pk.png',
        image: 'https://9dd4398ac4d52ba12cab-f1aee8fa44b57276f7c290953cbe1cf5.ssl.cf5.rackcdn.com/logos/small/pk.png'
      })
      // this.$store.dispatch('loadSalons')
      // this.$store.dispatch('loadStylists')
      // this.$store.dispatch('loadServices')
      // this.$store.dispatch('loadLevels')
    }
  }
</script>
