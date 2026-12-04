<template>
  <main id="prices" class="price-calc prices-intro">
    <div class="prices-intro__inner">
      <p class="prices-intro__eyebrow">Sloane prices</p>
      <h1 class="title-new prices-intro__title">Find your price</h1>
      <p class="prices-intro__lead">Choose a service, then compare an estimated price by stylist or stylist level. You can adjust your choices until you find the right fit.</p>

      <section class="prices-intro__services" aria-labelledby="service-heading">
        <h2 id="service-heading" class="prices-intro__heading">Start with a service</h2>
        <div class="prices-intro__grid">
          <button v-for="service in services" :key="service.calculator" type="button" class="price-service" @click="selectService(service.calculator)">
            <span class="price-service__icon-wrap" aria-hidden="true">
              <span class="price-service__icon" :style="{ '--service-icon': 'url(/dist/img/prices/icons/' + service.icon + '.svg)' }"></span>
            </span>
            <span class="price-service__text">
              <span class="price-service__label">{{ service.label }}</span>
              <span class="price-service__detail">{{ service.detail }}</span>
            </span>
            <span class="price-service__arrow" aria-hidden="true">→</span>
          </button>
        </div>
      </section>
    </div>
  </main>
</template>

<script>
import { mapMutations } from 'vuex'

const services = [
  { calculator: 'Colour', icon: 'colour', label: 'Colour, cut & style', detail: 'Colour with a cut or finish' },
  { calculator: 'CuttingStyling', icon: 'cutting', label: 'Cutting & styling', detail: 'A cut, style or blow-dry' },
  { calculator: 'Men', icon: 'mens', label: "Men's hair", detail: "Men's cuts and colour" }
]

export default {
  name: 'PricesIntro',
  data() { return { services } },
  created() {
    this.$store.dispatch('loadSalons')
    this.$store.dispatch('loadStylists')
    this.$store.dispatch('loadServices')
    this.$store.dispatch('loadLevels')
  },
  methods: {
    ...mapMutations(['UPDATE_CALCULATOR', 'RESET_STATE']),
    selectService(calculator) {
      this.UPDATE_CALCULATOR(calculator)
      this.RESET_STATE()
      this.$router.push({ name: 'selector' })
    }
  }
}
</script>

<style scoped>
#prices.prices-intro {
  min-height: 36rem;
  padding: clamp(2rem, 4vw, 3.5rem) clamp(1.25rem, 4vw, 3rem) clamp(3rem, 6vw, 5rem);
  background: #f5f2ed;
  color: #2f2721;
}
.prices-intro__inner { max-width: 64rem; margin: 0 auto; }
.prices-intro__eyebrow { margin: 0 0 .85rem; color: #755735; font-size: .75rem; font-weight: 700; letter-spacing: .2em; text-transform: uppercase; }
.prices-intro__title { margin: 0 0 1.25rem; font-size: clamp(2rem, 4vw, 3.25rem); line-height: 1.1; letter-spacing: .14em; }
.prices-intro__lead { max-width: 45rem; margin: 0; font-size: clamp(1.05rem, 1.5vw, 1.2rem); line-height: 1.55; }
.prices-intro__services { margin-top: clamp(2.5rem, 5vw, 4rem); }
.prices-intro__heading { margin: 0 0 1.15rem; font-size: 1.15rem; font-weight: 700; }
.prices-intro__grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; }
.price-service {
  appearance: none;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  min-width: 0;
  min-height: 15rem;
  padding: 1.4rem;
  border: 1px solid #d9d0c3;
  border-radius: 3px;
  background: #fffcf7;
  color: inherit;
  font: inherit;
  text-align: left;
  cursor: pointer;
  transition: border-color .2s ease, box-shadow .2s ease, transform .2s ease;
}
.price-service:hover { border-color: #ad9678; box-shadow: 0 12px 28px rgba(47,39,33,.12); transform: translateY(-3px); }
.price-service:focus-visible { outline: 2px solid #755735; outline-offset: 3px; }
.price-service__icon-wrap { display: grid; place-items: center; width: 3.75rem; height: 3.75rem; margin-bottom: 1.6rem; border-radius: 50%; background: #eee5d8; }
.price-service__icon { display: block; width: 2.7rem; height: 2.7rem; background: #5b4029; -webkit-mask: var(--service-icon) center / contain no-repeat; mask: var(--service-icon) center / contain no-repeat; }
.price-service__label { display: block; margin-bottom: .35rem; font-size: 1.35rem; line-height: 1.2; font-weight: 700; }
.price-service__detail { display: block; color: #655a4e; font-size: .9rem; line-height: 1.35; }
.price-service__arrow { align-self: flex-end; margin-top: auto; font-size: 1.5rem; line-height: 1; color: #755735; }
@media (max-width: 768px) {
  #prices.prices-intro { min-height: 0; }
  .prices-intro__grid { grid-template-columns: 1fr; gap: .75rem; }
  .price-service { flex-direction: row; align-items: center; gap: 1rem; min-height: 6.75rem; padding: 1rem; }
  .price-service__icon-wrap { flex: 0 0 auto; width: 3.25rem; height: 3.25rem; margin: 0; }
  .price-service__icon { width: 2.4rem; height: 2.4rem; }
  .price-service__text { flex: 1; }
  .price-service__label { font-size: 1.1rem; }
  .price-service__detail { font-size: .8rem; }
  .price-service__arrow { align-self: center; margin: 0; }
}
@media (prefers-reduced-motion: reduce) {
  .price-service { transition: none; }
}
</style>
