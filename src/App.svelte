<script lang="ts">
  interface Identification {
    observation: {
      taxon: {
        name: String,
        default_photo: {
          url: String
        }
      }
    }
  }

  interface Place {
    id: Number
  }

  import Card from "./lib/Card.svelte";
  const fetchData = async (url: string) => {
    try {
      const response = await fetch(url);
      if (!response.ok) {
        throw Error(`Failed to fetch data with url: ${url}`);
      }
      const data = await response.json();
      return data.results;
    } catch (err) {
      console.error('Error:', err);
    }
  }
  let place = $state([]); 
  let identifications: Array<Identification> = $state([]);

  $effect(() => {
    const handler = async () => {
      try {
        // fetching place id
        const places_data: Array<Place> = await fetchData(`https://api.inaturalist.org/v1/places/autocomplete?q=${place}`)
        const place_ids = places_data.map((place_data) => place_data.id);
        console.log(place_ids);
        // fetching identifications
        identifications = await fetchData(`https://api.inaturalist.org/v1/identifications?place_id=${place_ids}`)
        console.log(identifications);
      } catch (err) {
        console.error('Error:', err);
      }
    }

    if (place.length >= 4) {
      handler();
    }
  })
</script>

<main>
  <h1>{place}</h1>
  <form>
    <input
      type="text"
      bind:value={place}
    />
  </form>
  <div class="card-container">
    {#each identifications as identification}
      <Card img_url={identification.observation.taxon.default_photo.url} name={identification.observation.taxon.name}/>
    {/each}
  </div>
</main>

<style>
  .card-container {
    margin: 25px;
    display: grid;
    grid-template-columns: repeat(5, 1fr);
  }
</style>
