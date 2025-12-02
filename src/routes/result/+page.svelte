<script lang="ts">
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';

	let currentNickname = '';
	let currentStyle = 'Aesthetic';
	let charCount = 0;

	$: {
		const url = $page.url;
		currentNickname = url.searchParams.get('nickname') ?? '';
		currentStyle = url.searchParams.get('style') ?? 'Aesthetic';
		charCount = currentNickname.length;
	}

	function copyToClipboard() {
		if (currentNickname) {
			navigator.clipboard.writeText(currentNickname);
		}
	}

	function goHome() {
		goto('/');
	}
</script>

<div class="page-container">
	<section class="success-section">
		<div class="success-card">
			<div class="success-icon">✔</div>
			<h2 class="success-title">Nickname Created Successfully!</h2>

			<div class="nickname-result">
				<span class="nickname-label">Your New Nickname</span>
				<button type="button" class="nickname-result-box" onclick={copyToClipboard}>
					<span class="nickname-result-text">{currentNickname}</span>
					<span class="nickname-copy-icon">📋</span>
				</button>
				<p class="nickname-meta-text">
					{charCount} characters · {currentStyle}
				</p>
			</div>

			<button class="generate-another-btn" type="button" onclick={goHome}>
				<span class="btn-icon">🔄</span>
				Generate Another
			</button>

			<div class="success-help">
				<span class="help-text">Need help?</span>
				<button class="help-link" type="button">Contact Support</button>
			</div>
		</div>

		<button class="back-home-btn" type="button" onclick={goHome}>
			← Back to Home
		</button>
	</section>
</div>

<style>
	.page-container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 3rem 2rem;
	}

	.success-section {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		margin: 4rem 0;
	}

	.success-card {
		max-width: 420px;
		width: 100%;
		background: #ffffff;
		border-radius: 1.5rem;
		padding: 2.5rem 2rem;
		box-shadow: 0 18px 45px rgba(15, 23, 42, 0.12);
		text-align: center;
		position: relative;
	}

	.success-icon {
		width: 64px;
		height: 64px;
		border-radius: 999px;
		background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);
		display: flex;
		align-items: center;
		justify-content: center;
		color: #ffffff;
		font-size: 2rem;
		margin: 0 auto 1.5rem;
		box-shadow: 0 10px 30px rgba(34, 197, 94, 0.45);
	}

	.success-title {
		font-size: 1.6rem;
		font-weight: 800;
		margin-bottom: 0.75rem;
		color: #111827;
	}

	.success-subtitle {
		font-size: 0.9rem;
		color: #6b7280;
		line-height: 1.5;
		margin-bottom: 2rem;
	}

	.nickname-result {
		margin-bottom: 2rem;
	}

	.nickname-label {
		display: block;
		font-size: 0.8rem;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		color: #9ca3af;
		margin-bottom: 0.4rem;
	}

	.nickname-result-box {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 1rem 1.25rem;
		border-radius: 0.9rem;
		background: linear-gradient(135deg, #eef2ff 0%, #e0f2fe 100%);
		cursor: pointer;
		box-shadow: inset 0 0 0 1px rgba(129, 140, 248, 0.35);
		width: 100%;
		border: none;
	}

	.nickname-result-text {
		font-size: 1.3rem;
		font-weight: 700;
		color: #1d4ed8;
	}

	.nickname-copy-icon {
		font-size: 1.1rem;
		color: #4b5563;
	}

	.nickname-meta-text {
		margin-top: 0.75rem;
		font-size: 0.85rem;
		color: #6b7280;
	}

	.generate-another-btn {
		width: 100%;
		padding: 0.9rem 1.5rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: #ffffff;
		border: none;
		border-radius: 0.75rem;
		font-size: 1rem;
		font-weight: 600;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		cursor: pointer;
		box-shadow: 0 10px 30px rgba(88, 80, 236, 0.5);
		margin-bottom: 1.75rem;
	}

	.generate-another-btn:hover {
		transform: translateY(-1px);
	}

	.success-help {
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 0.35rem;
		font-size: 0.82rem;
		color: #9ca3af;
	}

	.help-link {
		background: none;
		border: none;
		color: #6366f1;
		cursor: pointer;
		font-size: 0.82rem;
		text-decoration: underline;
	}

	.back-home-btn {
		margin-top: 1.75rem;
		background: none;
		border: none;
		color: #6b7280;
		font-size: 0.85rem;
		cursor: pointer;
	}

	.btn-icon {
		font-size: 1.25rem;
	}

	@media (max-width: 640px) {
		.success-card {
			padding: 2rem 1.5rem;
		}
	}
</style>


