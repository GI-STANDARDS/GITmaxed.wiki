<article class="gm-doc">

<p class="gm-lede">Solutions to the most common GITmaxed issues. Each entry follows a <strong>symptom → fix</strong> structure so you can scan quickly and get back to work.</p>

<h2>Sign-in window does not open</h2>
<p class="gm-symptom"><strong>Symptom:</strong> clicking "Sign in using your browser" does nothing.</p>
<p class="gm-fix"><strong>Fix:</strong> the default browser handler may be broken, or a security tool blocked the custom URL protocol. Open any https link manually to verify your browser works, then retry — or temporarily allow protocol launches from GITmaxed in your security software.</p>

<h2>Push fails with 401 or 403 after a while</h2>
<p class="gm-symptom"><strong>Symptom:</strong> pushes that worked yesterday now fail authentication.</p>
<p class="gm-fix"><strong>Fix:</strong> the account's OAuth token was revoked, expired, or invalidated by a password/2FA change. Open <strong>Preferences → Accounts</strong>, remove the affected account, and add it again with the browser flow. Other accounts are unaffected.</p>

<h2>Push goes to the wrong organization</h2>
<p class="gm-symptom"><strong>Symptom:</strong> a repository pushes as the wrong identity.</p>
<p class="gm-fix"><strong>Fix:</strong> the repository has no explicit account assignment and fell back to the primary account. Open the repository, use the <strong>account picker in the Changes sidebar</strong>, and select the correct account — the choice sticks permanently.</p>

<h2>The update window appears on every launch</h2>
<p class="gm-symptom"><strong>Symptom:</strong> the "Update Available" window shows even after installing what you believe is the newest build.</p>
<p class="gm-fix"><strong>Fix:</strong> the updater compares release titles literally — the installed title doesn't exactly match the published release name. Install the build published under the matching release name (see the Updates page).</p>

<h2>Updater shows "STATUS: ERROR"</h2>
<p class="gm-symptom"><strong>Symptom:</strong> the updater window shows an error state.</p>
<p class="gm-fix"><strong>Fix:</strong> the GitHub API could not be reached (offline, proxy, firewall). Verify internet access to github.com and api.github.com; corporate proxies may need an allowlist entry. The application itself remains fully usable without update checks.</p>

<h2>Repository list is empty after reinstalling</h2>
<p class="gm-symptom"><strong>Symptom:</strong> after reinstalling, no repositories appear.</p>
<p class="gm-fix"><strong>Fix:</strong> the repository database lives in per-user application data; a portable↔installer switch can change the expected data location. Use <strong>Add local repository</strong> and point at your existing clone folders — history and settings inside them are untouched. Re-assign accounts with the sidebar picker if prompted.</p>

<h2>Clone fails with a folder or permission error</h2>
<p class="gm-symptom"><strong>Symptom:</strong> cloning aborts complaining about the target path.</p>
<p class="gm-fix"><strong>Fix:</strong> the default clone path is unavailable, contains unsupported characters, or is inside a protected folder. Choose a different location in the clone dialog — a dedicated folder per account is recommended, which also enables automatic account assignment.</p>

<h2>Window opens tiny or with broken fonts</h2>
<p class="gm-symptom"><strong>Symptom:</strong> the interface renders at odd scale on high-DPI displays.</p>
<p class="gm-fix"><strong>Fix:</strong> fully close GITmaxed (check the system tray too), then relaunch. If fonts stay wrong, toggle Windows display scaling and restart the app.</p>

<h2>Bundled Git seems missing (advanced)</h2>
<p class="gm-symptom"><strong>Symptom:</strong> operations fail claiming Git was not found inside the installation.</p>
<p class="gm-fix"><strong>Fix:</strong> antivirus may have quarantined files inside the app's Git directory after an update. Restore the quarantined folder or reinstall GITmaxed, and consider an antivirus exclusion for the install path if the false positive persists.</p>

<h2>Still stuck?</h2>
<p>Report the issue with: your GITmaxed version (Help → About), Windows version, the exact operation failing, and any error text from the app. That combination is enough for maintainers to reproduce most problems.</p>
</article>
