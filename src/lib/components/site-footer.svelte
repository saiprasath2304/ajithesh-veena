<script lang="ts">
	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';
	import { site } from '$lib/site.js';
	import SocialStrip from './social-strip.svelte';
	import ChevronUpIcon from '@lucide/svelte/icons/chevron-up';

	const year = new Date().getFullYear();

	// Floating "back to top" button, shown once the visitor has scrolled a bit.
	let showTop = $state(false);
	onMount(() => {
		const onScroll = () => (showTop = window.scrollY > 600);
		onScroll();
		window.addEventListener('scroll', onScroll, { passive: true });
		return () => window.removeEventListener('scroll', onScroll);
	});
</script>

<footer class="mt-6">
	<!-- gold temple spires rising from a maroon band — mirrors the header border -->
	<div class="temple-border" aria-hidden="true"></div>
	<div class="h-1.5 bg-primary" aria-hidden="true"></div>

	<div class="bg-muted text-foreground">
		<div
			class="mx-auto grid max-w-5xl grid-cols-1 items-center gap-5 px-5 py-6 text-center font-heading text-sm sm:grid-cols-3"
		>
			<p class="sm:text-left">
				Designed by
				<a
					href={site.developer.url}
					target="_blank"
					rel="noopener"
					class="underline underline-offset-2 transition-colors hover:text-primary"
				>
					{site.developer.name}
				</a>
			</p>

			<div>
				<p>Copyright © {year} {site.domain}</p>
				<p class="mt-0.5 text-xs text-muted-foreground">All rights reserved</p>
			</div>

			<SocialStrip variant="plain" size="sm" class="justify-center gap-4 sm:justify-end" />
		</div>
	</div>
</footer>

{#if showTop}
	<a
		href="#top"
		transition:fade={{ duration: 200 }}
		class="fixed right-5 bottom-5 z-40 flex size-10 items-center justify-center rounded-md bg-foreground text-background shadow-lg transition-[scale,background-color] duration-300 hover:scale-110 hover:bg-primary"
		aria-label="Back to top"
		title="Back to top"
	>
		<ChevronUpIcon class="size-5" />
	</a>
{/if}
