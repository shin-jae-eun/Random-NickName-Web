<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import UserIcon from '$lib/assets/usericon.svelte';
	import ShareDialog from '$lib/components/ShareDialog.svelte';
	import { browser } from '$app/environment';

	let { children } = $props();

	let isShareOpen = $state(false);
	let shareUrl = $state('');

	function openShare() {
		if (browser) {
			shareUrl = window.location.href;
		}
		isShareOpen = true;
	}

	function closeShare() {
		isShareOpen = false;
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<header class="header">
	<div class="left-group">
		<div class="circle-user-icon">
			<UserIcon width={25} height={25} />
		</div>
		<div class="header-text">
			<h1 class="header-title">Random Nickname Generator</h1>
		</div>
	</div>

	<button
		class="share-button"
		type="button"
		onclick={openShare}
		aria-label="Share current nickname result URL"
	>
		<span class="share-icon">🔗</span>
		<span class="share-label">Share</span>
	</button>
</header>

<main class="main-content">
	{@render children()}
</main>

<ShareDialog open={isShareOpen} url={shareUrl} on:close={closeShare} />

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: system-ui, -apple-system, sans-serif;
	}

	.header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		padding: 1rem 2rem;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
		position: sticky;
		top: 0;
		background-color: white;
		z-index: 100;
	}

	.left-group {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.circle-user-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 35px;
		height: 35px;
		border-radius: 50%;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	}

	.header :global(svg) {
		flex-shrink: 0;
		filter: brightness(0) invert(1);
	}

	.header-text {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.header-title {
		margin: 0;
		font-size: 1.5rem;
		font-weight: 700;
		line-height: 1.2;
	}

	.share-button {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.35rem;
		padding: 0.35rem 0.8rem;
		border-radius: 999px;
		border: 1px solid #e5e7eb;
		background: #f9fafb;
		cursor: pointer;
		transition: background-color 0.15s, transform 0.15s, box-shadow 0.15s;
		font-size: 0.9rem;
		color: #374151;
	}

	.share-button:hover {
		background: #eef2ff;
		box-shadow: 0 2px 6px rgba(148, 163, 184, 0.5);
		transform: translateY(-1px);
	}

	.share-icon {
		font-size: 1.05rem;
	}

	.share-label {
		font-weight: 500;
	}

	.main-content {
		min-height: calc(100vh - 80px);
	}

	@media (max-width: 640px) {
		.header {
			padding: 0.75rem 1rem;
		}

		.header-title {
			font-size: 1.25rem;
		}
	}
</style>
