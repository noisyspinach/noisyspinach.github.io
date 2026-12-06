<script>
	import { asset } from '$app/paths';
	import { onMount } from 'svelte';

	/** first picture rolls, second shows when stopped
	 * @type {{ images?: string[], size?: number, speed?: number }} */
	let {
		images = [asset('favicon.svg'), asset('favicon-clicked.svg')],
		size = 40,
		speed = 100
	} = $props();

	let stopped = $state(false);
	let width = $state(0);
	/** @type {HTMLButtonElement | undefined} */
	let ball = $state();

	// position (px) and direction
	let x = 0;
	let dir = 1;

	onMount(() => {
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		let last = performance.now();
		let id = 0;

		/** @param {number} now */
		function tick(now) {
			// cap dt so it does not jump after the tab was hidden
			let dt = Math.min((now - last) / 1000, 0.05);
			last = now;
			if (!stopped && ball) {
				let max = Math.max(width - size, 0);
				x += dir * speed * dt;
				// turn around at the edges
				if (x > max) {
					x = max;
					dir = -1;
				}
				if (x < 0) {
					x = 0;
					dir = 1;
				}
				// distance rolled = radius * angle, so no sliding
				let deg = (x / (size / 2)) * (180 / Math.PI);
				ball.style.transform = `translateX(${x}px) rotate(${deg}deg)`;
			}
			id = requestAnimationFrame(tick);
		}

		id = requestAnimationFrame(tick);
		return () => cancelAnimationFrame(id);
	});
</script>

<div class="rolling-favicon-track" bind:clientWidth={width} style:--size="{size}px">
	<button
		bind:this={ball}
		class="rolling-favicon-ball"
		onclick={() => (stopped = !stopped)}
		aria-label={stopped ? 'Make it roll again' : 'Make it stop'}
	>
		<img
			src={stopped ? images[1] : images[0]}
			alt="The rolling favicon at the bottom of the page"
		/>
	</button>
</div>
