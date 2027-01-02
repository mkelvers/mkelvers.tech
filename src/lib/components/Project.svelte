<script lang="ts">
  import { onMount } from "svelte";
  import { cubicOut } from "svelte/easing";
  import { prefersReducedMotion, Spring } from "svelte/motion";
  import { scale } from "svelte/transition";

  type Props = {
    name: string;
    picture: string;
    href: string;
  };

  let { name, picture, href }: Props = $props();

  const gap = 20;
  const margin = 12;

  // Critically damped, so the picture glides after the mouse without wobbling.
  const position = new Spring({ x: 0, y: 0 }, { stiffness: 0.08, damping: 0.57 });

  let open = $state(false);
  let above = $state(false);
  let width = $state(0);

  onMount(() => {
    if (matchMedia("(hover: hover)").matches) {
      new Image().src = picture;
    }
  });

  function moveTo(x: number, y: number, instant = prefersReducedMotion.current) {
    const { clientWidth, clientHeight } = document.documentElement;
    const height = width / 1.6;

    position.set(
      {
        x: Math.min(x + gap, clientWidth - width - margin),
        y: above
          ? Math.max(margin, y - gap - height)
          : Math.min(y + gap, clientHeight - height - margin),
      },
      { instant },
    );
  }

  function show(x: number, y: number) {
    const { clientWidth, clientHeight } = document.documentElement;
    width = Math.min(500, clientWidth * 0.42, (clientHeight - 2 * margin) * 1.6);
    above = y + gap + width / 1.6 > clientHeight - margin;
    moveTo(x, y, true);
    open = true;
  }

  function hide() {
    open = false;
  }

  function onpointerenter(event: PointerEvent) {
    if (event.pointerType === "mouse") {
      show(event.clientX, event.clientY);
    }
  }

  function onpointermove(event: PointerEvent) {
    if (open) {
      moveTo(event.clientX, event.clientY);
    }
  }

  function onfocus(event: FocusEvent & { currentTarget: HTMLElement }) {
    if (event.currentTarget.matches(":focus-visible")) {
      const { right, top, height } = event.currentTarget.getBoundingClientRect();
      show(right, top + height / 2);
    }
  }
</script>

<svelte:window onkeydown={(event) => event.key === "Escape" && hide()} />

<a {href} {onpointerenter} {onpointermove} onpointerleave={hide} {onfocus} onblur={hide}>
  {name}
</a>{#if open}<img
    src={picture}
    alt=""
    width="1280"
    height="800"
    class="
      pointer-events-none fixed top-0 left-0 z-10 h-auto max-w-none rounded-lg bg-white
      shadow-[0_0_0_1px_#0000001a,0_18px_48px_-12px_#00000040]
      {above ? 'origin-bottom-left' : 'origin-top-left'}
    "
    style:width="{width}px"
    style:translate="{position.current.x}px {position.current.y}px"
    transition:scale={{
      start: 0.94,
      duration: prefersReducedMotion.current ? 0 : 180,
      easing: cubicOut,
    }}
  />{/if}
