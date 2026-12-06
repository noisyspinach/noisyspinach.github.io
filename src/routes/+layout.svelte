<script>
	import Nav from '#lib/Nav.svelte';
	import '@fontsource/adwaita-sans';
	import '../app.css';

	/** @type {{ children: import('svelte').Snippet }} */
	let { children } = $props();
</script>

<Nav />

<main class="page-main">
	{@render children()}
</main>
