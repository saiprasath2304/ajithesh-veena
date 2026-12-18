<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { fade } from 'svelte/transition';
	import { site } from '$lib/site.js';
	// MUSIC OFF — uncomment to restore
	// import MusicIcon from '@lucide/svelte/icons/music';
	// import Volume2Icon from '@lucide/svelte/icons/volume-2';

	/**
	 * First-visit intro: the animated AV logo plays on black, then the visitor
	 * clicks "Enter" and the site fades in with a short excerpt of Ajitesh's
	 * "Kurumugil" (Sita Ramam) playing and fading out on its own.
	 *
	 * Why a button: browsers refuse to autoplay sound until the visitor has
	 * interacted with the page, so a "play music on arrival" can only be honoured
	 * through a click. The Enter button is that click.
	 *
	 * MUSIC IS CURRENTLY OFF. To bring it back, uncomment every block marked
	 * "MUSIC OFF" below, and delete the plain Enter button's `enter(false)` one.
	 *
	 * Shown once per browser session (sessionStorage) — the inline script in
	 * src/app.html hides it before first paint on later page loads.
	 *
	 * Media lives in static/intro/:
	 *  - logo-intro.mp4         the logo animation (silent, watermark cropped)
	 *  - logo-intro-poster.jpg  its final frame (reduced-motion fallback)
	 *  - kurumugil-intro.mp3    ~21s excerpt (0:30–0:52 of youtu.be/00GWEsZz42I)
	 *                           with the fade-in/fade-out baked into the file
	 */
	const SEEN_KEY = 'av-intro-seen';
	const VIDEO_SRC = '/intro/logo-intro.mp4';
	const POSTER_SRC = '/intro/logo-intro-poster.jpg';
	// MUSIC OFF — uncomment to restore
	// const AUDIO_SRC = '/intro/kurumugil-intro.mp3';
	// const MUSIC_VOLUME = 0.8;

	let visible = $state(true);
	let ready = $state(false);
	let ended = $state(false);
	let reduceMotion = $state(false);
	// MUSIC OFF — uncomment to restore
	// let playing = $state(false);
	let enterButton = $state<HTMLButtonElement | null>(null);
	// MUSIC OFF — uncomment to restore
	// let audio: HTMLAudioElement | null = null;

	onMount(() => {
		if (document.documentElement.classList.contains('intro-skip')) {
			visible = false;
			return;
		}
		reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

		// MUSIC OFF — uncomment to restore
		// audio = new Audio(AUDIO_SRC);
		// audio.preload = 'auto';
		// audio.addEventListener('ended', () => (playing = false));

		const revealTimer = setTimeout(
			async () => {
				ready = true;
				await tick();
				enterButton?.focus({ preventScroll: true });
			},
			reduceMotion ? 0 : 1800
		);
		const onKey = (e: KeyboardEvent) => {
			if (e.key === 'Escape') enter(false);
		};
		window.addEventListener('keydown', onKey);
		return () => {
			clearTimeout(revealTimer);
			window.removeEventListener('keydown', onKey);
		};
	});

	// MUSIC OFF: `withMusic` is unused while the block below is commented out
	function enter(withMusic: boolean) {
		if (!visible) return;
		try {
			sessionStorage.setItem(SEEN_KEY, '1');
		} catch {
			// private mode etc. — the intro just shows again next load
		}
		// MUSIC OFF — uncomment to restore
		// if (withMusic && audio) {
		// 	audio.volume = MUSIC_VOLUME;
		// 	audio
		// 		.play()
		// 		.then(() => (playing = true))
		// 		.catch(() => (playing = false));
		// }
		visible = false;
		document.documentElement.classList.add('intro-done');
	}

	// MUSIC OFF — uncomment to restore
	// /** Gentle fade rather than a hard cut when the visitor silences it. */
	// function stopMusic() {
	// 	const a = audio;
	// 	if (!a) return;
	// 	playing = false;
	// 	const start = a.volume;
	// 	const t0 = performance.now();
	// 	const step = (now: number) => {
	// 		const k = Math.min(1, (now - t0) / 600);
	// 		a.volume = start * (1 - k);
	// 		if (k < 1) requestAnimationFrame(step);
	// 		else a.pause();
	// 	};
	// 	requestAnimationFrame(step);
	// }
</script>

{#if visible}
	<div
		class="intro-splash fixed inset-0 z-[100] flex flex-col items-center justify-center gap-8 bg-black px-6"
		role="dialog"
		aria-modal="true"
		aria-label={`Welcome to ${site.brand}`}
		out:fade={{ duration: 900 }}
	>
		<div class="intro-media w-full max-w-3xl">
			{#if reduceMotion}
				<img src={POSTER_SRC} alt={site.brand} class="mx-auto max-h-[62vh] w-auto object-contain" />
			{:else}
				<video
					src={VIDEO_SRC}
					poster={POSTER_SRC}
					autoplay
					muted
					playsinline
					preload="auto"
					aria-label={`${site.brand} logo animation`}
					class="mx-auto max-h-[62vh] w-auto object-contain"
					onended={() => (ended = true)}
				></video>
			{/if}
		</div>

		<div
			class="flex flex-col items-center gap-4 transition-all duration-1000 ease-out"
			class:opacity-0={!ready}
			class:translate-y-2={!ready}
			class:pointer-events-none={!ready}
		>
			<button
				bind:this={enterButton}
				type="button"
				onclick={() => enter(false)}
				class="intro-enter flex items-center gap-3 rounded-full border border-[#c9a14a]/70 px-9 py-3 text-sm font-medium tracking-[0.35em] text-[#ecd9a4] uppercase transition-all duration-300 hover:scale-105 hover:border-[#c9a14a] hover:bg-[#c9a14a]/15 focus-visible:ring-2 focus-visible:ring-[#c9a14a] focus-visible:outline-none"
				class:intro-enter-pulse={ended}
			>
				Enter
			</button>
			<!-- MUSIC OFF — replace the button above with these two:
			<button
				bind:this={enterButton}
				type="button"
				onclick={() => enter(true)}
				class="intro-enter flex items-center gap-3 rounded-full border border-[#c9a14a]/70 px-9 py-3 text-sm font-medium tracking-[0.35em] text-[#ecd9a4] uppercase transition-all duration-300 hover:scale-105 hover:border-[#c9a14a] hover:bg-[#c9a14a]/15 focus-visible:ring-2 focus-visible:ring-[#c9a14a] focus-visible:outline-none"
				class:intro-enter-pulse={ended}
			>
				<MusicIcon class="size-4" aria-hidden="true" />
				Enter
			</button>
			<button
				type="button"
				onclick={() => enter(false)}
				class="text-xs tracking-wider text-white/45 transition-colors hover:text-white/80"
			>
				Enter without sound
			</button>
			-->
		</div>
	</div>
{/if}

<!-- MUSIC OFF — uncomment to restore
{#if playing}
	<button
		type="button"
		onclick={stopMusic}
		transition:fade={{ duration: 400 }}
		class="fixed bottom-5 left-5 z-50 flex items-center gap-2 rounded-full bg-primary py-2 pr-4 pl-3 text-xs font-medium text-primary-foreground shadow-lg ring-1 ring-black/10 transition-transform hover:scale-105"
		aria-label="Stop music"
		title="Stop music"
	>
		<Volume2Icon class="size-4 animate-pulse" aria-hidden="true" />
		Kurumugil · Stop
	</button>
{/if}
-->

<style>
	/* Soften the video's rectangular edge into the black page */
	.intro-media :global(video),
	.intro-media :global(img) {
		mask-image: radial-gradient(ellipse 75% 75% at center, black 62%, transparent 100%);
	}
	@keyframes intro-pulse {
		0%,
		100% {
			box-shadow: 0 0 0 0 rgb(201 161 74 / 0.45);
		}
		50% {
			box-shadow: 0 0 0 10px rgb(201 161 74 / 0);
		}
	}
	.intro-enter-pulse {
		animation: intro-pulse 2.2s ease-in-out infinite;
	}
</style>
