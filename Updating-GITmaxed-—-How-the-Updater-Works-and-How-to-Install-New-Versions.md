
<article class="gm-doc">

<p class="gm-lede">GITmaxed checks for updates automatically and offers new versions through a built-in updater window. This page explains how the update check works, what the updater window shows, and how to update manually.</p>

<h2>Automatic update check</h2>
<p>When GITmaxed starts (and periodically while running), the updater reads the installed release title and compares it with the latest published GitHub release for the project:</p>
<ul>
<li><strong>Titles match exactly</strong> — you are current; the updater stays silent. No window, no interruption.</li>
<li><strong>A newer, differently named release exists</strong> — the updater opens a window showing the release name, version tag, release page link, and local publish time, with a button to open the releases page for download.</li>
<li><strong>GitHub unreachable</strong> (offline, API error) — the updater shows a clear error state instead of a stale version claim.</li>
</ul>

<div class="gm-callout"><strong>Why exact names matter:</strong> the updater compares release titles as literal strings. The installed title always looks like "GITmaxed Patch V…" — see the Versioning &amp; Release Policy page for how release names are formed.</div>

<h2>Updating manually</h2>
<ol>
<li>Open the project's releases page in a browser.</li>
<li>Download the latest GITmaxed release build.</li>
<li>Close GITmaxed completely.</li>
<li>Install the new version (installer) or extract the portable build over/next to the old one.</li>
<li>Start GITmaxed — settings, accounts, and repository assignments are preserved because they are stored outside the application folder.</li>
</ol>

<h2>What is preserved across updates</h2>
<ul>
<li>All signed-in accounts and their tokens</li>
<li>All repository entries and their account assignments</li>
<li>Preferences (appearance, behavior, notifications)</li>
<li>The repositories themselves and their entire Git history — updates never touch your clone folders</li>
</ul>

<h2>Troubleshooting the updater</h2>
<ul>
<li><strong>Update window shows every launch even though you are current:</strong> your installed title does not exactly match the published release name — install the build from the matching release.</li>
<li><strong>"Status: error" window:</strong> the updater could not reach the GitHub API — check internet connection, proxy, or firewall rules for <code>api.github.com</code>. The application remains fully usable without update checks.</li>
<li><strong>Old build starts after updating:</strong> close all GITmaxed processes and start again from the new install location.</li>
</ul>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Does GITmaxed auto-download updates in the background?</summary><div class="gm-a"><p>No silent background downloads — the updater informs you and links the official release; you install when ready. The only "silent" path is when you are already current and the check simply does nothing.</p></div></details>
<details class="gm-faq"><summary>Can I disable update checks?</summary><div class="gm-a"><p>Update checks contact the GitHub releases API only — they carry no repository data. If your environment blocks them, the app continues working and just cannot inform you of new versions.</p></div></details>
<details class="gm-faq"><summary>Do I lose my accounts when updating?</summary><div class="gm-a"><p>No — accounts, tokens, and repository assignments live in per-user application data, not inside the program folder.</p></div></details>
</article>
