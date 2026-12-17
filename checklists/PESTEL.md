# PESTEL checklist for software products

Tick each line, or write why it doesn't apply. Mark every answer **confirmed**, **assumed** or **unverified**.
This is a prompt list, not legal or tax advice. For country specifics, see [`../pestel/`](../pestel/).

## P - Political
- [ ] Is the product allowed in each country you sell to? Any sanctions or export rules on your tech (for example encryption) or your customers?
- [ ] Does government policy help or hurt you (grants, local-content rules, digital taxes, internet shutdowns)?
- [ ] Do you depend on a platform or country whose rules can change overnight (app stores, payment providers, cloud regions)?

## E - Economic
- [ ] Which currency do you earn in, and which do you pay costs in (cloud, AI APIs, tools)? What happens if it moves 30%?
- [ ] Can your customers actually pay you (cards, bank transfer, mobile money, local processors)?
- [ ] What does one customer cost you per month to serve, including AI and hosting usage?
- [ ] Is your buyer's budget growing or being cut right now?

## S - Social
- [ ] Who is the user, and how do they really work (mobile-first, low bandwidth, shared devices, language)?
- [ ] Is there trust or a habit to beat ("we've always used Excel", fear of AI, privacy worries)?
- [ ] Accessibility: can people with disabilities use it (screen readers, contrast, keyboard)? WCAG is the usual yardstick.
- [ ] Where does your user hang out and learn (communities, forums, chat groups, video)?

## T - Technological
- [ ] Which vendors could break you (one cloud, one AI model, one API)? What's your plan B?
- [ ] Could a big platform ship your product as a free feature? What would you still have?
- [ ] Security basics: secrets out of code, backups tested, dependencies updated, logins protected.
- [ ] Can you ship and roll back safely (tests, staging, one-click revert)?

## E - Environmental
- [ ] Rough energy and compute footprint, especially heavy AI or video workloads.
- [ ] Do your customers (or their buyers) ask for sustainability reporting?
- [ ] Power and connectivity risk where your users and team are (outages, offline mode).

## L - Legal
- [ ] Personal data: which laws apply where your users are (for example GDPR in the EU and UK, the Nigeria Data Protection Act 2023, US state laws)? Does your privacy policy match what you actually collect?
- [ ] AI rules: if you use AI on people's data or decisions, check the EU AI Act and local equivalents.
- [ ] Terms of service, refund policy, and who owns customer data.
- [ ] Licences: open-source licences you use, and the terms of every API and model you build on.
- [ ] Company and tax registration in the places you sell.

## Output
Put the top three risks in `STATE.md` under "Known issues / risks", and any decision they trigger in `DECISIONS.md`.
