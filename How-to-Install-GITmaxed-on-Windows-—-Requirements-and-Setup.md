<article class="gm-doc">

<p class="gm-lede">Installing GITmaxed on Windows takes about two minutes and needs no administrator rights for a standard per-user install. This guide covers system requirements, download, installation, first launch, upgrade from GitHub Desktop, and uninstall.</p>

<h2>System requirements</h2>
<table>
<tr><th>Requirement</th><th>Minimum</th></tr>
<tr><td>Operating system</td><td>Windows 10 (64-bit) or Windows 11</td></tr>
<tr><td>Disk space</td><td>~400 MB free (application, bundled Git, Electron runtime)</td></tr>
<tr><td>RAM</td><td>4 GB (8 GB recommended)</td></tr>
<tr><td>Git</td><td><strong>Not required</strong> — GITmaxed ships its own Git runtime</td></tr>
<tr><td>Internet</td><td>Required for sign-in, cloning, and update checks</td></tr>
<tr><td>Extra runtimes (.NET, VC++ redist)</td><td>Not required — all libraries are bundled</td></tr>
</table>

<h2>Download</h2>
<p>Download the latest GITmaxed release from the project's releases page. Two distribution forms may be offered:</p>
<ul>
<li><strong>Installer</strong> — standard Windows setup; adds Start menu shortcuts and a per-user installation</li>
<li><strong>Portable folder</strong> — extract anywhere and run <code>GITmaxed.exe</code> directly</li>
</ul>

<h2>Install steps (installer)</h2>
<ol>
<li>Run the downloaded GITmaxed installer.</li>
<li>Complete the setup wizard — default options are recommended.</li>
<li>Launch GITmaxed from the Start menu or desktop shortcut.</li>
</ol>

<h2>Install steps (portable)</h2>
<ol>
<li>Extract the archive to a folder you control (for example <code>Documents\GITmaxed</code>).</li>
<li>Run <code>GITmaxed.exe</code> from inside the extracted folder.</li>
<li>Optional: pin the exe to the taskbar.</li>
</ol>

<h2>First launch</h2>
<p>On first launch GITmaxed shows the welcome screen with sign-in options. Choose <strong>sign in using your browser</strong> (GitHub.com), complete the OAuth flow, and the account is added. Additional accounts can be added later from <strong>Preferences → Accounts</strong> — this is the multi-account core of GITmaxed. A fresh install shows no repositories; use "Clone a repository" or "Add a local repository" to begin.</p>

<h2>Upgrade from GitHub Desktop</h2>
<p>GITmaxed does not import GitHub Desktop's settings automatically, but moving is easy: sign in again inside GITmaxed (one OAuth click per account), then <strong>Add local repository</strong> and point at your existing repository folders. History, branches, and settings inside each repository are untouched — they live in the repository's <code>.git</code> directory.</p>

<div class="gm-callout gm-warn"><strong>Note:</strong> install GITmaxed to its own folder — do not copy files into a Program Files GitHub Desktop installation. They are separate applications and can coexist.</div>

<h2>Uninstall</h2>
<ul>
<li><strong>Installer version:</strong> remove via Windows Settings → Apps → GITmaxed, or re-run the installer and choose uninstall.</li>
<li><strong>Portable version:</strong> delete the folder.</li>
</ul>
<p>Your repositories and Git history are never touched by uninstall — they live wherever you cloned them.</p>

<h2>FAQ</h2>
<details class="gm-faq"><summary>Do I need Git, Node, or anything else installed first?</summary><div class="gm-a"><p>No. GITmaxed is self-contained — Git and all runtime libraries are bundled.</p></div></details>
<details class="gm-faq"><summary>Does it need administrator rights?</summary><div class="gm-a"><p>Standard per-user installs run without elevation. Enterprise deployment scenarios may differ.</p></div></details>
</article>
