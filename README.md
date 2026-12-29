### I build Python backends, test automation and tools that measure AI systems

The projects below are my own, and each one is tested in CI on every push.

**Backend:** Python, FastAPI, PostgreSQL, Redis, Celery<br>
**Testing:** pytest, Playwright, Appium<br>
**AI and data:** LangGraph, Ollama, RAG evaluation, PySpark<br>
**Delivery:** Docker, Kubernetes, Terraform, GitHub Actions<br>
**Frontend:** React, TypeScript

---

<a href="https://github.com/MKaganUlker/support-agent-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg"><img src="assets/results-light.svg" align="right" width="420" alt="Test cases passed after each change to the agent: the 1.7B model rose from 9 to 22 of 26, the 4B model from 20 to 25"></picture></a>

#### [support-agent-evals](https://github.com/MKaganUlker/support-agent-evals)

A customer support agent that looks things up, checks orders and starts a return only after the customer agrees. CI runs it on real open models and fails when a change makes it worse.

[Read its conversations](https://mkaganulker.github.io/support-agent-evals/)

<br clear="both"><br>

<a href="https://mkaganulker.github.io/rageval-dashboard/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/retrieval-dark.svg"><img src="assets/retrieval-light.svg" align="right" width="420" alt="Questions with the right document in the top five: word hashing 39, two embedding models 94 each, out of 100"></picture></a>

#### [rageval](https://github.com/MKaganUlker/rageval) and its [dashboard](https://github.com/MKaganUlker/rageval-dashboard)

Measures whether a RAG system finds the right document, with a React page that compares runs. Switching from word hashing to a small embedding model put it in the top five for 94 of 100 questions, up from 39.

[Open the live demo](https://mkaganulker.github.io/rageval-dashboard/)

<br clear="both"><br>

<a href="https://github.com/MKaganUlker/support-desk"><img src="assets/desk.png" align="right" width="420" alt="A support ticket with the customer's message and the answer from staff"></a>

#### [support-desk](https://github.com/MKaganUlker/support-desk)

A full-stack help desk in React, FastAPI and PostgreSQL, with two roles and real sessions. If eight people take the same ticket at once, exactly one gets it, and a test proves it.

<br clear="both"><br>

<a href="https://github.com/MKaganUlker/mobile-qa-suite"><img src="assets/mobile.png" align="right" width="420" alt="Catalog and order review screens of the app under test"></a>

#### [mobile-qa-suite](https://github.com/MKaganUlker/mobile-qa-suite)

Android tests written in plain sentences, run on Android 11 and 14 in CI against Sauce Labs' demo shop. They found that the app accepts any password and leaves a finished order in the cart.

<br clear="both"><br>

---

More backend, data and browser testing projects are pinned below. Also: [offline-release-manager](https://github.com/MKaganUlker/offline-release-manager) publishes and verifies Windows programs for machines without network access.

[LinkedIn](https://www.linkedin.com/in/mkaganulker/)
