<script lang="ts">
  import cv from "#lib/cv.json";
  import { profile } from "#lib/utils.ts";

  const github = {
    label: "GitHub",
    text: "github.com/mkelvers",
    href: profile.github,
  };

  const linkedin = {
    label: "LinkedIn",
    text: "linkedin.com/in/mikkelnothlev",
    href: profile.linkedin,
  };
</script>

{#snippet printHeading(text: string)}
  <h2
    class="
      mt-4.5 mb-2 border-b border-gray-900 pb-0.5
      text-base font-bold uppercase
    "
  >
    {text}
  </h2>
{/snippet}

{#snippet printBullets(items: readonly string[])}
  <ul class="list-disc pl-4 marker:text-xs">
    {#each items as item (item)}
      <li>{item}</li>
    {/each}
  </ul>
{/snippet}

<article class="flex flex-col gap-[1.5em] print:hidden [&_h1,&_h2]:font-semibold">
  <h1>{profile.fullName}</h1>

  <p>{cv.role} from {cv.location}</p>

  <p>{cv.profile}</p>

  <p>
    You can go to my <a href="/">front page</a>, send me an
    <a href="mailto:{profile.email}">email</a>, find me on <a href={github.href}>GitHub</a> and
    <a href={linkedin.href}>LinkedIn</a>, or
    <button type="button" onclick={() => window.print()}>save this as a PDF</button>.
  </p>

  <h2 class="mt-[1.5em]">{cv.labels.projects}</h2>

  {#each cv.projects as project (project.name)}
    <div>
      <h3><a href={project.href}>{project.name}</a></h3>
      <p class="text-black/60">{project.meta}</p>
      <p>{project.bullets.join(" ")}</p>
    </div>
  {/each}

  <h2 class="mt-[1.5em]">{cv.labels.education}</h2>

  <div>
    <h3>{cv.education.name}, {cv.education.school}</h3>
    <p class="text-black/60">{cv.education.period}</p>
    <p>{cv.education.grade} {cv.education.bullets.join(" ")}</p>
  </div>

  <h2 class="mt-[1.5em]">{cv.labels.skills}</h2>

  {#each cv.skills as group (group.label)}
    <div>
      <h3>{group.label}</h3>
      <p class="text-black/60">{group.items.join(", ")}</p>
    </div>
  {/each}

  <h2 class="mt-[1.5em]">{cv.labels.languages}</h2>

  <p>{cv.languages.join(", ")}</p>
</article>

<article class="hidden font-cv text-xs leading-normal text-gray-900 print:block">
  <header class="text-center">
    <h1 class="text-2xl font-bold">{profile.fullName}</h1>
    <p class="text-gray-600 italic">{cv.role}</p>
    <p class="mt-1.5 text-gray-700">{cv.location}</p>
    <p class="text-gray-700">{profile.email} | {profile.phone}</p>
    <p class="text-gray-700">
      <a href={github.href}>{github.text}</a> |
      <a href={linkedin.href}>{linkedin.text}</a>
    </p>
  </header>

  <section>
    {@render printHeading(cv.labels.profile)}
    <p>{cv.profile}</p>
  </section>

  <section>
    {@render printHeading(cv.labels.projects)}
    <ul class="space-y-2">
      {#each cv.projects as project (project.name)}
        <li class="break-inside-avoid">
          <p class="font-bold uppercase">{project.name}</p>
          <p>{project.meta}</p>
          {@render printBullets(project.bullets)}
        </li>
      {/each}
    </ul>
  </section>

  <section class="break-inside-avoid">
    {@render printHeading(cv.labels.education)}
    <p class="font-bold uppercase">{cv.education.school}</p>
    <p class="flex justify-between italic">
      <span>{cv.education.name}</span>
      <span>{cv.education.period}</span>
    </p>
    <p>{cv.education.grade}</p>
    {@render printBullets(cv.education.bullets)}
  </section>

  <div class="break-inside-avoid">
    <section>
      {@render printHeading(cv.labels.skills)}
      {#each cv.skills as group (group.label)}
        <p>
          <span class="font-bold">{group.label}:</span>
          {group.items.join(", ")}
        </p>
      {/each}
    </section>

    <section>
      {@render printHeading(cv.labels.additional)}
      <p>
        <span class="font-bold">{cv.labels.languages}:</span>
        {cv.languages.join(", ")}
      </p>
    </section>
  </div>
</article>
