<style>
.gm-doc{font-family:system-ui,-apple-system,'Segoe UI',Roboto,Arial,sans-serif;line-height:1.65;color:#1f2328;max-width:860px}
.gm-doc h1{font-size:1.9em;margin:.2em 0 .5em;color:#0969da;line-height:1.25}
.gm-doc h2{font-size:1.35em;margin:1.4em 0 .45em;color:#0969da;border-bottom:1px solid #d8dee4;padding-bottom:.25em}
.gm-doc p{margin:.55em 0}
.gm-doc ul,.gm-doc ol{margin:.5em 0 .8em;padding-left:1.5em}
.gm-doc li{margin:.25em 0}
.gm-doc table{border-collapse:collapse;width:100%;margin:.8em 0;font-size:.95em}
.gm-doc th,.gm-doc td{border:1px solid #d0d7de;padding:.45em .65em;text-align:left;vertical-align:top}
.gm-doc th{background:#f6f8fa;font-weight:600}
.gm-doc strong{color:#24292f}
.gm-lede{font-size:1.06em;color:#3a3f44}
.gm-callout{border-left:4px solid #0969da;background:#ddf4ff;padding:.65em .9em;margin:.9em 0;border-radius:0 6px 6px 0}
.gm-faq{border:1px solid #d0d7de;border-radius:8px;margin:.7em 0}
.gm-faq summary{cursor:pointer;font-weight:600;padding:.6em .9em;background:#f6f8fa;border-radius:8px}
.gm-faq[open] summary{border-bottom:1px solid #d0d7de}
.gm-faq .gm-a{padding:.2em .9em .8em}
</style>
<article class="gm-doc">
<h1>What Is GITmaxed? — Definition, Purpose, and Features</h1>
<p class="gm-lede"><strong>GITmaxed</strong> is a free Git desktop client for Windows that lets you work with multiple GitHub.com accounts at the same time. It is a fork of GitHub Desktop — the official desktop application from GitHub — rebuilt with simultaneous multi-account support, per-repository account assignment, and complete GITmaxed branding, and it always follows the latest stable upstream release.</p>

<div class="gm-callout"><strong>In one sentence:</strong> GITmaxed is what GitHub Desktop becomes when you need more than one GitHub account on the same machine, without giving up any of the interface you already know.</div>

<p>GitHub Desktop supports exactly one signed-in account at a time. Developers with a personal account and a work account must sign out and sign in repeatedly, or fall back to the command line and fight credential caches. GITmaxed removes that friction: every repository remembers which account owns it, and authentication is routed automatically — every day, in the background.</p>

<h2>What GITmaxed is not</h2>
<ul>
<li><strong>Not a new product from scratch</strong> — it is a focused fork of GitHub Desktop, so it looks and behaves exactly like GitHub Desktop.</li>
<li><strong>Not a Git server</strong> — it works with github.com like any other Git client, and repositories remain plain standard Git repositories.</li>
<li><strong>Not multi-platform (yet)</strong> — current builds are published for Windows 10/11 64-bit.</li>
<li><strong>Not affiliated with GitHub or Microsoft</strong> — it is an independent open-source community fork.</li>
</ul>

<h2>Core capabilities</h2>
<ul>
<li>Clone, pull, push, branch, merge, rebase, and open pull requests from a clean visual interface</li>
<li>Sign in to any number of GitHub.com accounts and use them all simultaneously</li>
<li>Assign a specific account to each repository — the choice is remembered permanently</li>
<li>Automatic account detection based on the folder where a repository is stored</li>
<li>Owner-based folder layout when cloning, so accounts' repositories stay organized on disk</li>
<li>Bundled Git runtime — installs and runs without installing Git separately</li>
<li>Automatic update checks with a clear update window</li>
<li>Familiar GitHub Desktop workflow: commit history, diff viewer, branch sidebar</li>
</ul>

<h2>Who uses it</h2>
<p>Individual developers, freelancers with client-specific GitHub organizations, maintainers of several open-source projects under different identities, and anyone who keeps work and personal repositories on one Windows machine.</p>

<h2>Technology</h2>
<p>GITmaxed is built on Electron, TypeScript, React, and Node.js — the same stack as GitHub Desktop — and bundles its own Git binary, so it runs on clean Windows installations with no extra prerequisites beyond the operating system itself.</p>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Is GITmaxed free?</summary><div class="gm-a"><p>Yes — completely free and open source, inheriting the MIT license from the upstream GitHub Desktop project.</p></div></details>
<details class="gm-faq"><summary>Is it safe to use?</summary><div class="gm-a"><p>It uses the same OAuth sign-in flow as GitHub Desktop; your password is never stored, only per-account tokens on your machine. See the Security &amp; Privacy page for full details.</p></div></details>
<details class="gm-faq"><summary>Can I use it instead of GitHub Desktop without relearning anything?</summary><div class="gm-a"><p>Yes — interface, shortcuts, and Git operations are identical. The only additions are multi-account features.</p></div></details>
</article>
