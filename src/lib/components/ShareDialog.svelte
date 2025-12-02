<script lang="ts">
	import { createEventDispatcher } from 'svelte';

	let { open = false, url = '' } = $props();

	const dispatch = createEventDispatcher();
	let copied = $state(false);

	function close() {
		dispatch('close');
	}

	async function copyUrl() {
		if (!url) return;
		try {
			await navigator.clipboard.writeText(url);
			copied = true;
			setTimeout(() => {
				copied = false;
			}, 2000);
		} catch (e) {
			// fallback: nothing special for now
		}
	}

	function handleBackdropClick(event: MouseEvent) {
		// 배경을 직접 클릭했을 때만 닫기 (다이얼로그 안쪽 클릭은 무시)
		if (event.target === event.currentTarget) {
			close();
		}
	}

	function handleBackdropKey(event: KeyboardEvent) {
		if (event.key === 'Escape' || event.key === 'Enter' || event.key === ' ') {
			event.preventDefault();
			close();
		}
	}
</script>

{#if open}
	<div
		class="dialog-backdrop"
		role="button"
		tabindex="0"
		onclick={handleBackdropClick}
		onkeydown={handleBackdropKey}
	>
		<div class="dialog">
			<h2 class="dialog-title">Share this nickname</h2>
			<p class="dialog-description">
				Copy the link below and share it with your friends. They&apos;ll see the same nickname result screen.
			</p>

			<div class="url-box">
				<input class="url-input" type="text" readonly value={url} />
				<button class="copy-btn" type="button" onclick={copyUrl}>
					{#if copied}
						Copied!
					{:else}
						Copy
					{/if}
				</button>
			</div>

			<button class="close-btn" type="button" onclick={close}>
				Close
			</button>
		</div>
	</div>
{/if}

<style>
	.dialog-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(15, 23, 42, 0.45);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 200;
	}

	.dialog {
		width: 100%;
		max-width: 480px;
		background: #ffffff;
		border-radius: 1.25rem;
		padding: 1.75rem 1.75rem 1.5rem;
		box-shadow: 0 20px 55px rgba(15, 23, 42, 0.35);
	}

	.dialog-title {
		margin: 0 0 0.5rem;
		font-size: 1.3rem;
		font-weight: 700;
		color: #111827;
	}

	.dialog-description {
		margin: 0 0 1.25rem;
		font-size: 0.9rem;
		color: #6b7280;
		line-height: 1.5;
	}

	.url-box {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.25rem;
	}

	.url-input {
		flex: 1;
		padding: 0.65rem 0.8rem;
		border-radius: 0.6rem;
		border: 1px solid #e5e7eb;
		font-size: 0.9rem;
		color: #111827;
		background: #f9fafb;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.copy-btn {
		padding: 0.6rem 0.9rem;
		border-radius: 0.6rem;
		border: none;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: #ffffff;
		font-size: 0.85rem;
		font-weight: 600;
		cursor: pointer;
		white-space: nowrap;
	}

	.close-btn {
		width: 100%;
		padding: 0.65rem 1rem;
		border-radius: 0.75rem;
		border: 1px solid #e5e7eb;
		background: #ffffff;
		color: #374151;
		font-size: 0.9rem;
		font-weight: 500;
		cursor: pointer;
	}

	@media (max-width: 640px) {
		.dialog {
			margin: 0 1rem;
			padding: 1.5rem 1.25rem 1.25rem;
		}
	}
</style>


