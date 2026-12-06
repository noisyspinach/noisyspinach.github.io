<script>
	import { asset, resolve } from '$app/paths';
	import ProfilePicture from '#lib/ProfilePicture.svelte';
	import RollingFavicon from '#lib/RollingFavicon.svelte';
</script>

<svelte:head>
	<title>dotun</title>
</svelte:head>

<section class="home-section">
	<ProfilePicture />
	<div class="home-text">
		<h1>hello!</h1>
		<p>
			i am dotun / noisyspinach. i do mostly web dev although i can use Java/Kotlin, C/C++, Rust and
			more.
		</p>
		<p>
			i am also a website moderator on <a href="https://penguinmod.com/profile?user=dotun">
				PenguinMod
			</a>
			and <a href="https://hymenia.com">Hymenia</a>.
		</p>
		<p>
			i am currently working on Hymenia, Lichenic and Semmes. you can see more about those on my
			<a href={resolve('/projects')}>projects page</a>.
		</p>
	</div>
</section>
<RollingFavicon
	images={[asset('favicon.svg'), asset('favicon-clicked.svg')]}
	size={40}
	speed={100}
/>
