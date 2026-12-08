<script>
	import Footer from '#lib/Footer.svelte';
	import Nav from '#lib/Nav.svelte';
	import Runner from '#lib/RollingFavicon.svelte';
	import '@fontsource/adwaita-sans';
	import '../app.css';

	/** @type {{ children: import('svelte').Snippet }} */
	let { children } = $props();
</script>

<Nav />

<main>
	{@render children()}
</main>

<Footer />
<Runner />
