<script lang="ts">
	import { Check, ChevronDown } from '$lib/icons/index.js';
	import { fade } from 'svelte/transition';
	import { goto } from '$app/navigation';

	let characterLimit = $state<number | ''>(10);
	let limitError = $state('');
	let canGenerate = $state(true);

	let includeInput = $state('');
	let includeWords = $state<string[]>([]);
	let includeError = $state('');

	$effect(() => {
		const value = Number(characterLimit);

		// 비어 있거나 숫자가 아니면 버튼 비활성화 + 에러 메시지
		if (!Number.isFinite(value) || characterLimit === '' || value <= 0) {
			canGenerate = false;
			limitError = 'Please enter a character limit before generating a nickname.';
			return;
		}

		if (value > 50) {
			characterLimit = 50;
			limitError = 'Character limit can be at most 50 characters.';
			canGenerate = true;
		} else {
			limitError = '';
			canGenerate = true;
		}
	});

	//감성(Aesthetic), 귀여움 (Cute), 멋짐 (Cool), 중2병 (Edgy), K-pop, 판타지 (Fantasy), Hip-hop (Hip)
	const styleOptions = ['Aesthetic', 'Cute', 'Cool', 'Fantasy', 'Hip', 'K-pop', 'Edgy'];
	let styleConcept = $state('Aesthetic');
	let isOpen = $state(false);
	let selectMenu: HTMLDivElement;
	let selectTrigger: HTMLButtonElement;

	function toggleSelect() {
		isOpen = !isOpen;
	}

	function selectOption(option: string) {
		styleConcept = option;
		isOpen = false;
	}

	function handleClickOutside(event: MouseEvent) {
		const target = event.target as Node;
		if (
			selectMenu &&
			selectTrigger &&
			!selectMenu.contains(target) &&
			!selectTrigger.contains(target)
		) {
			isOpen = false;
		}
	}

	$effect(() => {
		if (isOpen) {
			// 다음 틱에 이벤트 리스너 추가하여 같은 클릭 이벤트가 전파되지 않도록 함
			setTimeout(() => {
				document.addEventListener('click', handleClickOutside);
			}, 0);
			return () => {
				document.removeEventListener('click', handleClickOutside);
			};
		}
	});

	function addIncludeWord() {
		const word = includeInput.trim();
		if (!word) {
			return;
		}

		if (includeWords.length >= 3) {
			includeError = 'Include Word는 최대 3개까지 추가할 수 있어요.';
			return;
		}

		if (!includeWords.includes(word)) {
			includeWords = [...includeWords, word];
		}

		includeInput = '';
		includeError = '';
	}

	function handleIncludeKey(event: KeyboardEvent) {
		if (event.key === 'Enter') {
			event.preventDefault();
			addIncludeWord();
		}
	}

	function generateNicknames() {
		// 임시 닉네임 생성 로직 (나중에 실제 API로 교체 가능)
		const prefixes = ['Star', 'Moon', 'Cloud', 'Sweet', 'Velvet', 'Starry'];
		const suffixes = ['Dream', 'Glow', 'Pixie', 'Rose', 'Pea', 'Nine'];

		const prefix = prefixes[Math.floor(Math.random() * prefixes.length)];
		const suffix = suffixes[Math.floor(Math.random() * suffixes.length)];
		let nickname = prefix + suffix;

		// Include word들이 있으면 앞에 붙이기 (닉네임은 1개만 생성)
		if (includeWords.length > 0) {
			const prefix = includeWords.join(' ');
			nickname = `${prefix} ${nickname}`;
		}

		// Character limit 적용
		const limit = typeof characterLimit === 'number' ? characterLimit : 0;
		if (limit > 0 && nickname.length > limit) {
			nickname = nickname.substring(0, limit);
		}

		return nickname;
	}

	function handleGenerate() {
		const nickname = generateNicknames();
		const params = new URLSearchParams({
			nickname,
			style: styleConcept
		});
		goto(`/result?${params.toString()}`);
	}
</script>

<div class="page-container">
	<section class="hero-section">
		<h1 class="hero-title">Create Your Perfect Nickname</h1>
		<p class="hero-description">
			Generate unique, creative nicknames tailored to your preferences. Choose your style, set your limits, and
			discover the perfect name that represents you.
		</p>

		<div class="generator-card">
			<div class="form-group">
				<label for="character-limit">Character Limit</label>
				<div class="input-wrapper">
					<input
						id="character-limit"
						type="number"
						bind:value={characterLimit}
						min="3"
						max="50"
						class="input-field"
					/>
					<span class="input-icon">✏️</span>
				</div>
				<span class="input-hint">Max length for nicknames (up to 50 characters).</span>
				{#if limitError}
					<span class="error-text">{limitError}</span>
				{/if}
			</div>

			<div class="form-group">
				<label class="form-label" for="style-concept">Style Concept</label>
				<div class="select-wrapper">
					<button
						id="style-concept"
						bind:this={selectTrigger}
						class="select-trigger"
						onclick={toggleSelect}
						aria-label="Style Concept"
						aria-expanded={isOpen}
						type="button"
					>
						<span>{styleConcept || 'Select a style'}</span>
						<ChevronDown size={20} class={isOpen ? 'rotate' : ''} />
					</button>
					{#if isOpen}
						<div
							bind:this={selectMenu}
							class="select-menu"
							role="listbox"
							transition:fade={{ duration: 150 }}
						>
							{#each styleOptions as item}
								<button
									class="select-option"
									onclick={() => selectOption(item)}
									role="option"
									aria-selected={styleConcept === item}
									type="button"
								>
									<div class="check {styleConcept === item ? 'block' : 'hidden'}">
										<Check size={16} />
									</div>
									{item}
								</button>
							{/each}
						</div>
					{/if}
				</div>
				<span class="input-hint">Choose your vibe.</span>
			</div>

			<div class="form-group">
				<label for="include-word">Include Word</label>
				<div class="input-wrapper">
					<input
						id="include-word"
						type="text"
						bind:value={includeInput}
						placeholder="Optional word"
						class="input-field"
						onkeydown={handleIncludeKey}
					/>
					<button
						type="button"
						class="include-add-btn"
						onclick={addIncludeWord}
						aria-label="Add include word"
					>
						+
					</button>
				</div>
				{#if includeWords.length > 0}
					<div class="include-tags">
						{#each includeWords as word}
							<span class="include-tag">{word}</span>
						{/each}
					</div>
				{/if}
				<span class="input-hint">Word to include in nickname (up to 3 words).</span>
				{#if includeError}
					<span class="error-text">{includeError}</span>
				{/if}
			</div>

			<button class="generate-btn" type="button" onclick={handleGenerate} disabled={!canGenerate}>
				<span class="btn-icon">✏️</span>
				Generate Nicknames
			</button>
		</div>
	</section>

	<footer class="footer">
		<div class="social-icons">
			<a href="#" class="social-link" aria-label="Twitter">🐦</a>
			<a href="#" class="social-link" aria-label="Facebook">f</a>
			<a href="#" class="social-link" aria-label="Instagram">📷</a>
			<a href="#" class="social-link" aria-label="Dribbble">⚫</a>
		</div>
		<p class="copyright">
			© 2024 Random Nickname Generator. Made with ❤️ for creative minds.
		</p>
		<div class="footer-links">
			<a href="#" class="footer-link">Privacy Policy</a>
			<a href="#" class="footer-link">Terms of Service</a>
			<a href="#" class="footer-link">Contact</a>
		</div>
	</footer>
</div>


<style>
	.page-container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 3rem 2rem;
	}

	.hero-section {
		text-align: center;
		margin-bottom: 4rem;
	}

	.hero-title {
		font-size: 3rem;
		font-weight: 800;
		margin-bottom: 1rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.hero-description {
		font-size: 1.125rem;
		color: #616161;
		margin-bottom: 2.5rem;
		max-width: 600px;
		margin-left: auto;
		margin-right: auto;
		line-height: 1.6;
	}

	.generator-card {
		background: white;
		border-radius: 1rem;
		padding: 2.5rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
		max-width: 600px;
		margin: 0 auto;
	}

	.form-group {
		margin-bottom: 2rem;
		text-align: left;
	}

	.form-group label {
		display: block;
		font-weight: 600;
		margin-bottom: 0.5rem;
		color: #333;
	}

	.input-wrapper {
		position: relative;
		display: flex;
		align-items: center;
	}

	.input-field {
		width: 100%;
		padding: 0.75rem 2.5rem 0.75rem 1rem;
		border: 2px solid #e0e0e0;
		border-radius: 0.5rem;
		font-size: 1rem;
		transition: border-color 0.2s;
	}

	.input-field:focus {
		outline: none;
		border-color: #667eea;
	}

	.input-icon {
		position: absolute;
		right: 1rem;
		pointer-events: none;
		color: #667eea;
		font-size: 1.125rem;
	}

	.include-add-btn {
		position: absolute;
		right: 0.75rem;
		background: none;
		border: none;
		color: #667eea;
		font-size: 1.25rem;
		cursor: pointer;
		padding: 0;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.include-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-top: 0.5rem;
	}

	.include-tag {
		padding: 0.2rem 0.6rem;
		border-radius: 999px;
		background: #eef2ff;
		color: #4f46e5;
		font-size: 0.8rem;
	}

	.error-text {
		display: block;
		margin-top: 0.35rem;
		font-size: 0.8rem;
		color: #dc2626;
	}

	.select-wrapper {
		position: relative;
		width: 100%;
	}

	.select-trigger {
		width: 100%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.75rem 1rem;
		border: 2px solid #e0e0e0;
		border-radius: 0.5rem;
		font-size: 1rem;
		background-color: white;
		cursor: pointer;
		transition: border-color 0.2s;
		gap: 0.5rem;
		min-height: 44px;
	}

	.select-trigger:hover {
		border-color: #667eea;
	}

	.select-trigger:focus {
		outline: none;
		border-color: #667eea;
	}

	.select-trigger :global(.rotate) {
		transform: rotate(180deg);
		transition: transform 0.2s;
	}

	.select-menu {
		position: absolute;
		z-index: 50;
		width: 100%;
		max-height: 300px;
		display: flex;
		flex-direction: column;
		overflow-y: auto;
		border-radius: 0.5rem;
		background: white;
		padding: 0.25rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
		margin-top: 0.25rem;
		border: 1px solid #e0e0e0;
	}

	.select-option {
		position: relative;
		cursor: pointer;
		border-radius: 0.375rem;
		padding: 0.5rem 2rem 0.5rem 2rem;
		color: #333;
		transition: background-color 0.2s;
		background: none;
		border: none;
		width: 100%;
		text-align: left;
	}

	.select-option:hover {
		background-color: #f3f4f6;
	}

	.select-option[aria-selected="true"] {
		background-color: #e5e7eb;
		color: #667eea;
	}

	.check {
		position: absolute;
		left: 0.5rem;
		top: 50%;
		transform: translateY(-50%);
		z-index: 20;
		color: #667eea;
	}

	.check.hidden {
		display: none;
	}

	.check.block {
		display: block;
	}

	.input-hint {
		display: block;
		margin-top: 0.5rem;
		font-size: 0.875rem;
		color: #888;
	}

	.generate-btn {
		width: 100%;
		padding: 1rem 2rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		border-radius: 0.5rem;
		font-size: 1.125rem;
		font-weight: 600;
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		transition: transform 0.2s, box-shadow 0.2s;
		margin-top: 1rem;
	}

	.generate-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
	}

	.generate-btn:active {
		transform: translateY(0);
	}

	.generate-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
		box-shadow: none;
		transform: none;
	}

	.btn-icon {
		font-size: 1.25rem;
	}

	.footer {
		margin-top: 6rem;
		padding-top: 3rem;
		border-top: 1px solid #e0e0e0;
		text-align: center;
	}

	.social-icons {
		display: flex;
		justify-content: center;
		gap: 1.5rem;
		margin-bottom: 1.5rem;
	}

	.social-link {
		width: 40px;
		height: 40px;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 50%;
		background: #f5f5f5;
		text-decoration: none;
		font-size: 1.25rem;
		color: #333;
		transition: background-color 0.2s, transform 0.2s;
	}

	.social-link:hover {
		background: #e0e0e0;
		transform: translateY(-2px);
	}

	.copyright {
		color: #888;
		margin-bottom: 1.5rem;
		font-size: 0.875rem;
	}

	.footer-links {
		display: flex;
		justify-content: center;
		gap: 2rem;
		flex-wrap: wrap;
	}

	.footer-link {
		color: #667eea;
		text-decoration: none;
		font-size: 0.875rem;
		transition: color 0.2s;
	}

	.footer-link:hover {
		color: #764ba2;
		text-decoration: underline;
	}

	@media (max-width: 640px) {
		.hero-title {
			font-size: 2rem;
		}

		.generator-card {
			padding: 1.5rem;
		}
	}
</style>
