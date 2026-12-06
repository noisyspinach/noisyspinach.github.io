<script>
	import Nav from '#lib/Nav.svelte';
	import { asset } from '$app/paths';
	import '@fontsource/adwaita-sans';
	import '../app.css';

	/** @type {{ children: import('svelte').Snippet }} */
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" type="image/svg+xml" href={asset('favicon.svg')} />
</svelte:head>

<Nav />

<main class="page-main">
	{@render children()}
</main>
