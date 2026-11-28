<script lang="ts">
	import { onDestroy } from 'svelte';
	import { cn } from '$lib/utils';

	/** Text written to the clipboard. */
	export let text: string;

	let state: 'idle' | 'copied' | 'failed' = 'idle';
	let timer: ReturnType<typeof setTimeout> | undefined;

	async function copy() {
		try {
			await navigator.clipboard.writeText(text);
			state = 'copied';
		} catch {
			state = 'failed';
		}
		clearTimeout(timer);
		timer = setTimeout(() => (state = 'idle'), 1500);
	}

	onDestroy(() => clearTimeout(timer));
</script>

<button
	type="button"
	on:click|stopPropagation={copy}
	aria-label={`Copy ${text}`}
	title={state === 'copied' ? 'Copied!' : state === 'failed' ? 'Copy failed' : `Copy ${text}`}
	class={cn(
		'w-9 shrink-0 grid place-items-center rounded-md text-muted-foreground transition-colors hover:bg-muted/50 hover:text-foreground',
		$$props.class,
	)}
>
	<!-- Both icons stay mounted: the Iconify script replaces spans with SVGs Svelte can't track -->
	<span class="contents" class:hidden={state === 'copied'}>
		<span class="iconify size-4" data-icon="mdi:content-copy" data-inline="false" />
	</span>
	<span class="contents text-green-600 dark:text-green-400" class:hidden={state !== 'copied'}>
		<span class="iconify size-4" data-icon="mdi:check" data-inline="false" />
	</span>
	<span class="sr-only" aria-live="polite">
		{state === 'copied' ? 'Copied' : state === 'failed' ? 'Copy failed' : ''}
	</span>
</button>
