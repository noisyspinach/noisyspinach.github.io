<script>
	import Webring from '#lib/Webring.svelte';

	// leave empty to hide link (for forkers)
	let repo = 'https://github.com/noisyspinach/noisyspinach.github.io';
</script>

<footer>
	<Webring />
	<p>
		Open source under the MIT license{#if repo}
			<br /> <a href={repo}>View repository</a>{/if}
	</p>
</footer>
