<template>
  <main id="home">
    <section class="home-opening" aria-label="Sloane The Salon">
      <div class="home-intro">
        <h1 class="title has-text-primary has-text-centered home-intro__title">Welcome to Sloane</h1>
        <p>Beautiful hair begins with taking the time to get it right. At Sloane, our team pairs expert care with a personal touch, so every visit feels entirely yours.</p>
        <p>Explore your options, plan your price or book your next appointment below.</p>
      </div>
      <HomeActions salon="sloane" />
      <div class="home-portrait" role="img" aria-label="Model with styled brown hair"></div>
      <section class="home-reviews" aria-label="Client reviews">
        <ReviewFeed :staffMember="staffMember" />
        <router-link :to="{ name: 'reviews', params: { slug: 'all' } }">More reviews here</router-link>
      </section>
    </section>
    <div class="columns home-news">
      <div v-for="(newsItem, id) in homeNewsItems" :key="id" class="section column blog-links">
        <router-link :to="{ name: 'blog-post', params: { slug: newsItem.slug } }">
          <div class="card">
            <div class="card-image"><figure class="image"><img :src="newsItem.image" :alt="newsItem.alt"></figure></div>
            <div class="card-content">
              <div class="media"><div class="media-content"><h2 class="title has-text-white is-5 is-4-mobile">{{ newsItem.title }}</h2></div></div>
              <div class="content is-size-7 is-size-5-mobile">
                <p class="is-size-7 is-size-5-mobile has-text-white" v-html="$options.filters.textLimit(newsItem.body, 120) + '...'"></p>
              </div>
            </div>
          </div>
        </router-link>
      </div>
    </div>
  </main>
</template>

<script>
import { mapGetters } from 'vuex'
import ReviewFeed from '../components/reviewFeed/ReviewFeed'
import HomeActions from '../components/HomeActions'

export default {
  components: { ReviewFeed, HomeActions },
  data() { return { staffMember: '' } },
  computed: { ...mapGetters(['homeNewsItems']) }
}
</script>
