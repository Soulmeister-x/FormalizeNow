<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<header class="mb-4 border bg-gray-400">Welcome</header>

{@render children?.()}

<footer class="mt-4 border bg-gray-400">Formalize Now</footer>
