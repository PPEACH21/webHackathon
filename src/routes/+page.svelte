<script>
  import Header from '../components/Header.svelte';
  import Footer from '../components/Footer.svelte';
  import Cardshow from '../components/Cardshow.svelte';
  import { project } from '$lib/eventInfo';
</script>

<main>
  <Header/>
  <section>
      <p class="text-5xl font-bold flex py-20 justify-center ">
        STUPID <s class="mx-4 text-x text-red-600">SHIT</s> HACKATHON 
      </p>
  </section>
  <section class=" bg-sky-900 py-10 flex items-center justify-center">
    <div class="max-w-3xl p-6 text-white">
      <p class="mb-4">
        นี่ไม่ใช่ hackathon ธรรมดา แต่มันคือ <strong>STUPID SHIT HACKATHON</strong><br />
        งานที่ทุกคนมารวมตัวกันเพื่อสร้าง โปรเจกต์ห่วยๆ ไร้สาระ และไม่ควรเกิดขึ้นบนโลกใบนี้<br />
        ไม่มีผู้ชนะ เพราะทุกคนคือผู้แพ้ไปพร้อมกัน<br />
      </p>
      <p>
        This is not your average hackathon — it’s the <strong>STUPID SHIT HACKATHON</strong>.<br />
        A gathering where people build terrible, useless, and absolutely unnecessary projects 
        that probably should’ve never existed.
      </p>
    </div>
  </section>

  <section class="past py-12  bg-no-repeat bg-cover"  style="background-image: url('https://i.ibb.co/ym2yd1G2/BG.png')">
    <h2 class="text-2xl text-green-700 md:text-3xl font-bold text-center mb-8">
      Here are the latest things participants made
    </h2>
    
    <div class="grid gap-6 sm:grid-cols-2 md:grid-cols-3 max-w-6xl mx-auto px-4">
      {#each project as data}
      <Cardshow 
      icon={data.icon}
      image={data.image}
      title={data.title}
      description={data.description}
      />
      {/each}
    </div>
  </section>
  

  <section class="bg-indigo-600">
    <h2 class="text-2xl md:text-3xl text-white font-bold text-center py-10">
      Video
    </h2>
  </section>

  <section>
    <div class="flex justify-center bg-indigo-300">
      <a href="https://www.youtube.com/" class="text-xl py-10 md:text-3xl text-red-600 underline text-center mb-8">
        Stupid Hackathon x KUSRC #1
      </a>
    </div>
  </section>
  <Footer />
</main>


