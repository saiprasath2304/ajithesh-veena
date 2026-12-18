<script lang="ts">
	import { site } from '$lib/site.js';
	import { cn } from '$lib/utils.js';
	import mark from '$lib/assets/logo-mark.png';
	import wordmark from '$lib/assets/logo-wordmark.png';

	/**
	 * Header / menu logo lockup: the AV-and-veena symbol with the name beside it,
	 * both transparent gold PNGs so they sit directly on any background.
	 */
	let { class: className = '' }: { class?: string } = $props();
</script>

<span class={cn('flex items-center gap-2.5', className)}>
	<img src={mark} alt="" class="h-12 w-auto brightness-125" />
	<img src={wordmark} alt={site.brand} class="h-6 w-auto brightness-125" />
</span>
