<svelte:head>
	<title>How to Not Fool Yourself With a Backtest | Yodacom Research</title>
	<meta name="description" content="Try enough ideas and one will look brilliant by chance." />
	<meta property="og:title" content="How to Not Fool Yourself With a Backtest | Yodacom Research" />
	<meta property="og:description" content="Try enough ideas and one will look brilliant by chance." />
	<meta property="og:image" content="https://yodacom.com/research/how-to-not-fool-yourself-with-a-backtest-2026/cover.png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:image" content="https://yodacom.com/research/how-to-not-fool-yourself-with-a-backtest-2026/cover.png" />
</svelte:head>

<!-- Article header -->
<section class="border-b border-rule/60 bg-topo">
	<div class="relative mx-auto max-w-3xl px-6 pb-8 pt-8 sm:pt-12">
		<!-- Back link -->
		<a
			href="/research"
			class="mb-8 inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-slate-light transition hover:text-navy-deep"
		>
			<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M13 8H3M7 12l-4-4 4-4"/></svg>
			Back to Research
		</a>
		<div class="fade-up eyebrow mb-5 flex items-center gap-3">
			<span class="rule-ochre"></span>
			Yodacom Research &middot; Thought Leadership &middot; November 2026
		</div>
		<h1 class="fade-up d1 mb-6 font-serif text-4xl font-500 leading-[1.08] tracking-tight text-navy-ink sm:text-5xl">
			How to Not Fool Yourself With a Backtest
		</h1>
		<p class="fade-up d3 mb-1 text-base italic leading-relaxed text-slate">
			By Yodacom Research
		</p>
		<p class="fade-up d3 mb-8 text-sm text-slate/70">
			Published: 2026-11-27
		</p>
		<div class="not-prose">
			<img src="/research/how-to-not-fool-yourself-with-a-backtest-2026/hero.png" width="1600" height="900" alt="Many faint lines spreading from one starting point. One line is highlighted and circled, labelled 'the one you show'. The rest are labelled 'the ones you ran'." class="h-auto w-full rounded border border-rule" />
		</div>
	</div>
</section>

<!-- Article body -->
<article class="mx-auto max-w-3xl px-6 pb-16 pt-10">

	<section class="mb-14">
		<p class="mb-5 text-base leading-relaxed text-slate">
			Flip a coin ten times. You might get seven heads. Now take a hundred coins and flip each one ten times. One of them will probably land heads nine times. Nobody would call that coin special. It was luck.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			Testing trading ideas on old prices works the same way. Try enough ideas and one will look brilliant by chance. That trap catches smart people all the time.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			A test that replays an idea on past data is called a <strong>backtest</strong>. It asks, "What would have happened if I had used this idea back then?" It is useful. It is also easy to bend. You can try many ideas, keep the winner and forget the rest. You can change the rules after you see the score. You can fool yourself without lying to anyone.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We recently ran a test where we tried hard not to do that. We did not find a winner. What we found was more useful: what an honest test looks like when it says "not shown."
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">The game we borrowed</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			Some pool games use a "call your shot" rule. Before you shoot, you name the ball and the pocket. If a different ball drops by luck, it does not count. The rule is simple, and it takes luck out of the score.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We tried to run our research like a call-your-shot game. Researchers have a name for this: <strong>pre-registration</strong>. It means writing down the rule, and what a result will mean, before you see the data. In other words, calling the shot.
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">What we tested</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			The idea is called <strong>volatility targeting</strong>. Volatility means how jumpy prices are. The idea says: when the market gets jumpy, hold less. When it calms down, hold more. Would that make the bad days less bad?
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We tested five versions of the idea on nine cryptocurrencies. We used one stretch of history: about 1,065 days, from 14 November 2023 to 14 October 2026. Each version was compared with a plain rule that holds a steady amount at the same average level. That way the idea cannot win just by owning less.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			Our yardstick was "the worst 5% of days." Line up every day from worst to best. Take the worst 5%, which is roughly the worst 50 days. Average those losses. A milder average means the worst days hurt less. This measures bad days. It does not measure profit.
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">Four habits that kept us honest</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<strong>1. We called the shot first.</strong> Before running anything, we wrote down what would count as a pass. The idea had to make the worst days milder at two different fee levels. The gap had to be bigger than random noise. It had to hold in both halves of the history, and with any one coin removed. We also wrote down what a pass would mean, and what it would not. That file is dated 26 November. The test ran the next day.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<em>What it caught:</em> in all five versions, the first half of the history looked better and the second half looked worse. Someone who wanted a good story could have pointed at the first half. The rule did not allow it.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<strong>2. We counted every try.</strong> Each attempt went into a log where every line is locked to the line before it, so nothing can be quietly deleted. We had approved up to 30 tries. We have used 11, five of them in this test. The more tries you count, the higher the bar gets, because more tries means more chances for luck.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<em>What it caught:</em> the temptation to report only the version that looked best. All five versions are reported here.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<strong>3. We tested our own test.</strong> We built a made-up market on a computer, one where we knew for certain that two of the versions gave no benefit. Then we checked how often our rule would wrongly pass them. A wrong pass is called a <strong>false positive</strong>: the test says "this works" when it does not.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We had designed the rule to make that mistake 0.7% of the time. In the made-up market, it made that mistake about 7% of the time for the two no-benefit versions, with a likely range of 5.9% to 8.6%. Counting all five versions, it was 12.6% to 14.2%. (Three of the five had a small real benefit in that market, so treat this as an upper figure.) The 7% is about ten times worse than we designed. This was one made-up market, with sudden crashes more frequent than crypto's recent record.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<em>What it caught:</em> a weakness in our own rule, found before we looked at the real result.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			<strong>4. A second checker redid the math.</strong> A separate checker recomputed every number from the raw daily returns, using independent code. The biggest difference from our numbers was about 0.000000000000001, which is rounding. The checker also told us what this did not prove. Both checks used the same price-simulation engine. A bug in that engine would fool both checks.
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">The result, stated flatly</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			All five versions came back <strong>"not promoted."</strong> Under the meaning we wrote in advance, that means: <em>not shown in this one history.</em> It does not mean "proven useless." It does not mean "it works." It means this test, on this history, could not show a benefit.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			Why is that a useful answer? Because of what we measured about our own power. In made-up markets without sudden crashes, a real benefit of about 2% milder worst days was missed about half the time. A benefit of about 5% was missed about one time in ten. So a "not shown" from a small test is a weak statement. It is honest about being weak.
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">What surprised us</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We expected our test to be a little leaky. We did not expect it to be ten times leakier than designed. The reason is simple once you see it. Our method re-uses the crashes that happened in the history. It cannot invent a crash that never happened. So a lucky history with few crashes can make an idea look better than it is.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We tried a fix. It helped, but not enough to meet the limit we had set. So we did not quietly change the rule after seeing the score. We kept the rule and wrote the weakness into the verdict. Every result now prints with that warning attached. We do not know the false-pass rate on real crypto history. One made-up market gives one data point.
		</p>

	</section>

	<section class="mb-14">
		<h2 class="mb-6 font-serif text-2xl leading-snug text-navy-ink">This goes beyond trading</h2>

		<p class="mb-5 text-base leading-relaxed text-slate">
			A trading idea is just one kind of automated decision. Any AI or automated system that acts on data faces the same trap. Test enough versions, and one will look good by luck. The fix is the same too. Fix the check before you know the answer. Count your tries. Test the test. Get a second route to the same number.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			If you are using an AI tool to decide something that matters, ask one question: "Was the pass mark set before or after the result?"
		</p>

	</section>

	<!-- Disclaimer -->
	<section class="mb-14 rounded-sm border border-rule bg-paper p-6 text-sm leading-relaxed text-slate">
		<p>
			<em>This is research, not investment advice. It describes one test of one idea on one past period. Past results do not predict future ones. Nothing here says that any trading approach makes money or loses money.</em>
		</p>
	</section>

	<!-- Closing -->
	<section class="mb-14">

		<p class="mb-5 text-base leading-relaxed text-slate">
			<strong>Where this goes.</strong> We are building Presigate, a pre-flight check for software that acts on its own. Before the software does something important, it asks whether now is a sound moment. It gets one of three answers: go, wait, or ask a person. The testing method in this post is separate research on trading ideas. It is not proof that Presigate works. It is the standard we want any check to meet: fix the rule first, count every try, say where it falls short. If you build software that acts on its own, tell us when yours should pause.
		</p>

		<p class="mb-5 text-base leading-relaxed text-slate">
			We are exploring a talk or workshop on practical AI: how not to fool yourself. No finance background needed. The core is four habits: write the rule before the result, count every try, test your own test, and get a second route to the same number. If you run a class, club or meetup where this would be useful, tell us what you would want covered. Nothing is scheduled yet.
		</p>

	</section>

	<!-- Footer attribution -->
	<div class="border-t border-rule pt-8 text-xs text-slate-light">
		<p class="mb-1">Yodacom Research &mdash; yodacom.com/research</p>
	</div>

</article>
