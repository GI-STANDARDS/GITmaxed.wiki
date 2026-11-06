<article class="gm-doc">

<p class="gm-lede">Per-repository account assignment is the mechanism that makes multi-account work practical in GITmaxed. Instead of a global "active account" you flip all day, <strong>each repository stores its own account binding</strong>, and every operation on that repository uses the bound identity automatically.</p>

<h2>Where the assignment lives</h2>
<p>Each repository record in GITmaxed stores an assigned-account field (the account's login name). The field is part of GITmaxed's local repository database — not the repository's <code>.git</code> directory — so cloning or sharing a repository never exports account bindings.</p>

<h2>Setting the account manually</h2>
<ol>
<li>Select the repository in the left sidebar.</li>
<li>In the Changes sidebar header you will see the <strong>account picker</strong> (avatar and username).</li>
<li>Choose the account that should act for this repository from the list of signed-in accounts.</li>
<li>The choice applies immediately and permanently — the next fetch or push uses the new account with no further action.</li>
</ol>

<h2>Automatic assignment</h2>
<p>When you first add a repository from disk, GITmaxed analyzes the folder path:</p>
<ul>
<li>If the path contains a folder matching a signed-in account's login, the repository is auto-assigned to that account.</li>
<li>Repositories cloned through GITmaxed land in account-named folders by default, so auto-assignment works out of the box.</li>
</ul>

<h2>How the binding is used</h2>
<p>The assigned account determines which token authenticates:</p>
<ul>
<li>fetch / pull / push</li>
<li>clone operations started from that repository's context</li>
<li>creating and viewing pull requests for that repository</li>
<li>any other operation that talks to GitHub.com on the repository's behalf</li>
</ul>
<p>If no account is assigned, GITmaxed falls back to your primary (first-added) signed-in account, and the picker shows that state clearly.</p>

<h2>Why per-repository beats a global switcher</h2>
<ul>
<li><strong>Zero risk of wrong-identity pushes</strong> — the repository itself carries the identity.</li>
<li><strong>No context-switching overhead</strong> — open the repository you want; the identity follows.</li>
<li><strong>Concurrent work</strong> — pull from a work repo and a personal repo minutes apart without touching account settings.</li>
</ul>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Does the assignment travel with the repository if I move the folder?</summary><div class="gm-a"><p>The binding is stored in GITmaxed's database keyed by the repository. After moving, re-add the repository from its new location — folder-based auto-assignment usually restores the binding, otherwise you re-pick once.</p></div></details>
<details class="gm-faq"><summary>Can two repositories in the same folder use different accounts?</summary><div class="gm-a"><p>Yes — manual assignment is per repository. Folder matching only runs as a first-add suggestion.</p></div></details>
<details class="gm-faq"><summary>What happens if I remove the assigned account?</summary><div class="gm-a"><p>The repository shows an unassigned state and falls back to the primary account until you assign another.</p></div></details>
<details class="gm-faq"><summary>Can teammates see which account I use?</summary><div class="gm-a"><p>No — the binding is local to your machine and never changes the remote or commit metadata seen by others.</p></div></details>
</article>
