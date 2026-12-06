<script>
	import { asset } from '$app/paths';
</script>

<object
	class="profile-picture"
	data={asset('pfp.svg')}
	type="image/svg+xml"
	aria-label="my profile picture. click to make me blink"
>
	<!-- svelte-ignore a11y_img_redundant_alt -->

	<img src={asset('pfp.svg')} alt="My profile picture" />
</object>
