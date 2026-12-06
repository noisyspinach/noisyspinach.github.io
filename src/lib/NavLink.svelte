<script>
	import { page } from '$app/state';

	/** @type {{ href: string, children: import('svelte').Snippet }} */
	let { href, children } = $props();

	// "/" only matches itself
	let active = $derived(
		href === '/' ? page.url.pathname === '/' : page.url.pathname.startsWith(href)
	);
</script>

<a {href} class="nav-link" class:active aria-current={active ? 'page' : undefined}>
	{@render children()}
</a>
