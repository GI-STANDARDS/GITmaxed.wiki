<article class="gm-doc">

<p class="gm-lede">This guide walks through your first session with GITmaxed: sign in, clone a repository, make a commit, push it, and assign the right account. No prior Git experience is required — every step has a visual counterpart in the app.</p>

<h2>Step 1: Sign in to GitHub.com</h2>
<ol>
<li>Launch GITmaxed. The welcome screen offers sign-in methods.</li>
<li>Choose <strong>sign in using your browser</strong> and pick GitHub.com.</li>
<li>Approve the OAuth authorization — the same approval screen GitHub Desktop uses.</li>
<li>The account appears under <strong>Preferences → Accounts</strong>. Done.</li>
</ol>
<p>Repeat for every additional account (work, personal, client organizations). There is no limit and no need to sign out of anything.</p>

<h2>Step 2: Clone a repository</h2>
<ol>
<li>Click <strong>Clone a repository</strong>.</li>
<li>Choose from <strong>Your repositories</strong> (switch the account at the top if you want another account's list), or paste any repository URL.</li>
<li>By default the repository is cloned into a subfolder named after the owning account, so different accounts' repositories never mix on disk.</li>
<li>Click <strong>Clone</strong>. The repository appears in the sidebar and opens automatically.</li>
</ol>

<h2>Step 3: Explore the interface</h2>
<ul>
<li><strong>Left sidebar</strong> — current repository list, branch list, and per-repository settings</li>
<li><strong>Top bar</strong> — current branch, Fetch/Push buttons, and (in repositories with an assigned account) the account picker</li>
<li><strong>Center</strong> — working-directory changes (staged and unstaged) or the history graph</li>
<li><strong>Bottom</strong> — commit message field and the "Commit to &lt;branch&gt;" button</li>
</ul>

<h2>Step 4: Make your first commit</h2>
<ol>
<li>Create or edit any file inside the repository folder with your editor.</li>
<li>Return to GITmaxed — the file appears under <strong>Changes</strong>.</li>
<li>Stage it with the checkbox (or stage individual lines by right-clicking in the diff).</li>
<li>Type a commit message and click <strong>Commit to &lt;branch&gt;</strong>.</li>
<li>Click <strong>Push origin</strong> — authentication happens silently using the account assigned to this repository.</li>
</ol>

<h2>Step 5: Assign the right account (multi-account users)</h2>
<p>If the repository was cloned from a specific account, the assignment is already correct. For repositories added from disk, use the <strong>account picker in the Changes sidebar</strong> to choose the account; GITmaxed remembers the choice permanently and uses it for all future fetch/push operations on that repository.</p>

<div class="gm-callout"><strong>Daily workflow from here:</strong> open the app, pick a repository, pull, work, commit, push. Branching, pull requests, and history browsing behave exactly like GitHub Desktop.</div>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Where are my repositories stored on disk?</summary><div class="gm-a"><p>Wherever you choose in the clone dialog. By default GITmaxed suggests a path containing the account name — keep this to benefit from automatic account assignment.</p></div></details>
<details class="gm-faq"><summary>Can I add repositories I already cloned with another tool?</summary><div class="gm-a"><p>Yes — use "Add local repository" and pick the folder, then set the account once in the Changes sidebar.</p></div></details>
</article>
