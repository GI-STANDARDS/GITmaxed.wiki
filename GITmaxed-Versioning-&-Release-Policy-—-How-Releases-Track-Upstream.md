<article class="gm-doc">

<p class="gm-lede">GITmaxed versions follow GitHub Desktop. Each GITmaxed release is built on a stable upstream GitHub Desktop release, carries the fork's multi-account patches on top, and is published as a <strong>"GITmaxed Patch"</strong> release. This page explains the naming scheme, what you can expect from each release, and how release notes are organized.</p>

<h2>Version naming scheme</h2>
<p>Release titles follow the pattern:</p>
<p><strong>GITmaxed Patch V&lt;x.y.z&gt;</strong></p>
<p>The version number you see in the app equals the upstream GitHub Desktop version it tracks — for example, a fork release built on upstream stable x.y.z is titled "GITmaxed Patch V&lt;x.y.z&gt;". This makes parity easy to verify at a glance.</p>

<h2>What a typical release contains</h2>
<table>
<tr><th>Category</th><th>Source</th><th>Description</th></tr>
<tr><td>Upstream changes</td><td>GitHub Desktop stable</td><td>All features, fixes, and dependency updates from the upstream release the version tracks</td></tr>
<tr><td>Multi-account layer</td><td>GITmaxed fork</td><td>Simultaneous accounts, per-repository assignment, folder-based auto-assignment, credential routing</td></tr>
<tr><td>Branding &amp; packaging</td><td>GITmaxed fork</td><td>GITmaxed identity across UI, installer, and the Windows integration layer</td></tr>
<tr><td>Security maintenance</td><td>GITmaxed fork</td><td>Dependency pins and audit passes beyond what upstream ships, when needed</td></tr>
<tr><td>Updater feed</td><td>GITmaxed fork</td><td>New release title registered so the in-app updater can detect it</td></tr>
</table>

<h2>What changes vs. what never changes</h2>
<ul>
<li><strong>Changes with each release:</strong> bug fixes, upstream features, performance work, dependency updates.</li>
<li><strong>Never changes:</strong> multi-account behavior, your settings format, repository compatibility, shortcuts, the interface layout, and the MIT license.</li>
</ul>

<h2>Release notes structure</h2>
<p>Each release announcement follows the same layout: (1) which upstream version is tracked, (2) upstream changes listed with their original context, (3) fork-specific notes (if any), (4) security/dependency notes, (5) upgrade instructions. Historical release notes are available on the project's releases page.</p>

<h2>Support policy</h2>
<ul>
<li>Only the latest published GITmaxed release is supported.</li>
<li>Older GITmaxed releases keep working (nothing remotely disables them) but do not receive fixes.</li>
<li>Issues should be reproduced on the latest release before reporting.</li>
</ul>

<div class="gm-callout"><strong>Tip:</strong> because the updater compares release titles exactly, a "new version" window appearing on every launch means your installed title doesn't match the published release name — reinstalling from the matching release resolves it. See the Updates page for details.</div>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Does GITmaxed lag behind GitHub Desktop?</summary><div class="gm-a"><p>GITmaxed releases follow upstream stable releases — each fork release ships as soon as the rebase and testing are complete. Beta upstream builds are not tracked; only stable.</p></div></details>
<details class="gm-faq"><summary>Can I downgrade to an older GITmaxed release?</summary><div class="gm-a"><p>Yes — older builds remain downloadable. Settings and accounts carry across versions within the same major family; very old builds may need a one-time re-sign-in.</p></div></details>
<details class="gm-faq"><summary>Where do upstream release notes come from?</summary><div class="gm-a"><p>From the official GitHub Desktop changelog — fork release notes credit upstream PRs rather than rewriting them.</p></div></details>
</article>
