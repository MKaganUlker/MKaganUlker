### Software developer in Istanbul, working on Python backends, test automation and measuring AI systems

The projects below are my own, and each one is tested in CI on every push.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MKaganUlker/support-agent-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg"><img src="assets/results-light.svg" alt="Test cases passed after each change to the agent"></picture></a>
<h4><a href="https://github.com/MKaganUlker/support-agent-evals">support-agent-evals</a></h4>
An LLM support agent that looks things up, checks orders and starts a return only after the customer agrees. CI runs it on real open models and fails when it gets worse. <a href="https://mkaganulker.github.io/support-agent-evals/">Read its conversations</a>
<br><br><code>LangGraph</code> <code>Ollama</code> <code>Python</code>
</td>
<td width="50%" valign="top">
<a href="https://mkaganulker.github.io/rageval-dashboard/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/retrieval-dark.svg"><img src="assets/retrieval-light.svg" alt="Questions with the right document in the top five: word hashing 39, two embedding models 94 each, out of 100"></picture></a>
<h4><a href="https://github.com/MKaganUlker/rageval">rageval</a> and its <a href="https://github.com/MKaganUlker/rageval-dashboard">dashboard</a></h4>
Measures whether a RAG system finds the right document, with a React page that compares runs. Switching from word hashing to a small embedding model put it in the top five for 94 of 100 questions, up from 39. <a href="https://mkaganulker.github.io/rageval-dashboard/">Live demo</a>
<br><br><code>Python</code> <code>Pydantic</code> <code>React</code> <code>TypeScript</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MKaganUlker/support-desk"><img src="assets/desk.gif" alt="A customer opens a ticket and a staff member answers it"></a>
<h4><a href="https://github.com/MKaganUlker/support-desk">support-desk</a></h4>
A help desk with login, two roles and real sessions. If eight people take the same ticket at once, exactly one gets it, and a test proves it.
<br><br><code>React</code> <code>TypeScript</code> <code>FastAPI</code> <code>PostgreSQL</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/MKaganUlker/mobile-qa-suite"><img src="assets/mobile.png" alt="Catalog and order review screens of the app under test"></a>
<h4><a href="https://github.com/MKaganUlker/mobile-qa-suite">mobile-qa-suite</a></h4>
Android tests written in plain sentences, run on two Android versions in CI. They found that the app accepts any password.
<br><br><code>Appium</code> <code>Gherkin</code> <code>pytest-bdd</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MKaganUlker/spark-data-pipeline"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/demand-dark.svg"><img src="assets/demand-light.svg" alt="Average New York taxi trips by weekday and hour"></picture></a>
<h4><a href="https://github.com/MKaganUlker/spark-data-pipeline">spark-data-pipeline</a></h4>
2.96 million New York taxi trips, checked row by row. Nothing is dropped silently: every rejected trip keeps its reason.
<br><br><code>PySpark</code> <code>Parquet</code> <code>pytest</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/MKaganUlker/playwright-qa-suite"><img src="assets/demo.gif" alt="A web app being driven by the test suite"></a>
<h4><a href="https://github.com/MKaganUlker/playwright-qa-suite">playwright-qa-suite</a></h4>
UI and API tests in Chromium, Firefox and WebKit. They found a real timing bug that lost what the user typed.
<br><br><code>Playwright</code> <code>pytest</code> <code>GitHub Actions</code>
</td>
</tr>
</table>

Also: [**offline-release-manager**](https://github.com/MKaganUlker/offline-release-manager): publishes and verifies Windows programs for machines without network access.

[LinkedIn](https://www.linkedin.com/in/mkaganulker/)
