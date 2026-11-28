<script lang="ts">
	import { links } from '$lib/links';
	import CopyButton from '$lib/components/CopyButton.svelte';

	type Contact = { name: string; icon: string; handle: string; href: string; copyable?: boolean };

	const email = links.email.replace('mailto:', '');

	const sections: { title: string; contacts: Contact[] }[] = [
		{
			title: 'Professional',
			contacts: [
				{ name: 'GitHub', icon: 'mdi:github', handle: 'JaryJay', href: links.github },
				{ name: 'LinkedIn', icon: 'mdi:linkedin', handle: 'jay-ren', href: links.linkedin },
				{ name: 'Email', icon: 'mdi:email', handle: email, href: links.email, copyable: true },
			],
		},
		{
			title: 'Personal',
			contacts: [
				{
					name: 'Discord',
					icon: 'ic:baseline-discord',
					handle: 'jaryjay',
					href: links.discord,
					copyable: true,
				},
				{
					name: 'Instagram',
					icon: 'mdi:instagram',
					handle: 'jary.jay',
					href: links.instagram,
					copyable: true,
				},
				{ name: 'Facebook', icon: 'mdi:facebook', handle: 'Jay Ren', href: links.facebook },
			],
		},
	];
</script>

<svelte:head>
	<title>Contact Me</title>
	<meta name="description" content="Here's how to contact me" />
</svelte:head>

<h2 class="section-label">Contact Me</h2>

<div class="grid gap-8 md:grid-cols-2">
	{#each sections as section}
		<section>
			<h3 class="text-sm font-semibold uppercase tracking-wider text-muted-foreground pb-2">
				{section.title}
			</h3>
			<ul class="divide-y divide-border border-y border-border">
				{#each section.contacts as contact (contact.name)}
					<li class="flex items-stretch gap-1 list-none">
						<a
							href={contact.href}
							target="_blank"
							rel="noopener noreferrer"
							class="group flex-1 min-w-0 flex items-center gap-3 py-3 px-2 -mx-2 rounded-md transition-colors hover:bg-muted/50"
						>
							<span class="iconify size-5 shrink-0" data-icon={contact.icon} data-inline="false" />
							<span class="font-medium w-20 shrink-0">{contact.name}</span>
							<span class="text-muted-foreground truncate">{contact.handle}</span>
							<span
								class="iconify size-4 shrink-0 ml-auto text-muted-foreground opacity-50 transition-opacity group-hover:opacity-100"
								data-icon="mdi:open-in-new"
								data-inline="false"
							/>
						</a>
						{#if contact.copyable}
							<CopyButton text={contact.handle} />
						{:else}
							<span class="w-9 shrink-0" aria-hidden="true" />
						{/if}
					</li>
				{/each}
			</ul>
		</section>
	{/each}
</div>
