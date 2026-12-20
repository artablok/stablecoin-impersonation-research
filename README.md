# Security Alert — When a Token Looks Like USDC but Isn’t

**Arta Security Lab public research summary**  
**Published:** December 20, 2026

&gt; A familiar logo, ticker or green contract check does not prove that a token is issued by the brand whose branding appears on screen.

## Published research and announcements

- **Full report on Medium:** https://medium.com/@support_66406/when-a-token-looks-like-usdc-but-isnt-cross-platform-blind-spots-in-crypto-security-74e2844d0ec3
- **Article on LinkedIn:** https://www.linkedin.com/pulse/when-token-looks-like-usdc-isnt-what-six-wallet-scanner-adamyan-nnime
- **CoinMarketCap Community:** https://coinmarketcap.com/community/post/381597366/
- **Telegram announcement:** https://t.me/ArtaBlockchain20/47

## Public research files

- [Full non-operational public report](report.md)
- [Security policy, corrections and private evidence requests](SECURITY.md)

## Why this alert exists

Crypto interfaces often present token logos, symbols and security checks in ways that users interpret as identity and trust. Our research shows that these signals can belong to different evaluation layers and can disagree on the same Solana token at the same time.

In one controlled sample, within a short time window:

- An explorer displayed the supplied name and symbol without a `scam` reputation field or red warning triangles. Its grey default icon reflected its display category, not official verification.
- A major wallet API reported `malicious` and `banned: true` at approximately 3.4 minutes after creation. The app moved from one red risk item to two.
- A DEX token page displayed familiar brand-like ticker and image elements from third-party sources while Security Scan showed `Unknown` and an unverified-asset notice remained visible.

The sample had zero swaps and no trading-bot activity at the time of the observations. Its contract-oriented checks included positive results such as revoked mint/freeze authorities and locked liquidity. Those properties do not prove issuer identity.

## Five findings in brief

1. **Icon caching is not issuer verification.** Brand-related icons appeared on major wallet infrastructure within seconds in several tests. Cached logos persisted after flags in some cases and did not appear on the conventional CDN path in another.

2. **Reputation is asynchronous and contextual.** Controlled wallet bans appeared from approximately 2 minutes 40 seconds to more than 10 minutes. A separate long-lived reference sample remained clean for more than 14 days under very different market conditions.

3. **Unicode normalization can hide evidence.** Characters from different writing systems can look familiar on screen. When interfaces render normalized symbols, users may not see that the underlying string is different.

4. **Green contract checks do not answer brand authenticity.** Revoked mint/freeze authority and locked liquidity address specific contract properties, not whether an image or ticker is official.

5. **Neutral or placeholder states are easy to misread.** `Unknown` is missing information, not safety. A grey icon is a display state, not a safety score. `SPL Token` on an explorer can be a reputation-based placeholder, not the original metadata name.

## What users should do

- Verify a stablecoin’s official contract address on the issuer’s official domain. Do not verify by ticker or logo.
- Treat every token icon as untrusted metadata.
- Check warnings with timestamps and do not treat one scanner’s early clean status as permanent.
- Do not equate `Unknown`, a grey icon or locked liquidity with legitimacy.
- Do not interact with unexpected tokens whose story relies on urgency, confusion or an apparent wrong-asset transfer.

## What we recommend to platforms

- Use official issuer registries keyed by chain plus mint address.
- Apply cross-script confusable detection to names and symbols, while preserving raw metadata for technical users.
- Combine text matching with perceptual logo similarity.
- Separate contract safety, market safety and issuer authenticity in user interfaces and APIs.
- Synchronize malicious flags with icon caches and make each warning’s source explicit.

## Public-information boundary

This repository intentionally contains no deployment scripts, controlled mint addresses, transaction hashes, exact reproducible Unicode combinations or deployment parameters.

Detailed evidence is available privately to affected vendors and verified security researchers. Deployment tooling will not be distributed.

## About Arta Security Lab

Arta Security Lab is the security-research initiative of the ArtaBlockchain team. Our public stack includes **ARTA SECURITY**, threat-intelligence feeds and an open Security API index, and our Telegram scanner **@ArtaSecurityScannerBot**.

Our services include token risk screening, liquidity and holder analysis, threat-intelligence integration, metadata and brand-impersonation research, reputation monitoring and custom security reviews.

Public documentation for our Telegram scanner currently describes supported EVM chains; product and chain coverage varies. Risk screening is an indicator, not proof of fraud, a guarantee of safety, an audit or financial advice.

## Links and contact

- **ARTA SECURITY:** https://security.artablockchain.in/
- **Security page:** https://artablockchain.in/security.html
- **Telegram security scanner:** https://t.me/ArtaSecurityScannerBot
- **Threat-intelligence feeds and Security API:** https://github.com/artablok/crypto-security-research
- **Security bot modules and documentation:** https://github.com/artablok/arta-security-bot
- **Website:** https://artablockchain.in/
- **X:** https://x.com/BlockchainArta
- **Telegram:** https://t.me/ArtaBlockchain20
- **Email:** support@artablockchain.in
- **GitHub:** https://github.com/artablok

General questions are welcome in our Telegram channel or on X. Affected vendors and verified security researchers can email us for the private evidence package.

## Independence and disclaimer

Arta Security Lab and ArtaBlockchain are independent of and not endorsed by Circle, Tether, Solana Foundation, Trust Wallet, Solscan, Blockaid, MetaMask or CoinMarketCap. Brand names and trademarks belong to their respective owners and are used here only for identification and security analysis.

Findings are time-bound observations, not claims about vendor intentions or internal source code. This material is for security education and is not financial advice.
