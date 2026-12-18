<script lang="ts">
	import { onMount } from 'svelte';
	import { site } from '$lib/site.js';
	import { loadJourney, type JourneyEntry } from '$lib/journey.js';
	import Section from '$lib/components/section.svelte';
	import VeenaMark from '$lib/components/veena-mark.svelte';

	let entries = $state<JourneyEntry[]>([]);
	let loading = $state(true);

	onMount(async () => {
		const { entries: loaded } = await loadJourney();
		entries = loaded;
		loading = false;
	});

	// Curated photos — drop files in src/lib/assets/journey/ (sorted by
	// filename, so prefix them 01-, 02-, …). Entries are grouped in pairs and
	// each pair sits beside one photo, alternating sides, as on
	// ranjanigayatri.com/about:
	//
	//   Detail 1 | Photo 1        Photo 2 | Detail 3        Detail 5 | Photo 3
	//   Detail 2 |          →             | Detail 4   →    Detail 6 |
	//
	// Photo N belongs with entries 2N-1 and 2N in sheet order, so keep the
	// photo numbering in step with the sheet. Photos beyond the last pair are
	// shown in a row after the timeline so nothing in the folder goes unused.
	const journeyImages = import.meta.glob('$lib/assets/journey/*.{jpg,jpeg,png,webp}', {
		eager: true,
		query: '?url',
		import: 'default'
	});
	const journeyPhotos = Object.keys(journeyImages)
		.sort((a, b) => a.localeCompare(b))
		.map((k) => journeyImages[k] as string);

	const GROUP_SIZE = 2;
	const groups = $derived(
		Array.from({ length: Math.ceil(entries.length / GROUP_SIZE) }, (_, g) => ({
			items: entries.slice(g * GROUP_SIZE, g * GROUP_SIZE + GROUP_SIZE),
			photo: journeyPhotos[g] as string | undefined
		}))
	);
	const trailingPhotos = $derived(journeyPhotos.slice(groups.length));
</script>

<svelte:head>
	<title>Journey — {site.name}</title>
	<meta
		name="description"
		content="Notable performances and recognition for Carnatic veena artist {site.name}."
	/>
	<link rel="canonical" href={`${site.url}/journey`} />
	<meta property="og:type" content="website" />
	<meta property="og:title" content={`Journey — ${site.name}`} />
	<meta property="og:url" content={`${site.url}/journey`} />
</svelte:head>

{#snippet entryCard(item: JourneyEntry)}
	<article
		class="flex flex-1 flex-col justify-center rounded-2xl border-l-4 border-primary/70 bg-card p-5 shadow-sm md:p-6"
	>
		{#if item.year}
			<p class="font-heading text-sm font-semibold tracking-widest text-primary">{item.year}</p>
		{/if}
		<h3 class="mt-1 font-heading text-lg leading-snug font-semibold text-balance">{item.title}</h3>
		<p class="mt-2 text-sm leading-relaxed text-pretty text-muted-foreground">{item.description}</p>
	</article>
{/snippet}

<Section
	id="journey"
	class="pt-24 md:pt-28"
	eyebrow="Journey"
	title="The journey so far"
	lead="Notable performances and recognition, updated as they happen."
	icon="journey"
>
	{#if loading}
		<div class="space-y-8">
			{#each { length: 3 } as _, i (i)}
				<div class="h-20 animate-pulse rounded-xl bg-muted/60"></div>
			{/each}
		</div>
	{:else if entries.length === 0}
		<p class="text-muted-foreground">Nothing to show here yet — check back soon.</p>
	{:else}
		<div class="space-y-14 md:space-y-16">
			{#each groups as group, g (g)}
				{@const photoFirst = g % 2 === 1}
				<div class="grid items-stretch gap-6 md:grid-cols-2 md:gap-10">
					<div class={['flex flex-col gap-6', photoFirst && 'md:order-2', !group.photo && 'md:col-span-2']}>
						{#each group.items as item (item.title)}
							{@render entryCard(item)}
						{/each}
					</div>
					{#if group.photo}
						<figure class={['relative min-h-64 md:min-h-80', photoFirst && 'md:order-1']}>
							<img
								src={group.photo}
								alt=""
								loading="lazy"
								class="absolute inset-0 h-full w-full rounded-2xl object-cover shadow-md ring-1 ring-black/5"
							/>
						</figure>
					{/if}
				</div>
			{/each}

			{#if trailingPhotos.length}
				<div class="grid gap-6 sm:grid-cols-2 md:grid-cols-3">
					{#each trailingPhotos as src (src)}
						<img
							{src}
							alt=""
							loading="lazy"
							class="aspect-[4/3] w-full rounded-2xl object-cover shadow-md ring-1 ring-black/5"
						/>
					{/each}
				</div>
			{/if}
		</div>

		{#if journeyPhotos.length === 0}
			<div
				class="mt-10 flex flex-col items-center justify-center gap-3 rounded-xl border border-dashed border-border p-8 text-center text-muted-foreground"
			>
				<VeenaMark class="h-7 w-7 text-primary/50" />
				<p class="text-sm">
					Add photos to <code>src/lib/assets/journey/</code> to weave them into the timeline.
				</p>
			</div>
		{/if}
	{/if}
</Section>
