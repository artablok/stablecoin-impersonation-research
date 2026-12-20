# When a Token Looks Like USDC but Isn’t: Cross-Platform Blind Spots in Crypto Security

*Controlled Solana research by Arta Security Lab shows why a logo, a ticker and a green security check cannot be treated as proof of a token’s identity.*

A wallet can show a familiar dollar-stablecoin logo. An explorer can display a familiar ticker. A security panel can show ten or more green checks. And another platform can label the same token a scam.

These are not hypothetical edge cases. They are observations from controlled research conducted by Arta Security Lab on Solana, supplemented by independently observed reference tokens.

Our work focused on a simple but dangerous question: **what does a user actually see when different platforms evaluate the same token’s identity?**

The answer is that “token identity” is not one signal. It is a chain of separate decisions: on-chain address, metadata fields, Unicode rendering, icon ingestion, caching, brand matching, market data and reputation scoring. When those layers disagree, a user can be given a familiar-looking asset with contradictory safety messages.

This public article is the non-operational summary. It intentionally omits mint addresses, transaction hashes, exact character combinations, metadata identifiers, deployment parameters and scripts. Detailed evidence is available privately to affected vendors, brand-protection teams and verified security researchers.

> **Important:** This research is not affiliated with or endorsed by Circle, Tether, Solana Foundation, Trust Wallet, Solscan, Blockaid, MetaMask or CoinMarketCap. All statuses below are time-bound observations, not claims about vendor intentions or internal source code. Reputation systems change continuously.

## 1. The core problem: a logo and ticker are metadata, not identity

On a token network such as Solana, the durable identifier of an asset is its mint address. A name, symbol and image are descriptive fields. A symbol such as “USDC” — or something visually rendered to look like it — is not proof that the token was issued by Circle.

This distinction becomes harder for humans to apply when several characters belong to different writing systems but look nearly identical to Latin letters. These characters are commonly called **Unicode homoglyphs** or **confusables**.

A user rarely compares Unicode code points. A user compares shapes. A wallet interface also has to decide how to render, normalize and label those shapes. If that decision is inconsistent, the screen can normalize a lookalike string back into the familiar brand ticker.

Our research therefore separates four questions that should never be merged into one:

1. **What is the mint address?**
2. **What metadata strings were supplied by the token creator?**
3. **What characters does the user’s screen appear to show?**
4. **What security or reputation verdict is attached to that specific mint address?**

A positive answer to the last question does not guarantee that the first three describe an official issuer’s asset.

## 2. Finding one: brand icons can appear on wallet infrastructure before trust is established

In several controlled tests, a brand-conflicting icon became available from Trust Wallet’s own asset-delivery infrastructure within roughly **three to four seconds** of token creation.

These observations included direct token deployments that did not rely on the launchpad pathway suggested by a generic origin label, and they did not require a pull request to an official asset-listing repository.

This does **not** mean the asset was verified by the wallet. It demonstrates a narrower and important technical fact: **automated icon acquisition is not the same process as asset verification**.

In some tests, cached icons remained available after the token had been flagged malicious or banned. In our latest controlled test, by contrast, the wallet’s conventional CDN logo path returned HTTP 404 at the time of checking, even though the API still contained an icon URL referencing external cached content.

That difference matters. It shows that icon behavior is not uniform across cases or across time. Users cannot infer trust from the presence of an icon, and researchers should not infer a single universal icon policy from one screenshot.

### What wallet teams can improve

- Keep brand-protected icons from being served as ordinary “trusted-looking” assets before reputation clearance.
- When a token is flagged for deception, invalidate the logo across the API, CDN and client caches — not only in one component.
- Visually label unverified or impersonating icons instead of presenting them in the same style as official issuer assets.
- Distinguish “logo cached” from “asset verified” in internal and public API semantics.

## 3. Finding two: security verdicts are asynchronous, and early screenshots can be misleading

Trust Wallet’s automated anti-fraud status did not change at a single fixed moment across our samples.

Across controlled tests, we observed transitions from an initially unflagged state to `malicious` and `banned: true` ranging from approximately **2 minutes 40 seconds to more than 10 minutes**. In the latest controlled test, the API showed this state at approximately **3.4 minutes** after creation.

That latest test had **zero swaps** in the pool at the time of the observations and no trading-bot activity. The token’s display name did not reproduce the usual brand name, yet the wallet’s application risk panel moved from one red item to two. One of the red messages stated that the token had been flagged as malicious; the other described it as fake and potentially deceptive.

At the same time, the contract-focused section still contained numerous green checks. This is not necessarily a software contradiction. Mint authority, freeze authority, transferability and rug-pull checks answer different questions from brand impersonation.

However, it is a **presentation problem**. A user can reasonably read “not high risk” and “not considered a fake token” next to a red malicious-token warning and conclude that the scanner is broken.

There was also a counterexample in the opposite direction: an independently observed long-lived token with brand-conflicting lookalike metadata remained marked `clean` in our observations for **more than 14 days**. Its market and liquidity characteristics were very different from those of actively traded samples.

The defensible conclusion is not “Trust Wallet bans every lookalike within X minutes.” It is this:

> **The observed verdict is dynamic and depends on more than the presence of one Unicode string. A single clean check is only a snapshot, not a permanent safety guarantee.**

## 4. Finding three: wallet display normalization can hide the very evidence users need

In several interfaces and metadata views, brand-conflicting strings can be displayed in a way that looks like the familiar brand ticker. Some wallet views showed a familiar token symbol rather than preserving a visible marker that the underlying bytes were different.

Generic risk counters such as “1 risk” or “2 risks” do not explain the underlying brand-confusion issue as clearly as an explicit label. A user comparing assets quickly may see a familiar icon and familiar ticker first, and warnings later.

We also observed an API category label associated with launchpads on assets that had been created through a direct pool path rather than the named launchpad flow. Researchers should therefore avoid treating origin-category strings as authoritative proof of how a token was deployed.

### What we recommend

- Preserve a visible “lookalike symbol” warning whenever a ticker matches a protected brand only after normalization.
- Put **“LOOKALIKE / NOT OFFICIAL USDC”** — or the equivalent brand-specific wording — in the primary display area, not only inside an expandable risk panel.
- Show the full mint address with an easy way to compare it against the issuer’s official address.
- Label the source of each warning: contract behavior, brand similarity, creator history, liquidity or market manipulation.
- Avoid category labels that appear to make a factual claim about deployment origin when they are only broad bucket classifications.

## 5. Finding four: Solscan’s reputation label changes what the explorer shows — and a grey icon is not a ban

Solscan publicly documents several token reputation categories. Its behavior for a `scam` or `spam` reputation is especially important: instead of displaying the token’s metadata name and symbol normally, the interface can show **“SPL Token”**, a default icon and a red warning.

In our sample set, tokens with brand-imitating display names received this treatment. A token can therefore have metadata visible in technical fields while its main page presents a generic placeholder. That placeholder should not be misread as the token’s original on-chain name.

We also observed tokens that displayed their name and symbol without the `scam` reputation and without a red warning at the time of checking. They showed Solscan’s standard grey icon. According to Solscan’s documented reputation model, an icon is not displayed for every category; therefore, **a grey default icon alone is neither proof of malice nor proof of legitimacy**.

Our observations suggest that, within the sample set examined, Solscan’s scam classification correlated more strongly with brand-imitating **display names** than with the mere presence of a non-Latin character in a symbol. This is an empirical observation from a limited sample, not proof that any particular symbol or naming pattern is permanently whitelisted.

This is where snapshot discipline matters: Solscan’s reputation can change, and its display rules are category-dependent.

### What explorer teams can improve

- Evaluate display name, symbol and logo together for brand confusion.
- Use confusable normalization and cross-script comparison, not only literal string matching.
- Explain the reputation state in plain language: “metadata hidden due to scam reputation” is clearer than presenting a generic token as though that were its real name.
- Keep icon-display rules from being interpreted by users as verification badges.

## 6. Finding five: CoinMarketCap can show brand-like presentation with a neutral security status

On CoinMarketCap’s DexScan pages, we observed token pages that prominently displayed a familiar dollar-stablecoin symbol and blue brand-like logo, with the token’s other metadata shown below. A notice explained that the token was not verified and that logos or social links came from third-party sources.

At the time of our checks on the latest controlled sample, the Security Scan section showed **Unknown**, with no red security items. Other checks — such as minting, blacklisting, rug-pull and fake-token fields — could also appear as `Unknown`.

In other samples, CoinMarketCap’s security results varied substantially. Some pages showed `safe` or a `Normal` overall result despite lookalike metadata, while separate fields or external risk vendors produced `High Risk` outcomes. We also observed `Fake Token: No` on a Unicode lookalike in a documented snapshot.

The key distinction is that **contract-risk checks, market-risk checks and brand-authenticity checks are not interchangeable**. A neutral result does not certify that an icon belongs to the asset. A `Low Liquidity` or `Newly Created Token` caution is also different from a conclusion about brand impersonation.

Because this research examines CoinMarketCap among other platforms, we are making the same point about our own presentation: an unverified notice is useful and should remain prominent. The problem is when it competes visually with a large familiar ticker and logo rather than anchoring the entire page’s interpretation.

## 7. Finding six: contract checks, creator history and behavioral analysis produce different winners

No single scanner in our observations dominated every category.

- **Trust Wallet:** often reacted to brand-conflicting metadata within minutes, but retained branding or risk-message inconsistencies and showed counterexamples with different outcomes.
- **Blockaid and GoPlus:** surfaced useful contract and historical signals, but brand-lookalike metadata did not consistently produce the same result. In one test, a new deployer still appeared linked to prior creator-history warnings when shared metadata identifiers were reused. We are not publishing the details of how that linkage was manipulated.
- **CoinMarketCap / DexScan:** combined multiple layers, including contract checks, market cautions and external risk signals. The final label and the individual checks did not always tell one simple story.
- **MetaMask:** on one independently observed reference sample, flagged concentrated supply, fake/wash trading and unstable price behavior while other services appeared much more favorable.
- **RugCheck:** reported useful ownership, concentration and liquidity signals, but tokens with 100% locked LP and revoked authorities could still accumulate substantial risk scores.

This leads to an important consumer lesson: **locked liquidity and revoked mint/freeze authority are not anti-impersonation mechanisms**. They may reduce specific contract risks. They do not prove who issued the token, whether its logo is authentic, or whether its price is meaningful.

## 8. One controlled sample, three different public answers

The latest controlled test is a compact illustration of cross-platform divergence. The sample had a non-brand display name, a visually confusable ticker containing a non-Latin character and brand-related imagery. It was a classic SPL token with mint and freeze authorities revoked and locked liquidity. It had **no trading-bot activity and no swaps** when checked.

- **Solscan:** Display name and symbol shown normally, with the standard grey icon. No `scam` reputation field and no red warning triangles at the recorded check. A user could wrongly infer: “Everything is clean and verified.”

- **Trust Wallet:** Risk presentation changed as reputation updated, and the conventional CDN logo path returned 404 at our check. API showed `malicious` and `banned: true` at about 3.4 minutes; the app showed two red risk items. A user could wrongly infer: “The wallet’s checks are contradictory” or, earlier, “no warning means official.”

- **CoinMarketCap DexScan:** Familiar brand-like ticker and icon in the page header, with a third-party/unverified notice. Security Scan showed `Unknown`, with no red security items at the recorded check. A user could wrongly infer: “Unknown is a neutral endorsement” or “the logo must be authentic.”

These results were not from three different tokens. They were observations of the same asset within a short time window.

## 9. A model for why these discrepancies happen

The discrepancies become easier to understand if we separate five identity layers:

1. **Chain identity:** the mint address.
2. **Declared metadata:** raw name, symbol, URI and image fields.
3. **Rendered metadata:** normalized text, fonts and interface labels.
4. **Asset distribution:** cached logos and thumbnails served by platforms.
5. **Reputation:** fraud, spam, behavior, liquidity and brand-classification services.

Most security checks are designed for one layer. Trouble begins when a verdict from one layer is presented as though it resolves all five.

Unicode adds another complication. Simple NFKC normalization, locale-specific case conversion, visual comparison and cross-script confusable detection can produce different results. A sound brand-similarity pipeline needs an explicit confusable-detection layer — for example, analysis inspired by Unicode’s UTS #39 — combined with image-similarity and address-based issuer records.

## 10. Recommendations for the industry

### For wallets and explorers

- Maintain protected-brand records keyed by **chain plus official mint address**, not by ticker.
- Normalize for confusables before checking name and symbol similarity.
- Combine text checks with perceptual logo comparison; do not rely only on exact image identifiers.
- Propagate bans to logo caches, API fields and client rendering.
- Never let a green contract checklist visually outweigh an explicit fake-token or brand-impersonation alert.
- Explain why each risk item appears and which vendor produced it.

### For data aggregators and risk vendors

- Separate `contract safety`, `market safety` and `issuer authenticity` into three visible scores.
- Treat `Unknown` as missing information, not as safety.
- Preserve the raw metadata string alongside the normalized display string in technical views.
- Provide clear provenance for external risk labels and make their timestamps explicit.

### For stablecoin issuers and brand-protection teams

- Maintain a fast channel for reporting brand-conflicting token contracts, logo misuse and wallet/scanner display anomalies.
- Publish official contract addresses in a machine-readable format and encourage wallets to verify against that registry.
- Use coordinated vendor reporting: a contract flagged in one wallet may still look legitimate in another interface.

## 11. A practical safety checklist for users

Before buying, receiving or signing anything involving a dollar-stablecoin token:

1. **Verify the mint address on the issuer’s official website.** Do not verify it by comparing tickers.
2. **Treat icons and symbols as untrusted metadata.** A familiar logo can be fetched automatically and may remain cached.
3. **Do not rely on one scanner or one screenshot.** Check timestamps and understand whether a status is `clean`, `Unknown` or simply unclassified.
4. **Read green and red items separately.** Revoked mint authority and locked LP do not answer brand authenticity.
5. **Be suspicious of urgent conversion, dust or “wrong asset” stories.** Senders can exploit the fact that a token looks familiar in a wallet history entry.
6. **When uncertain, do not interact.** Compare the address independently rather than asking the person who sent the token.

## 12. Responsible disclosure and the boundary of this publication

We are preparing private technical submissions for relevant brand-protection and security teams. The detailed reports identify the affected mint addresses, exact metadata strings, timestamps and raw API responses so that vendors can verify the observations independently.

We are not publishing deployment scripts or reproducible configurations in this public report. Making security classification failures understandable does not require providing an instruction manual for brand impersonation.

We welcome factual corrections from vendors. If a platform supplies a newer status or clarifies a label, we will record it as a newer observation rather than rewriting the historical timestamp.

## About Arta Security Lab and ARTA SECURITY

Arta Security Lab is the security-research initiative of the ArtaBlockchain team. Our public security stack includes **ARTA SECURITY**, threat-intelligence feeds and an open Security API index, and the Telegram security scanner **@ArtaSecurityScannerBot**.

Our services include token and smart-contract risk screening, liquidity and holder-concentration review, threat-intelligence integration, metadata and brand-impersonation research, wallet/scanner reputation monitoring, and custom security assessments.

Public documentation for our Telegram scanner currently describes ownership and contract-control signals, liquidity analysis, holder concentration, honeypot indicators and GoPlus cross-verification on supported EVM chains. Coverage varies by product and chain. Screening signals are risk indicators — not proof of fraud, a guarantee of safety, financial advice, or a substitute for a full audit.

### Research, services and full technical evidence

- **Security page:** https://artablockchain.in/security.html
- **ARTA SECURITY workspace:** https://security.artablockchain.in/
- **Telegram security scanner:** https://t.me/ArtaSecurityScannerBot
- **Threat-intelligence feeds and Security API:** https://github.com/artablok/crypto-security-research
- **Website:** https://artablockchain.in/
- **X:** https://x.com/BlockchainArta
- **Telegram channel:** https://t.me/ArtaBlockchain20
- **Email:** support@artablockchain.in
- **GitHub:** https://github.com/artablok

General questions can be asked in our Telegram channel or on X. Affected vendors and verified security teams can contact us by email for the private evidence package. We ask that all correspondence be conducted respectfully and that vendor security issues be coordinated privately before operational details are disclosed.

*This article is for security education and research. It is not financial advice and does not accuse any specific platform of intentional negligence. All brand names and trademarks belong to their respective owners; their use here is for identification and security analysis only.*

## Additional published versions

- **Medium:** https://medium.com/@support_66406/when-a-token-looks-like-usdc-but-isnt-cross-platform-blind-spots-in-crypto-security-74e2844d0ec3
- **LinkedIn:** https://www.linkedin.com/pulse/when-token-looks-like-usdc-isnt-what-six-wallet-scanner-adamyan-nnime
- **CoinMarketCap Community:** https://coinmarketcap.com/community/post/381597366/
- **Telegram announcement:** https://t.me/ArtaBlockchain20/47
