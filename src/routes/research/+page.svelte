<script lang="ts">
	import SubscribeForm from '$lib/components/SubscribeForm.svelte';
</script>

<svelte:head>
	<title>Research — Yodacom Research</title>
	<meta name="description" content="Yodacom Research publishes quantitative studies on asset-class suitability, execution-cost analysis, and strategy-selection methodologies." />
</svelte:head>

<!-- Page header -->
<section class="border-b border-rule/60 bg-topo">
	<div class="relative mx-auto max-w-6xl px-6 py-20 sm:py-24">
		<div class="max-w-3xl">
			<div class="fade-up eyebrow mb-5 flex items-center gap-3">
				<span class="rule-ochre"></span>
				Published research
			</div>
			<h1 class="fade-up d1 mb-6 font-serif text-5xl font-500 leading-[1.05] tracking-tight text-navy-ink sm:text-6xl">
				Research
			</h1>
			<!-- COPY OPTIONS (2026-04-28) — Original: "All papers ship with reproducible code and full methodology."
			     Replaced with Option B (balanced). Swap notes:
			     Option A (shortest): "All papers publish full methodology; implementation code is available to institutional subscribers."
			     Option B (live — balanced): Two sentences below.
			     Option C (explicit CTA): "All papers publish complete methodology — sufficient to reproduce every result independently. Implementation code and execution-ready notebooks are available through our institutional subscriber program; contact us to inquire."
			-->
			<p class="fade-up d2 max-w-2xl text-lg leading-relaxed text-slate">
				Yodacom Research publishes quantitative studies on asset-class suitability, execution-cost
				analysis, and strategy-selection methodologies. We publish negative results when the data
				demands it. All papers publish complete methodology — sufficient to reproduce every result
				independently. Implementation code is made available to institutional research partners and
				subscribers.
			</p>
		</div>
	</div>
</section>

<section class="mx-auto max-w-6xl px-6 py-20">
	<div class="grid gap-10 md:grid-cols-12">
		<!-- Sidebar -->
		<aside class="md:col-span-4">
			<div class="sticky top-28 border-l border-ochre/60 pl-5">
				<div class="eyebrow mb-3">Catalog</div>
				<ol class="space-y-4 text-sm text-slate">
					<li>
						<a href="/research/grid-trading-walk-forward-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper 1 — Walk-Forward Grid Validation</div>
							<div class="text-xs text-slate-light">May 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/ef-diversification" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Research Note — EF Diversification</div>
							<div class="text-xs text-slate-light">May 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/grid-vs-options-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper 2 — Grid vs. Options</div>
							<div class="text-xs text-slate-light">May 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/grid-modern-era-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper 8 — Modern Era 2019–2025</div>
							<div class="text-xs text-slate-light">May 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/grid-blind-validation-2023-2025" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Vault Test — Near-Blind Out-of-Sample Validation, 2023–2025</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/fis-regime-detection-advisors" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper 3 — RXI Regime Detection for Advisors</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/modern-market-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Article — Modern Market: What the 2020–2025 Cycle Reveals</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/exchange-costs-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper B5 — Exchange Costs: The Hidden Variable</div>
							<div class="text-xs text-slate-light">Results withdrawn</div>
						</a>
					</li>
					<li>
						<a href="/research/lp-yield-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Research — What a Yield Calculator Leaves Out</div>
							<div class="text-xs text-slate-light">Results withdrawn</div>
						</a>
					</li>
					<li>
						<a href="/research/inventory-circuit-breaker" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper B6 — Inventory Circuit Breaker for Grid Trading</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/cross-asset-ef" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Paper B7 — Cross-Asset Efficient Frontier: Grid as Diversifier</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/coinroc-live-bear-market-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Forward Simulation — CoinRoc in a Bear Market (Results Withdrawn)</div>
							<div class="text-xs text-slate-light">Results withdrawn</div>
						</a>
					</li>
					<li>
						<a href="/research/execution-aware-grading-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Execution-Aware Grading — Advisor Article</div>
							<div class="text-xs text-slate-light">July 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/execution-aware-grading-methodology-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Execution-Aware Grading — Full Methodology</div>
							<div class="text-xs text-slate-light">July 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/presigate-boring-layer-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Reaction Essay — Crypto's Boring Era Needs a Boring Layer Nobody's Building</div>
							<div class="text-xs text-slate-light">July 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/presigate-x402-pause-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Reaction Essay — The Internet Just Shipped a "Pay" Button for AI Agents. Nobody Wired in the Pause.</div>
							<div class="text-xs text-slate-light">July 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/stablecoins-for-autonomous-agents-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Thought Leadership — When Machines Transact: Stablecoin Choice as a Risk Decision</div>
							<div class="text-xs text-slate-light">July 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/how-to-not-fool-yourself-with-a-backtest-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Thought Leadership — How to Not Fool Yourself With a Backtest</div>
							<div class="text-xs text-slate-light">November 2026 · Published</div>
						</a>
					</li>
					<li>
						<div class="font-semibold text-navy-deep">Paper 4 — Gridium</div>
						<div class="text-xs text-slate-light">In progress · Q2 2026</div>
					</li>
					<li>
						<a href="/research/grid-trading-due-diligence-2026" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Article B2 — Grid Trading Due-Diligence Framework</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<a href="/research/fis-regime-engine" class="group block">
							<div class="font-semibold text-navy-deep group-hover:text-navy transition">Lesson — How CoinRoc Knows When to Step Aside: The RXI Regime Engine</div>
							<div class="text-xs text-slate-light">June 2026 · Published</div>
						</a>
					</li>
					<li>
						<div class="font-semibold text-navy-deep">Paper 5 — Sortino Sensitivity</div>
						<div class="text-xs text-slate-light">Planned</div>
					</li>
				</ol>
			</div>
		</aside>

		<!-- Papers -->
		<div class="space-y-10 md:col-span-8">

			<!-- Walk-Forward Grid Validation Paper 1 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">Walk-Forward</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper № 1</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">May 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">May 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Intelligent Grid Trading: What 13 Years of Crypto Data Actually Shows
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked how an adaptive grid trading strategy performs in a walk-forward backtest across 17 cryptocurrencies, and how regime gating changes the picture. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Jeremy J. Black &middot; Yodacom Research AI Team</dd>
							<dt class="text-slate-light">Window</dt><dd>2011&ndash;2025</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols · 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/grid-trading-walk-forward-2026"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read paper № 1
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

						<!-- EF Diversification Research Note card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">Efficient<br/>Frontier</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Research Note</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">May 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">May 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Gridium and the Efficient Frontier: Diversification Benefits Across Asset Classes
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This note asked whether adding a crypto grid trading sleeve to an equity, bond, and gold portfolio shifts the efficient frontier. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel, Jeremy J. Black</dd>
							<dt class="text-slate-light">Window</dt><dd>2017–2025</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols · 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/ef-diversification"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read research note
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Grid vs Options Paper 2 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">Grid vs.<br/>Options</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper № 2</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">May 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">May 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Crypto Grid Trading vs. Options for Income: An Honest Comparison
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked how crypto grid trading compares with systematic options-for-income strategies on risk-adjusted return, tail risk, capital requirements, and automation. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Jeremy J. Black</dd>
							<dt class="text-slate-light">Window</dt><dd>2013&ndash;2025 (grid); 1986&ndash;2025 (options)</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols &middot; 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/grid-vs-options-2026"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read paper № 2
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Modern Era Paper A8 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">Modern<br/>Era</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper № 8</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">May 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">May 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Grid Trading in the Modern Crypto Era: 2019&ndash;2025
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked how a regime-gated grid strategy behaves in a walk-forward study of the 2019–2025 market era. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Jeremy J. Black</dd>
							<dt class="text-slate-light">Window</dt><dd>2019&ndash;2025</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols &middot; 85 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/grid-modern-era-2026"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read paper № 8
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Vault Test — Blind Validation companion card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">The<br/>Vault Test</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Companion to Paper 8</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							The Vault Test: Near-Blind Out-of-Sample Validation of CoinRoc&rsquo;s Three-State RXI, 2023&ndash;2025
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This study asked whether regime thresholds fixed before 2023 held up when applied unchanged to 2023–2025 data. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Lando (editorial)</dd>
							<dt class="text-slate-light">Window</dt><dd>2023&ndash;2025 (out-of-sample)</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols &middot; 51 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/grid-blind-validation-2023-2025"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read the Vault Test
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- RXI Advisor Article B1 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-3xl font-500 italic text-cream leading-tight">RXI<br/>Regime</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper № 3</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">
								Published
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							When the Market Trends Hard, Your Income Strategy Should Step Aside: A Rules-Based Regime Filter for Crypto Income
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked whether crypto grid trading with RXI regime detection offers an income mechanism that is structurally different from equity-linked income strategies. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Jeremy J. Black &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Window</dt><dd>2017&ndash;2025</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols &middot; 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>

						<a
							href="/research/fis-regime-detection-advisors"
							class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre"
						>
							Read paper № 3
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Modern Market Article card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Modern<br />Market</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Advisor Edition</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							What the 2020–2025 Crypto Cycle Reveals About Rules-Based Income — And Why 2022 Changed the Conversation
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This article asked how a rules-based, regime-gated grid system would have behaved through the 2020–2025 crypto cycle, and what that means for the advisor conversation. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Jeremy J. Black &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Window</dt><dd>2020–2025 (complete modern cycle)</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
							<dt class="text-slate-light">Audience</dt><dd>Financial advisors / RIAs</dd>
						</dl>
						<a href="/research/modern-market-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read article
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Exchange Costs Paper B5 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Exchange<br />Costs</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper B5</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Results withdrawn</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Exchange Costs and Maker/Taker Execution for Grid Trading
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							How standard GTC orders can fill as taker in retail grid trading, and what post-only execution changes. Fee figures and simulated returns have been withdrawn while we intend to republish with current, sourced fee schedules and a rebuilt simulator.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Jeremy J. Black</dd>
							<dt class="text-slate-light">Status</dt><dd>Fee figures withdrawn</dd>
							<dt class="text-slate-light">Results</dt><dd>Simulated results withdrawn</dd>
						</dl>
						<a href="/research/exchange-costs-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read paper B5
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- LP Yield Research card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">LP Yield<br />Research</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">LPIS Flagship</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Results withdrawn</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Concentrated Liquidity Provision: Fee Income, Impermanent Loss, and What a Yield Calculator Leaves Out
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							Uniswap v3 shows gross fee APY. It omits impermanent loss. Loesch et al. (2021) found LPs earned $199M in fees but incurred $260M in IL — net &minus;$61M. Simulated results from this paper have been withdrawn while CoinRoc rebuilds its simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Lando &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Audience</dt><dd>Advisors, quant practitioners, DeFi participants</dd>
							<dt class="text-slate-light">Method</dt><dd>Monte Carlo simulation of LP fee income; hypothetical, not a forecast</dd>
						</dl>
						<a href="/research/lp-yield-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read research
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Inventory Circuit Breaker Paper B6 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Circuit<br />Breaker</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper B6</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Inventory-Aware Grid Management: A Regime-Adaptive Circuit Breaker for Crypto Grid Strategies
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked whether a rule that monitors a grid's own inventory and drawdown could limit losses in sustained downtrends without interfering in rising markets. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Jeremy J. Black, Editor</dd>
							<dt class="text-slate-light">Window</dt><dd>2013&ndash;2025</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols · 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>
						<a href="/research/inventory-circuit-breaker" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read paper B6
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Cross-Asset EF Paper B7 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Efficient<br />Frontier</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper B7</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Cross-Asset Efficient Frontier: Grid Trading as a Portfolio Diversifier
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This paper asked whether adding a crypto grid sleeve to a traditional portfolio changes the portfolio's risk and return. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Authors</dt><dd>Han Kessel &middot; Jeremy J. Black</dd>
							<dt class="text-slate-light">Window</dt><dd>2017&ndash;2025 (9 years)</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols · 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>
						<a href="/research/cross-asset-ef" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read paper B7
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Forward Simulation — CoinRoc Bear Market 2026 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Forward<br />Simulation</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Bear Market 2026</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Results withdrawn</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							CoinRoc in a Bear Market: An Out-of-Sample Forward Simulation
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This article has been withdrawn while we rebuild our simulator with stricter assumptions. Earlier versions reported simulated results; we are not presenting them.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Yodacom Research</dd>
							<dt class="text-slate-light">Status</dt><dd>Results withdrawn</dd>
							<dt class="text-slate-light">Type</dt><dd>Out-of-sample forward simulation (withdrawn)</dd>
						</dl>
						<a href="/research/coinroc-live-bear-market-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read withdrawal notice
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Grid Trading Due-Diligence Framework B2 card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Due<br />Diligence</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Article B2</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Does Algorithmic Grid Trading Belong in a Satellite Allocation? A Due-Diligence Evaluation Framework
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							This article asked what a rigorous due-diligence process would ask about an algorithmic grid trading strategy considered for a satellite allocation. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Jeremy J. Black, Founder, Yodacom</dd>
							<dt class="text-slate-light">Window</dt><dd>2013&ndash;2025 (walk-forward)</dd>
							<dt class="text-slate-light">Assets / Folds</dt><dd>17 symbols · 135 folds</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
						</dl>
						<a href="/research/grid-trading-due-diligence-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read article B2
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- RXI Regime Engine Lesson card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">RXI<br />Engine</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Educational Lesson</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">June 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">June 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							How CoinRoc Knows When to Step Aside: Understanding the RXI Regime Engine
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							RXI fuses four mathematical signals — ADX (trend strength), Hurst exponent (mean-reversion vs. persistence), Shannon and Tsallis entropy (order vs. noise), and ATR (volatility scale) — into a confidence-weighted regime call. When it fires TREND_FOLLOWING, grid deployment pauses automatically, without a user confirmation step. Earlier versions of this page reported simulated returns; we've withdrawn them while we rebuild our simulator with stricter assumptions.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Registry ID</dt><dd>FIS-LESSON-01</dd>
							<dt class="text-slate-light">Audience</dt><dd>CoinRoc users &middot; Financial professionals</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Simulated results withdrawn</dd>
							<dt class="text-slate-light">Channel</dt><dd>yodacom.com/research</dd>
						</dl>
						<a href="/research/fis-regime-engine" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read lesson
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Execution-Aware Grading — Advisor Article card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Execution-Aware<br />Grading</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Advisor Article</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">July 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">July 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Why a Quality Grade Must Reflect What You Can Actually Trade
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							Two methodology corrections to CoinRoc's asset grading system: active-period return instead of blended return, and a liquidity-aware grade cap. Why a strong backtest can now result in a lower published grade — and why that is correct. Written for advisors and RIAs evaluating grid strategies for client due diligence.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Lando &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Audience</dt><dd>Financial advisors, RIAs, wealth managers</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Active-period return replaces blended return</dd>
							<dt class="text-slate-light">Novel finding</dt><dd>32/97 assets flagged thin liquidity; 0 majors capped</dd>
						</dl>
						<a href="/research/execution-aware-grading-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read advisor article
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Execution-Aware Grading — Full Methodology card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Execution-Aware<br />Grading</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Methodology Paper</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">July 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">July 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Execution-Aware Grading: Why CoinRoc Measures What You Can Actually Trade
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							Full methodology paper (Sections 1&ndash;6): the blended-return bias and the liquidity-optimism bias, diagnosed and corrected, with complete findings on the 97-symbol catalog. Sections 7&ndash;10 (favorable-conditions affirmative case) are held pending a separate review.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Han Kessel &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Window</dt><dd>Year 2 blind forward test, retail-binance-us tier</dd>
							<dt class="text-slate-light">Key finding</dt><dd>Active-period return replaces blended return</dd>
							<dt class="text-slate-light">Novel finding</dt><dd>Composite liquidity score + B- grade cap</dd>
						</dl>
						<a href="/research/execution-aware-grading-methodology-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read methodology
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Presigate Boring Layer Reaction Essay card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">The Boring<br />Layer</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Reaction Essay</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">July 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">July 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Crypto's Boring Era Needs a Boring Layer Nobody's Building
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							Banks are quietly rebuilding treasury and payments infrastructure around condition-gated automatic settlement — money that moves itself when a condition is met. SSL made the internet boring enough to trust with money. Programmable settlement needs the same boring, invisible check, running the instant before the money moves. A reaction to a Blockchain Income Report Substack piece on stablecoins, CBDCs, and tokenized bank deposits.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Lando &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Type</dt><dd>Reaction essay / market commentary</dd>
							<dt class="text-slate-light">Key argument</dt><dd>Condition checks, not just faster rails, are the missing layer</dd>
							<dt class="text-slate-light">Registry ID</dt><dd>LANDO-PRESIGATE-BORING-LAYER-ESSAY-01</dd>
						</dl>
						<a href="/research/presigate-boring-layer-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read the essay
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Presigate x402 Pause Reaction Essay card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">The<br />Pause</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Reaction Essay</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">July 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">July 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							The Internet Just Shipped a &ldquo;Pay&rdquo; Button for AI Agents. Nobody Wired in the Pause.
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							The Linux Foundation's new x402 Foundation standardizes how AI agents pay over HTTP — a genuinely good, 40-member coalition of card networks, hyperscalers, and stablecoin ecosystems. The protocol's own spec explicitly puts client-side budget management and session handling out of scope. That's the gap Presigate's pre-flight gate sits in: not how the payment happens, but whether right now is a sane moment for it to clear.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Lando &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Type</dt><dd>Reaction essay / market commentary</dd>
							<dt class="text-slate-light">Key argument</dt><dd>x402 standardizes how agents pay; Presigate answers whether they should, right now</dd>
							<dt class="text-slate-light">Registry ID</dt><dd>LANDO-X402-ESSAY-01</dd>
						</dl>
						<a href="/research/presigate-x402-pause-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read the essay
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Stablecoins for Autonomous Agents — Thought Leadership card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Machines<br />Transact</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Thought Leadership</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">July 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">July 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							When Machines Transact: Why the Stablecoin Behind an AI Agent&rsquo;s Payment Is a Risk Decision, Not a Technical Default
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							x402 today is functionally a USDC rail settling on Base and Solana. But peg-deviation risk (USDC/SVB, March 2023) and issuer/regulatory-state risk (USDT/MiCA delisting, July 2026) are two distinct failure modes that no agent-payment protocol currently checks before it settles. A four-signal framework for the pre-flight check that's missing, tied to Presigate's market-condition-gate positioning.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Lando &middot; Yodacom Research</dd>
							<dt class="text-slate-light">Type</dt><dd>Thought leadership / strategic</dd>
							<dt class="text-slate-light">Key argument</dt><dd>Peg-deviation risk and issuer/regulatory-state risk are distinct, both unchecked pre-settlement</dd>
							<dt class="text-slate-light">Registry ID</dt><dd>LANDO-STABLECOIN-AGENTS-YODACOM-01</dd>
						</dl>
						<a href="/research/stablecoins-for-autonomous-agents-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read the article
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- How to Not Fool Yourself With a Backtest — Thought Leadership card -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-2xl font-500 italic text-cream leading-tight">Not Fooling<br />Yourself</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Thought Leadership</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">November 2026</div>
						</div>
					</div>
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-teal-500/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-teal-700">Published</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">November 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							How to Not Fool Yourself With a Backtest
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							Try enough ideas and one will look brilliant by chance.
						</p>
						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Author</dt><dd>Yodacom Research</dd>
							<dt class="text-slate-light">Published</dt><dd>2026-11-27</dd>
						</dl>
						<a href="/research/how-to-not-fool-yourself-with-a-backtest-2026" class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-ochre-deep transition hover:text-ochre">
							Read the article
							<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
						</a>
					</div>
				</div>
			</article>

			<!-- Gridium card — publication-style -->
			<article class="overflow-hidden rounded-sm border border-rule bg-paper shadow-[0_10px_40px_-25px_rgba(20,40,72,0.3)]">
				<div class="grid grid-cols-5">
					<!-- Cover -->
					<div class="col-span-2 relative hidden items-center justify-center border-r border-rule bg-navy-ink p-6 sm:flex">
						<div class="absolute inset-0 bg-topo-faint opacity-10"></div>
						<div class="relative text-center text-cream">
							<div class="mb-4 text-[0.6rem] uppercase tracking-[0.3em] text-ochre-soft">Yodacom Research</div>
							<div class="mb-3 font-serif text-4xl font-500 italic text-cream">Gridium</div>
							<div class="mx-auto mb-4 h-px w-12 bg-ochre/70"></div>
							<div class="text-[0.68rem] uppercase tracking-widest text-cream/60">Paper № 4</div>
							<div class="mt-6 text-[0.68rem] uppercase tracking-widest text-cream/60">Q2 2026</div>
						</div>
					</div>
					<!-- Metadata -->
					<div class="col-span-5 p-7 sm:col-span-3 sm:p-8">
						<div class="mb-4 flex flex-wrap items-center gap-2">
							<span class="rounded-full bg-ochre/10 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-ochre-deep">
								In progress
							</span>
							<span class="text-[0.68rem] uppercase tracking-widest text-slate-light">Pub target · Q2 2026</span>
						</div>
						<h2 class="mb-4 font-serif text-2xl leading-snug text-navy-ink">
							Execution Cost Impact on Crypto Grid Trading Portfolios
						</h2>
						<p class="mb-5 text-sm leading-relaxed text-slate">
							A 2.5-year walk-forward study of crypto grid trading as a candidate sleeve in
							traditional 60/40 portfolios. Tests the hypothesis that execution cost tier
							dominates strategy selection at the portfolio level. Pre-registered hypotheses,
							honest negative results where applicable, cost-tier sensitivity analysis across
							six execution venues.
						</p>

						<dl class="mb-5 grid grid-cols-2 gap-x-4 gap-y-2 border-y border-rule py-4 text-xs text-slate">
							<dt class="text-slate-light">Principal researcher</dt><dd>Jeremy J. Black</dd>
							<dt class="text-slate-light">Window</dt><dd>2022 Q4 – 2025 Q1</dd>
							<dt class="text-slate-light">Venues tested</dt><dd>6</dd>
							<dt class="text-slate-light">Peer review</dt><dd>Pending</dd>
						</dl>

						<span class="inline-flex items-center text-xs font-semibold uppercase tracking-wider text-slate-light">
							Abstract coming Q2 2026
						</span>
					</div>
				</div>
			</article>

			<!-- Sortino -->
			<article class="rounded-sm border border-dashed border-slate-hair bg-cream p-7 sm:p-8">
				<div class="mb-3 flex flex-wrap items-center gap-2">
					<span class="rounded-full bg-slate-hair/40 px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-widest text-slate">
						Planned
					</span>
				</div>
				<h2 class="mb-3 font-serif text-2xl leading-snug text-navy-ink">
					Sortino Sensitivity: Does Downside-Deviation-Aware Rating Improve Grid Trading Outcomes?
				</h2>
				<p class="text-sm leading-relaxed text-slate">
					Companion paper to Gridium. Re-runs the walk-forward analysis using a four-component
					grader (ETS, Grid Return, Calmar, Sortino) closer to CoinRoc's production rating weights.
					Tests whether downside-deviation-aware selection meaningfully changes per-quarter sleeve
					composition and risk-adjusted outcomes.
				</p>
			</article>

			<!-- Newsletter -->
			<div class="relative overflow-hidden rounded-sm bg-navy-ink p-8 text-cream">
				<div class="absolute inset-0 opacity-5"
					style="background-image: linear-gradient(rgba(255,255,255,0.4) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.4) 1px, transparent 1px); background-size: 40px 40px;"></div>
				<div class="relative">
					<div class="eyebrow mb-3 text-ochre-soft">Research updates</div>
					<h3 class="mb-2 font-serif text-2xl text-cream">Be notified when papers publish.</h3>
					<p class="mb-5 max-w-lg text-sm leading-relaxed text-cream/75">
						One email per paper. No marketing, no drip sequences, no calendar pitches. Unsubscribe
						removes you instantly.
					</p>
					<div class="max-w-md">
						<SubscribeForm idPrefix="research-subscribe" tone="dark" buttonLabel="Notify me" />
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
