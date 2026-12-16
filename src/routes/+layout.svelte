<script>
    import Header from '#lib/components/Header.svelte';
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import Opener from '#lib/components/Opener.svelte';
	import Fondo from '#lib/components/Fondo.svelte';
	import Crt from '#lib/components/Crt.svelte';

	/** @type {{children: import('svelte').Snippet}} */
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet"
/>
</svelte:head>

<Fondo />

<Opener />

<Header />

{@render children()}

<Crt />

