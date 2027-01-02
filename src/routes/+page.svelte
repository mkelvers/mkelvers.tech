<script lang="ts">
  import "@fontsource-variable/schibsted-grotesk/wght.css";
  import hifiHorizon from "#lib/assets/projects/hifi-horizon.webp";
  import newsify from "#lib/assets/projects/newsify.webp";
  import sora from "#lib/assets/projects/sora.webp";
  import swan from "#lib/assets/projects/swan.webp";
  import Project from "#lib/components/Project.svelte";
  import Seo from "#lib/components/Seo.svelte";
  import { profile } from "#lib/utils.ts";
</script>

<Seo
  title={profile.username}
  description="Mikkel Elvers is a junior frontend and full-stack developer based in Holbæk, Denmark. Builds whole products, from the database to the interface."
  type="profile"
/>

{#snippet inlinePicture(src: string, alt: string)}
  <img
    {src}
    {alt}
    width="1280"
    height="800"
    loading="lazy"
    class="my-3 hidden h-auto w-full rounded-md [@media(hover:none)]:block"
  />
{/snippet}

<div
  class="home flex flex-col gap-[1.5em] text-lg/normal tracking-[-0.01em] sm:py-20 sm:text-xl/normal"
>
  <h1>
    I'm {profile.name}, a web developer from Holbæk in Denmark, and I'm looking for my first job.
  </h1>

  <p>
    I like making things I can use myself, every day. If there's something at the end that I can see
    and use, I'll keep going. You can read my <a href="/cv">CV</a>, or find me on
    <a href={profile.github}>GitHub</a> and <a href={profile.linkedin}>LinkedIn</a>.
  </p>

  <p>
    It started with Minecraft. I played on a Danish server called SuperAwesome and learned Skript, a
    small language that changes how a server works. Java came next, and I didn't think I was good
    enough for it.
  </p>

  <p>
    In 8th grade I tried web development at Roskilde Technical School. It felt a lot like scripting,
    so I stayed with it. I finished there in October 2026 with the highest grade.
  </p>

  <p>
    Then I made my own code editor,
    <Project name="Swan" picture={swan} href="https://github.com/mkelvers/swan" />. I wanted one in
    C that was super fast, super light and only for me. AI agents wrote it. My job was deciding what
    it should be, and mostly what it shouldn't be. It has no AI features, and typing never waits for
    anything.
  </p>

  {@render inlinePicture(swan, "Swan with its own source code open")}

  <p>
    I also made <Project name="Sora" picture={sora} href="https://github.com/mkelvers/sora" />, my
    anime tracker. I love it to bits. It knows what I'm watching, what I want to watch and when the
    next episode is out.
  </p>

  <p>
    It took three tries. The first was in Go, and I didn't know any Go. The second became a mess.
    This is the one I kept. Agents write the code, and tests and strict rules stop the bad parts
    before they get in.
  </p>

  {@render inlinePicture(sora, "Sora's page of the most popular anime")}

  <p>
    I use AI every day, but it shouldn't replace me. When something breaks, I want to understand
    why.
  </p>

  <p>
    I built a lot of projects at school. The ones I'm most proud of are
    <Project
      name="HiFi Horizon"
      picture={hifiHorizon}
      href="https://github.com/mkelvers/hifi-horizon"
    />, a webshop, and
    <Project name="Newsify" picture={newsify} href="https://github.com/mkelvers/newsify" />, a news
    app.
  </p>

  <p>
    Now I'm looking for people I can grow with. I like working in teams, and I'd love to try a
    startup. Frontend or backend, as long as it's technical.
  </p>

  <p>Say hi at <a href="mailto:{profile.email}">{profile.email}</a>.</p>
</div>
