<script lang="ts">
	import VerticalSection from '$lib/components/VerticalSection.svelte';
	import LineDecoration from '@/lib/components/LineDecoration.svelte';
</script>

<VerticalSection>
	<slot />
</VerticalSection>
<LineDecoration class="absolute transform rotate-2" />
