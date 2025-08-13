<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>
<main class="grid items-center justify-items-center bg-black h-screen w-screen text-white">
{@render children?.()}
</main>
