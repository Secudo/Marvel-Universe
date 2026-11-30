<template>
  <q-page class="home-page">
    <section class="hero-section">
      <div class="hero-inner">
        <div class="eyebrow"><span class="eyebrow-line"></span> THE SUPERHERO FILM REFERENCE</div>
        <h1>Explore the stories.<br /><span>Follow the timeline.</span></h1>
        <p class="hero-description">A fan-made guide to selected Marvel Cinematic Universe films, their release order, and the connections between them.</p>
        <div class="hero-actions">
          <q-btn unelevated no-caps label="Explore the movie guide" icon-right="south" color="red-7" @click="scrollToGuide" />
          <a href="https://www.marvel.com/movies" target="_blank" rel="noopener noreferrer" class="official-link">Visit Marvel's official movie site <q-icon name="open_in_new" /></a>
        </div>
        <div class="hero-note">Independent editorial guide · No movie streaming or downloads</div>
      </div>
      <div class="hero-art" aria-hidden="true"><div class="orbit orbit-one"></div><div class="orbit orbit-two"></div><div class="hero-monogram">A</div><div class="hero-caption">A GUIDE FOR FANS<br />BUILT WITH CARE</div></div>
    </section>

    <section id="movie-guide" class="guide-section">
      <div class="section-heading">
        <div><div class="eyebrow">START YOUR MARATHON</div><h2>Marvel Studios films</h2><p class="section-intro">A selected release-order list for getting started. Use the official studio website for the latest catalogue and availability.</p></div>
        <q-input v-model="search" outlined dense dark color="red-5" placeholder="Search a film..." class="search-input"><template #prepend><q-icon name="search" /></template></q-input>
      </div>
      <div class="filter-row">
        <q-chip v-for="filter in filters" :key="filter" clickable :outline="activeFilter !== filter" :color="activeFilter === filter ? 'red-7' : 'grey-8'" text-color="white" @click="activeFilter = filter">{{ filter }}</q-chip>
        <span class="result-count">{{ filteredMovies.length }} FILMS SHOWN</span>
      </div>
      <div v-if="filteredMovies.length" class="movie-grid">
        <article v-for="movie in filteredMovies" :key="movie.title" class="movie-card">
          <div class="movie-art"><div class="movie-number">{{ String(movie.phase).padStart(2, '0') }}</div><div class="movie-initial">{{ movie.title.charAt(0) }}</div><div class="movie-year">{{ movie.year }}</div></div>
          <div class="movie-info">
            <div class="movie-meta">{{ movie.phaseLabel }} <span>•</span> {{ movie.year }}</div>
            <h3>{{ movie.title }}</h3>
            <p>{{ movie.summary }}</p>
            <a :href="movie.officialUrl" target="_blank" rel="noopener noreferrer" class="movie-link">Official information <q-icon name="arrow_outward" /></a>
          </div>
        </article>
      </div>
      <div v-else class="empty-state">No films match your search. Try another title or clear the search.</div>
      <p class="data-note">This is a curated fan reference, not a complete or real-time release schedule. Film details may change; please verify dates and availability with official sources.</p>
    </section>

    <section class="watch-section">
      <div class="watch-copy"><div class="eyebrow">WHERE TO WATCH</div><h2>Support official releases.</h2><p>We do not host, embed, link to, or distribute full movies. Availability varies by country and service. Check licensed platforms and the film studio's official pages for current options.</p><a href="https://www.marvel.com/movies" target="_blank" rel="noopener noreferrer" class="text-link">Browse official Marvel movies <q-icon name="arrow_outward" /></a></div>
      <div class="watch-icon"><q-icon name="verified_user" /></div>
    </section>

    <section class="disclosure-strip"><q-icon name="info" /><p><strong>Fan-made and unofficial.</strong> Marvel, Marvel Studios, Disney, film titles, and related marks belong to their respective owners. This website is an independent reference and is not affiliated with or endorsed by those owners. We use text-only editorial presentation and do not reproduce film artwork or logos.</p></section>
  </q-page>
</template>

<script>
import { defineComponent, computed, ref } from 'vue'

const movies = [
  { title: 'Iron Man', year: 2008, phase: 1, phaseLabel: 'PHASE ONE', summary: 'The story that launched the Marvel Cinematic Universe follows inventor Tony Stark as he builds a powerful suit and chooses a new purpose.', officialUrl: 'https://www.marvel.com/movies/iron-man' },
  { title: 'The Incredible Hulk', year: 2008, phase: 1, phaseLabel: 'PHASE ONE', summary: 'Scientist Bruce Banner searches for a way to control the transformation that turns him into the Hulk.', officialUrl: 'https://www.marvel.com/movies' },
  { title: 'Iron Man 2', year: 2010, phase: 1, phaseLabel: 'PHASE ONE', summary: 'Tony Stark faces new pressure as the world learns more about his technology and his identity as Iron Man.', officialUrl: 'https://www.marvel.com/movies/iron-man-2' },
  { title: 'Thor', year: 2011, phase: 1, phaseLabel: 'PHASE ONE', summary: 'An exiled Asgardian prince arrives on Earth and learns what it means to be worthy of his power.', officialUrl: 'https://www.marvel.com/movies/thor' },
  { title: 'Captain America: The First Avenger', year: 2011, phase: 1, phaseLabel: 'PHASE ONE', summary: 'During World War II, Steve Rogers becomes a super-soldier and takes his first steps as Captain America.', officialUrl: 'https://www.marvel.com/movies' },
  { title: 'The Avengers', year: 2012, phase: 1, phaseLabel: 'PHASE ONE', summary: 'Earth’s mightiest heroes are brought together when a global threat demands a team effort.', officialUrl: 'https://www.marvel.com/movies/the-avengers' },
  { title: 'Iron Man 3', year: 2013, phase: 2, phaseLabel: 'PHASE TWO', summary: 'Tony Stark confronts the limits of his armour and his resilience after a devastating attack.', officialUrl: 'https://www.marvel.com/movies/iron-man-3' },
  { title: 'Thor: The Dark World', year: 2013, phase: 2, phaseLabel: 'PHASE TWO', summary: 'Thor returns to face an ancient threat that puts the Nine Realms in danger.', officialUrl: 'https://www.marvel.com/movies' },
  { title: 'Captain America: The Winter Soldier', year: 2014, phase: 2, phaseLabel: 'PHASE TWO', summary: 'Steve Rogers questions the institutions he serves while uncovering a conspiracy close to home.', officialUrl: 'https://www.marvel.com/movies/captain-america-the-winter-soldier' },
  { title: 'Guardians of the Galaxy', year: 2014, phase: 2, phaseLabel: 'PHASE TWO', summary: 'A group of unlikely cosmic outcasts become an unexpected team while protecting a powerful artefact.', officialUrl: 'https://www.marvel.com/movies/guardians-of-the-galaxy' },
  { title: 'Avengers: Age of Ultron', year: 2015, phase: 2, phaseLabel: 'PHASE TWO', summary: 'The Avengers face a threat born from an attempt to create a global peacekeeping solution.', officialUrl: 'https://www.marvel.com/movies' },
  { title: 'Ant-Man', year: 2015, phase: 2, phaseLabel: 'PHASE TWO', summary: 'A skilled thief gets a chance to become a hero with a suit that changes his size and strength.', officialUrl: 'https://www.marvel.com/movies/ant-man' },
  { title: 'Captain America: Civil War', year: 2016, phase: 3, phaseLabel: 'PHASE THREE', summary: 'A disagreement over accountability divides the Avengers and puts former allies on opposing sides.', officialUrl: 'https://www.marvel.com/movies/captain-america-civil-war' },
  { title: 'Doctor Strange', year: 2016, phase: 3, phaseLabel: 'PHASE THREE', summary: 'A gifted surgeon discovers the mystic arts after an accident changes the course of his life.', officialUrl: 'https://www.marvel.com/movies/doctor-strange' },
  { title: 'Guardians of the Galaxy Vol. 2', year: 2017, phase: 3, phaseLabel: 'PHASE THREE', summary: 'The Guardians explore family, identity, and the secrets of Peter Quill’s origins.', officialUrl: 'https://www.marvel.com/movies/guardians-of-the-galaxy-vol-2' },
  { title: 'Spider-Man: Homecoming', year: 2017, phase: 3, phaseLabel: 'PHASE THREE', summary: 'Peter Parker balances everyday life with the responsibility of becoming a neighbourhood hero.', officialUrl: 'https://www.marvel.com/movies' },
  { title: 'Thor: Ragnarok', year: 2017, phase: 3, phaseLabel: 'PHASE THREE', summary: 'Thor races to prevent the destruction of Asgard while finding unexpected allies.', officialUrl: 'https://www.marvel.com/movies/thor-ragnarok' },
  { title: 'Black Panther', year: 2018, phase: 3, phaseLabel: 'PHASE THREE', summary: 'T’Challa returns to Wakanda and faces a challenge that tests his role as king and protector.', officialUrl: 'https://www.marvel.com/movies/black-panther' },
  { title: 'Avengers: Infinity War', year: 2018, phase: 3, phaseLabel: 'PHASE THREE', summary: 'Heroes across the universe unite to stop a powerful enemy seeking the Infinity Stones.', officialUrl: 'https://www.marvel.com/movies/avengers-infinity-war' },
  { title: 'Ant-Man and The Wasp', year: 2018, phase: 3, phaseLabel: 'PHASE THREE', summary: 'Scott Lang and Hope van Dyne take on a mission that reveals more about the Quantum Realm.', officialUrl: 'https://www.marvel.com/movies/ant-man-and-the-wasp' },
  { title: 'Captain Marvel', year: 2019, phase: 3, phaseLabel: 'PHASE THREE', summary: 'An Air Force pilot discovers a larger identity and becomes involved in a conflict among alien civilizations.', officialUrl: 'https://www.marvel.com/movies/captain-marvel' },
  { title: 'Avengers: Endgame', year: 2019, phase: 3, phaseLabel: 'PHASE THREE', summary: 'The remaining heroes attempt to find a way forward after the devastating events of Infinity War.', officialUrl: 'https://www.marvel.com/movies/avengers-endgame' },
  { title: 'Spider-Man: Far From Home', year: 2019, phase: 3, phaseLabel: 'PHASE THREE', summary: 'Peter Parker takes a trip abroad while trying to understand his place in a changed world.', officialUrl: 'https://www.marvel.com/movies' }
]

export default defineComponent({
  name: 'IndexPage',
  setup () {
    const search = ref('')
    const activeFilter = ref('All')
    const filters = ['All', 'Phase One', 'Phase Two', 'Phase Three']
    const filteredMovies = computed(() => movies.filter((movie) => {
      const matchesSearch = movie.title.toLowerCase().includes(search.value.toLowerCase())
      const matchesPhase = activeFilter.value === 'All' || movie.phaseLabel.toLowerCase() === activeFilter.value.toLowerCase().replace('phase ', 'phase ')
      return matchesSearch && matchesPhase
    }))
    const scrollToGuide = () => {
      const section = document.getElementById('movie-guide')
      if (section) section.scrollIntoView({ behavior: 'smooth' })
    }
    return { search, activeFilter, filters, filteredMovies, scrollToGuide }
  }
})
</script>
