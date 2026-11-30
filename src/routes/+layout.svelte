<script>
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import '../app.css';
	import { ModeWatcher } from 'mode-watcher';
	import { page } from '$app/stores';
</script>

<ModeWatcher />
<!-- Clip decorative overflow (e.g. LineDecoration blobs) so mobile scroll-lock doesn't mistake it for a scrollbar -->
<div class="app overflow-x-clip">
	<Header />

	{#key $page.url.pathname}
		<main>
			<slot />
		</main>
	{/key}

	<Footer />
</div>
