<script>
	import { page } from '$app/state';
	import { resolve } from '$app/paths';
</script>

<svelte:head>
	<title>{page.status === 404 ? 'Page not found' : 'Something went wrong'} | dotun</title>
</svelte:head>

<section class="error-page">
	<p class="error-status">{page.status}</p>
	<h1>{page.status === 404 ? 'Page not found' : 'Something went wrong'}</h1>
	<p>
		{page.status === 404
			? "The page you're looking for doesn't exist."
			: 'Something went wrong while loading this page.'}
	</p>
	<a href={resolve('/')}>Back to home</a>
</section>
