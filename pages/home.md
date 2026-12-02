---
layout: blank
---

<script setup>
import SectionData from './components/Section/SectionData.vue'
</script>
<GalleryCarousel :depiction-id="[1279055,1279127,1303047,1279183,1279425,1303048,1279184,1279185,1303049,1279054,1279186,1303053,1279187,1279070,1303057,1279423,1279189,1303058,1279071,1279418,1303059,1279416,1279072,1303060,1279192,1279193,1303062,1279419,1279194,1303070,1279422,1279196,1303072,1279417,1279424,1303074]" height="750px">
  <div class="flex flex-col justify-center items-center w-full h-full bg-black/25 text-white gap-4 px-4 box-border">
    <span class="text-4xl font-medium">{{ app:project_name }}</span>
    <p class="text-lg sm:text-xl">A comprehensive source of knowledge on the world’s cockroaches, termites and mantises</p>
    <div class="mx-auto flex flex-col items-center mt-6 sm:mt-10 w-full">
      <autocomplete-otu class="w-full sm:w-96 text-base-content ml-2 sm:ml-0" placeholder="Search by taxon name" autofocus/>
        <p class="text-sm sm:text-base"><em>Explore! Try searching for any taxa within <router-link to="/otus/856742">Dictyoptera</router-link> or just type Blattella to get started</em></p>
    </div>
  </div>
</GalleryCarousel>

<SectionData />
<hr class="border-base-muted" />

<div class="container mx-auto my-8 px-4 md:px-0 box-border">


The Dictyoptera Species File is a comprehensive source of knowledge about the world’s cockroaches, termites and mantises. Information found here includes nomenclature, classification, taxonomic histories, research, scientific sources, specimen data, images, keys, and distributions for all known Dictyoptera species of the world. This site may serve researchers in taxonomy, systematics, ecology, ethology, conservation, and evolution, as well as educators, policy makers, and citizen scientists. See our [About](about) page for an overview of the project, its data, the development and maintenance team, and details about how you can access the data, contribute, contact us, or get help.

        
</div>
