<script lang="ts">
	import { page } from '$app/state';
	import { site } from '#lib/config/site.ts';

	interface Props {
		title?: string;
		description?: string;
		imageUrl?: string;
		imageAlt?: string;
		canonicalUrl?: string;
		noIndex?: boolean;
		type?: 'website' | 'article';
	}

	let {
		title,
		description = site.description,
		imageUrl = site.image,
		imageAlt = site.imageAlt,
		canonicalUrl,
		noIndex = false,
		type = 'website'
	}: Props = $props();

	const finalTitle = $derived(title ? `${title} | ${site.name}` : site.name);

	const computedCanonicalUrl = $derived(new URL(canonicalUrl ?? page.url.pathname, site.url).href);

	const computedImageUrl = $derived(new URL(imageUrl, site.url).href);

	const websiteSchema = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'WebSite',
		name: site.name,
		url: new URL('/', site.url).href,
		description: site.description
	}).replace(/</g, '\\u003c');
</script>

<svelte:head>
	<title>{finalTitle}</title>

	<meta name="description" content={description} />
	<meta
		name="robots"
		content={noIndex ? 'noindex, nofollow' : 'index, follow, max-image-preview:large'}
	/>

	{#if !noIndex}
		<link rel="canonical" href={computedCanonicalUrl} />
	{/if}

	<!-- Open Graph -->
	<meta property="og:type" content={type} />
	<meta property="og:title" content={finalTitle} />
	<meta property="og:description" content={description} />
	<meta property="og:image" content={computedImageUrl} />
	<meta property="og:image:alt" content={imageAlt} />
	<meta property="og:url" content={computedCanonicalUrl} />
	<meta property="og:site_name" content={site.name} />
	<meta property="og:locale" content="en_US" />

	<!-- Twitter / X -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={finalTitle} />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content={computedImageUrl} />
	<meta name="twitter:image:alt" content={imageAlt} />

	{#if page.url.pathname === '/' && !noIndex}
		{@html `<script type="application/ld+json">${websiteSchema}</script>`}
	{/if}
</svelte:head>
