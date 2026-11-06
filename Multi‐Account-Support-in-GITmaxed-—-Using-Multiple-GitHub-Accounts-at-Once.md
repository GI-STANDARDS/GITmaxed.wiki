<article class="gm-doc">

<p class="gm-lede">Multi-account support is the defining feature of GITmaxed. Unlike GitHub Desktop, which allows exactly one signed-in account, <strong>GITmaxed keeps any number of GitHub.com accounts signed in simultaneously</strong> and automatically uses the correct one for every Git operation. This page explains how the feature works, how to add accounts, and how credentials are handled.</p>

<h2>How it works</h2>
<p>Every account you add gets its own isolated OAuth token. Each repository you add or clone is bound to one of those accounts. When you fetch, push, clone, or open a pull request for that repository, GITmaxed routes the request through the bound account's token. No sign-out, no token swapping, no credential prompts.</p>

<h2>Adding accounts</h2>
<ol>
<li>Open <strong>Preferences → Accounts</strong>.</li>
<li>Click <strong>Add GitHub.com account</strong>.</li>
<li>Complete the browser OAuth flow and approve access.</li>
<li>The new account appears in the list with its avatar and username.</li>
</ol>
<p>Repeat for as many accounts as you need — personal, work, client organizations, open-source maintainer identities. There is no "existing account" warning; adding accounts freely is intentional.</p>

<h2>Switching accounts per repository</h2>
<p>Open any repository and use the <strong>account picker in the Changes sidebar</strong>. Select the account that should act for this repository. The selection persists until you change it. You never flip a global "active account" — each repository simply has its own.</p>

<h2>Automatic assignment by folder</h2>
<p>When you add repositories from disk, GITmaxed inspects the folder path. If the path contains a folder named after one of your accounts (the layout used when cloning with GITmaxed), the repository is auto-assigned to that account without asking. Auto-assignment runs once, on first add; manual assignment always overrides it.</p>

<h2>Per-account credential isolation</h2>
<ul>
<li>Tokens are stored per account, keyed by account identity — adding or removing one account never affects another.</li>
<li>Legacy single-account tokens from older builds are migrated automatically on first run.</li>
<li>Removing an account from Preferences → Accounts revokes only that account's stored token locally.</li>
</ul>

<h2>What multi-account does NOT change</h2>
<ul>
<li><strong>The Git repository format</strong> — the <code>.git</code> folder is identical to any other clone</li>
<li><strong>Remote URLs</strong> — remotes stay plain <code>https://github.com/owner/repo.git</code>; the account choice is applied at the authentication layer</li>
<li><strong>Collaboration</strong> — teammates cloning your repositories see nothing different</li>
</ul>

<h2>Common multi-account scenarios</h2>
<ul>
<li><strong>Personal + work:</strong> each repository pushes as the right identity, automatically.</li>
<li><strong>Freelance clients:</strong> each client organization gets its own binding — no accidental cross-account pushes.</li>
<li><strong>Maintainers with bot identities:</strong> merges and releases are attributed correctly.</li>
</ul>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Is there a limit on how many accounts I can add?</summary><div class="gm-a"><p>No practical limit — add as many as your workflow needs.</p></div></details>
<details class="gm-faq"><summary>Does GitHub see multiple sessions from the same app?</summary><div class="gm-a"><p>Each account is an independent authorized OAuth application session, exactly as if you had signed into the official desktop app with that account.</p></div></details>
<details class="gm-faq"><summary>Can I remove one account without affecting the others?</summary><div class="gm-a"><p>Yes — each account's token is stored separately; removing one deletes only that token.</p></div></details>
</article>
