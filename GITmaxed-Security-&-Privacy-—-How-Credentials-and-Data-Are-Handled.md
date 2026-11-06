<article class="gm-doc">

<p class="gm-lede">Security matters in a Git client because it holds tokens that can push code under your identity. This page describes GITmaxed's security posture: how authentication works, where tokens are stored, what is bundled, and what the dependency audit status means.</p>

<h2>Authentication model</h2>
<p>GITmaxed signs in to GitHub.com using the same OAuth application flow as GitHub Desktop: your browser opens, you approve access, and GitHub issues a token for the application. The token is scoped by GitHub to the permissions a desktop client needs (repository access, pull requests, and related API operations). <strong>GITmaxed never sees or stores your GitHub password</strong> — passwords are not part of the sign-in flow at all.</p>

<h2>Token storage</h2>
<ul>
<li>Each account's token is stored separately, keyed by the account — multi-account sessions cannot overwrite each other's credentials.</li>
<li>Tokens live in the operating system's per-user application data area on your machine.</li>
<li>Removing an account from the Accounts preferences deletes its stored token locally.</li>
<li>The application is open source — token handling code is available for public inspection.</li>
</ul>

<h2>Bundled Git runtime</h2>
<p>GITmaxed ships its own Git binary inside the application. This means:</p>
<ul>
<li>No dependence on whatever Git might be installed system-wide</li>
<li>A known, fixed Git version for reproducible behavior</li>
<li>Git updates arrive with GITmaxed releases rather than as surprise system changes</li>
</ul>

<h2>Dependency security</h2>
<p>GITmaxed's shipped dependency tree is audited on an ongoing basis. The application aims for zero known vulnerabilities among runtime dependencies with every release. Where build-time tooling advisories exist without an upstream fix, they affect build machines only and are not part of the distributed application — release notes document this honestly.</p>

<h2>What GITmaxed can access</h2>
<p>Like any Git desktop client, once you sign in and clone:</p>
<ul>
<li>Your repositories within the granted token scope</li>
<li>The contents of repositories you clone to disk</li>
<li>Standard GitHub API operations (branches, pull requests, checks)</li>
</ul>
<p>It does not: read unrelated repositories outside granted scope, execute remote code, or transmit repository contents anywhere except the Git remotes you configure.</p>

<h2>Best practices for users</h2>
<ul>
<li>Keep GITmaxed updated — each release includes upstream security fixes.</li>
<li>Revoke tokens from GitHub's own settings (GitHub → Settings → Applications → Authorized OAuth Apps) when decommissioning a machine.</li>
<li>Prefer official release downloads over third-party mirrors.</li>
</ul>

<div class="gm-callout"><strong>Privacy summary:</strong> your password is never stored; per-account OAuth tokens stay on your machine; repository data flows only between you and the remotes you choose; update checks contact the GitHub releases API and carry no repository content.</div>

<h2>FAQ</h2>
<details class="gm-faq"><summary>How do I revoke GITmaxed's access completely?</summary><div class="gm-a"><p>Remove the accounts inside the app, then revoke the authorized OAuth app from your GitHub account settings. That invalidates the tokens server-side.</p></div></details>
<details class="gm-faq"><summary>Is my code sent anywhere besides my Git remotes?</summary><div class="gm-a"><p>No. Clones, pushes, and pulls go only to the remotes configured in each repository.</p></div></details>
<details class="gm-faq"><summary>Are the OAuth client credentials in GITmaxed secret?</summary><div class="gm-a"><p>The desktop-client OAuth application values are the same class of publicly known client identifiers used by the official desktop app; the sensitive part — your per-account token — is generated for you and stored locally.</p></div></details>
</article>
