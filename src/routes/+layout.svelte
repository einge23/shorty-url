<script lang="ts">
		import '../app.css';
		import favicon from '$lib/assets/favicon.svg';
</script>

<svelte:head>
		<link rel="icon" href={favicon} />
</svelte:head>

<div class="min-h-screen w-full bg-[#0f172a] relative">
	<div
		class="absolute inset-0 z-0 pointer-events-none"
		style="background-image: radial-gradient(circle 600px at 50% 50%, rgba(59,130,246,0.3), transparent);"
		aria-hidden="true"
	></div>

	<div class="relative z-10">
		<nav class="bg-transparent"></nav>
		<slot />
	</div>
</div>
