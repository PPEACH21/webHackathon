<script>
	import favicon from '$lib/assets/favicon.svg';
	import "../app.css";
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>STUPID SHIT HACKATHON</title>
</svelte:head>

{@render children?.()}
