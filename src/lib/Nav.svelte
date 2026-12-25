<script>
	import { page } from '$app/state';
	import { asset, resolve } from '$app/paths';
	import { onMount } from 'svelte';

	let links = [
		{ path: '/', href: resolve('/'), label: 'Home' },
		{ path: '/projects', href: resolve('/projects'), label: 'Projects' },
		{ path: '/', href: 'https://discord.gg/4jMMEY9WAN', label: 'Discord Server' },
	];

	/** @type {HTMLElement | undefined} */
	let bar = $state();
	/** @type {HTMLElement | undefined} */
	let tabsEl = $state();
	/** set after quick-liquid loads
	 * @type {any} */
	let tabBar;

	// -1 = none
	let index = $derived(
		links.findIndex((link) => page.route.id === link.path)
	);

	// follow the route (back button, links in the page)
	$effect(() => {
		if (index >= 0) tabBar?.select(index);
	});

	onMount(() => {
		/** @type {any[]} */
		let glass = [];
		let gone = false;

		(async () => {
			// loaded here so it never runs on the server
			let { LiquidGlassEngine, LiquidTabBar } = await import('quick-liquid');
			if (gone || !bar || !tabsEl) return;

			// the bar itself
			glass.push(
				new LiquidGlassEngine(bar, { material: 'clear', borderRadius: 14, dynamicLighting: true })
			);

			// the pill that slides between tabs
			tabBar = new LiquidTabBar(tabsEl, [...tabsEl.querySelectorAll('a')], { spring: 'snappy' });
			glass.push(
				new LiquidGlassEngine(tabBar.getIndicator(), { material: 'clear', borderRadius: 999 })
			);

			if (index >= 0) tabBar.select(index);
		})();

		return () => {
			gone = true;
			for (let g of glass) g.destroy();
			tabBar?.destroy?.();
		};
	});
</script>

<header class="site-header">
	<nav class="site-nav">
		<div class="glass" bind:this={bar} aria-hidden="true"></div>
		<a href={resolve('/')} class="logo" aria-label="home">
			<img src={asset('favicon.svg')} alt="" width="36" height="36" />
		</a>
		<div class="tabs" bind:this={tabsEl}>
			{#each links as link, i}
				<a
					href={link.href}
					class="site-nav-link"
					aria-current={i === index ? 'page' : undefined}
					onclick={() => tabBar?.select(i)}
				>
					{link.label}
				</a>
			{/each}
		</div>
	</nav>
</header>
