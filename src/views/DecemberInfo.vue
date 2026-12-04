<template>
  <main class="december-page">
    <header class="december-title">
      <h1>December at Sloane</h1>
    </header>

    <article class="december-copy">
      <p class="december-intro">It's our busiest time of year and every chair in the salon is in use. A little help from you goes a long way, so here's what keeps December running smoothly for everyone.</p>

      <section>
        <h2>Coming to your appointment</h2>
        <p>If you can, we'd love you to come to your appointment on your own this month. Seating in the salon is limited and with every chair taken, we simply don't have room for anyone to wait with you.</p>
        <p>We can't guarantee there will be space for anyone who comes along with you, so it's worth planning for them to wait elsewhere. <a href="https://www.instagram.com/cafealma_warrington/">Alma</a>, just along Sankey Street, is a lovely spot to wait with a coffee.</p>
      </section>

      <section>
        <h2>Arriving on time</h2>
        <p>Every appointment this month runs straight into the next, so a few minutes really do matter. Please aim to be with us on time. If you're running late, give us a call on <a href="tel:+441925444488">01925 444488</a> as soon as you can and we'll do our best for you. Please don't send a DM or a text, as our stylists won't see it while they're working.</p>
        <p>For longer services, 15 minutes late is too late for us to go ahead. For shorter services, even 5–10 minutes late may be too late. If we can only fit in a smaller service, you'll still be charged for the one you booked. If we can't fit you in at all, it's treated as a no show.</p>
      </section>

      <section>
        <h2>Cancellations and changes</h2>
        <p>December appointments go fast. If you need to cancel or move yours, please let us know at least 48 hours before so someone else can have the space.</p>
        <p>Cancel or move your appointment within 48 hours and a minimum of 50% of the appointment price will be charged. If you don't attend, the full appointment price will be charged. Cancel with at least 48 hours' notice and any deposit you've paid is kept as credit, ready to use at Sloane or either of our sister salons.</p>
        <p>The full details are in our salon policies <router-link :to="{ name: 'policies' }">here</router-link>.</p>
      </section>

      <section class="december-thanks">
        <h2>Thank you</h2>
        <p>Thank you for helping us keep December calm for everyone in the salon. We'll see you soon.</p>
        <p>Need to make a change?</p>
        <a href="https://www.phorest.com/salon/paulkemp/appointments" class="december-book">View or change your appointment</a>
      </section>
    </article>
  </main>
</template>

<style scoped>
.december-page { background: #f5f2ed; color: #2f2721; }
.december-title { max-width: 48rem; margin: 0 auto; padding: clamp(2.5rem, 6vw, 5rem) clamp(1.25rem, 5vw, 3rem) 0; }
.december-title h1 { color: inherit; font: 400 clamp(2.4rem, 6vw, 4rem)/1.1 Georgia, serif; margin: 0; }
.december-copy { max-width: 48rem; margin: 0 auto; padding: 1.5rem clamp(1.25rem, 5vw, 3rem) 4rem; }
.december-intro { font: 400 clamp(1.25rem, 2.4vw, 1.55rem)/1.55 Georgia, serif; }
.december-copy section { padding-top: 1.5rem; margin-top: 1.5rem; border-top: 1px solid #d3c7b7; }
.december-copy h2 { color: inherit; font: 400 clamp(1.5rem, 3vw, 2rem)/1.2 Georgia, serif; margin: 0 0 1rem; }
.december-copy p { line-height: 1.68; }
.december-copy a:not(.december-book) { color: #6d5038; text-decoration: underline; text-underline-offset: .18em; }
.december-book { display: inline-block; margin-top: .35rem; padding: .85rem 1.4rem; background: #372d27; color: #fff; text-decoration: none; }
.december-book:hover, .december-book:focus-visible { background: #5b473a; color: #fff; }
@media (max-width: 768px) { .december-copy { padding-bottom: 3rem; } }
</style>
