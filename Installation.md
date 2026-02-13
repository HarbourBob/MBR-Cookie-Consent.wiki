<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation Guide</h1>
<p>Complete instructions for installing and activating MBR Cookie Consent on your WordPress website.</p>

<hr>
<h2>Before You Begin</h2>
<h3>System Requirements</h3>
<p>Ensure your WordPress installation meets these minimum requirements:</p>

Component | Minimum Version | Recommended
-- | -- | --
WordPress | 5.8 | Latest stable
PHP | 7.4 | 8.0+
MySQL | 5.6 | 5.7+ or MariaDB 10.2+
Web Server | Apache 2.4 or Nginx 1.18 | Latest stable
Memory Limit | 64MB | 128MB+


<h3>Check Your PHP Version</h3>
<ol>
<li>Log into your WordPress admin</li>
<li>Navigate to <strong>Tools &gt; Site Health</strong></li>
<li>Click the <strong>Info</strong> tab</li>
<li>Expand the <strong>Server</strong> section</li>
<li>Check the <strong>PHP version</strong> field</li>
</ol>
<p>If below 7.4, contact your hosting provider to upgrade.</p>
<h3>Browser Compatibility</h3>
<p>The admin interface requires a modern browser:</p>
<ul>
<li>✅ Chrome 90+</li>
<li>✅ Firefox 88+</li>
<li>✅ Safari 14+</li>
<li>✅ Edge 90+</li>
</ul>
<hr>
<h2>Method 1: Upload via WordPress Admin (Recommended)</h2>
<p>This is the easiest method for most users.</p>
<h3>Step 1: Download the Plugin</h3>
<ol>
<li>Visit the <a href="https://github.com/harbourbob/mbr-cookie-consent/releases">Releases page</a></li>
<li>Download the latest <code>mbr-cookie-consent.zip</code> file</li>
<li><strong>Do not unzip the file</strong> - WordPress needs the ZIP format</li>
</ol>
<h3>Step 2: Upload to WordPress</h3>
<ol>
<li>Log into your WordPress admin panel</li>
<li>Navigate to <strong>Plugins &gt; Add New</strong></li>
<li>Click the <strong>Upload Plugin</strong> button at the top of the page</li>
<li>Click <strong>Choose File</strong> and select the downloaded <code>mbr-cookie-consent.zip</code></li>
<li>Click <strong>Install Now</strong></li>
</ol>
<p><img src="https://via.placeholder.com/800x400?text=Upload+Plugin+Screenshot" alt="Upload Plugin"></p>
<h3>Step 3: Activate</h3>
<ol>
<li>Once installation completes, click <strong>Activate Plugin</strong></li>
<li>You'll be redirected to the plugins page</li>
<li>Look for "MBR Cookie Consent" in your plugin list with a green "Active" indicator</li>
</ol>
<h3>Step 4: Access Settings</h3>
<ol>
<li>In the WordPress admin menu, you'll see a new <strong>Cookie Consent</strong> menu item</li>
<li>Click it to access the plugin settings</li>
</ol>
<p><strong>That's it!</strong> The plugin is now installed and ready to configure.</p>
<hr>
<h2>Method 2: Manual FTP Upload</h2>
<p>For users who prefer FTP or have restrictions on the WordPress admin uploader.</p>
<h3>Step 1: Download and Extract</h3>
<ol>
<li>Download the latest <code>mbr-cookie-consent.zip</code> from <a href="https://github.com/harbourbob/mbr-cookie-consent/releases">Releases</a></li>
<li><strong>Extract the ZIP file</strong> on your computer</li>
<li>You should see a folder named <code>mbr-cookie-consent</code></li>
</ol>
<h3>Step 2: Connect via FTP</h3>
<ol>
<li>Open your FTP client (FileZilla, Cyberduck, etc.)</li>
<li>Connect to your web server using your FTP credentials</li>
<li>Navigate to your WordPress installation directory</li>
</ol>
<h3>Step 3: Upload Plugin Files</h3>
<ol>
<li>Navigate to: <code>wp-content/plugins/</code></li>
<li>Upload the entire <code>mbr-cookie-consent</code> folder to this directory</li>
<li>Ensure the full path is: <code>wp-content/plugins/mbr-cookie-consent/</code></li>
</ol>
<p><strong>Directory structure should look like:</strong></p>
<pre><code>wp-content/
└── plugins/
    └── mbr-cookie-consent/
        ├── admin/
        ├── assets/
        ├── includes/
        ├── mbr-cookie-consent.php
        └── readme.txt
</code></pre>
<h3>Step 4: Set Permissions (if needed)</h3>
<p>Ensure proper file permissions:</p>
<ul>
<li><strong>Folders:</strong> 755</li>
<li><strong>Files:</strong> 644</li>
</ul>
<pre><code class="language-bash"># SSH command (if you have access)
chmod 755 wp-content/plugins/mbr-cookie-consent/
chmod 644 wp-content/plugins/mbr-cookie-consent/*.php
</code></pre>
<h3>Step 5: Activate via WordPress</h3>
<ol>
<li>Log into WordPress admin</li>
<li>Navigate to <strong>Plugins &gt; Installed Plugins</strong></li>
<li>Find "MBR Cookie Consent"</li>
<li>Click <strong>Activate</strong></li>
</ol>
<hr>
<h2>Method 3: WP-CLI Installation</h2>
<p>For developers and those comfortable with the command line.</p>
<h3>Prerequisites</h3>
<ul>
<li>SSH access to your server</li>
<li>WP-CLI installed (<a href="https://wp-cli.org/#installing">Installation guide</a>)</li>
</ul>
<h3>Install from ZIP</h3>
<pre><code class="language-bash"># Download the plugin
cd /path/to/wordpress
wget https://github.com/harbourbob/mbr-cookie-consent/releases/latest/download/mbr-cookie-consent.zip

# Install the plugin
wp plugin install mbr-cookie-consent.zip

# Activate the plugin
wp plugin activate mbr-cookie-consent

# Verify installation
wp plugin list
</code></pre>
<h3>Install from Local File</h3>
<pre><code class="language-bash"># If you already have the ZIP file
wp plugin install /path/to/mbr-cookie-consent.zip --activate
</code></pre>
<h3>Verify Installation</h3>
<pre><code class="language-bash"># Check plugin status
wp plugin status mbr-cookie-consent

# Should output:
# Plugin mbr-cookie-consent details:
#     Name: MBR Cookie Consent
#     Status: Active
#     Version: 1.0.7
</code></pre>
<hr>
<h2>Post-Installation Steps</h2>
<p>After installation, follow these steps to complete setup.</p>
<h3>1. Database Tables</h3>
<p>The plugin automatically creates database tables on activation:</p>
<ul>
<li><code>wp_mbr_cc_consent_log</code> - Stores consent records</li>
<li><code>wp_mbr_cc_blocked_scripts</code> - Stores blocked scripts</li>
</ul>
<p><strong>Verify tables were created:</strong></p>
<pre><code class="language-sql">SHOW TABLES LIKE 'wp_mbr_cc_%';
</code></pre>
<p>If tables are missing, try deactivating and reactivating the plugin.</p>
<h3>2. Default Settings</h3>
<p>The plugin sets sensible defaults:</p>
<ul>
<li><strong>Banner Position:</strong> Bottom</li>
<li><strong>Banner Layout:</strong> Bar</li>
<li><strong>Primary Color:</strong> #0073aa</li>
<li><strong>Show Reject Button:</strong> Yes</li>
<li><strong>Show Customize Button:</strong> Yes</li>
<li><strong>Cookie Expiry:</strong> 365 days</li>
</ul>
<p>These can all be changed in <strong>Cookie Consent &gt; Settings</strong>.</p>
<h3>3. File Permissions</h3>
<p>Ensure WordPress can write to necessary directories:</p>
<pre><code class="language-bash">chmod 755 wp-content/plugins/mbr-cookie-consent/
</code></pre>
<h3>4. Test in Private Browser</h3>
<ol>
<li>Open an <strong>incognito/private browser window</strong></li>
<li>Visit your website homepage</li>
<li>You should see the cookie consent banner</li>
<li>Test the Accept/Reject/Customize buttons</li>
</ol>
<hr>
<h2>Verification</h2>
<h3>Check Plugin is Active</h3>
<p><strong>Via WordPress Admin:</strong></p>
<ol>
<li>Go to <strong>Plugins &gt; Installed Plugins</strong></li>
<li>Find "MBR Cookie Consent"</li>
<li>Status should show <strong>Active</strong> in blue</li>
</ol>
<p><strong>Via WP-CLI:</strong></p>
<pre><code class="language-bash">wp plugin list --status=active | grep mbr-cookie-consent
</code></pre>
<h3>Check Frontend Display</h3>
<ol>
<li><strong>Clear all browser cookies</strong> for your site</li>
<li>Open your site in a <strong>private/incognito window</strong></li>
<li>The cookie banner should appear immediately</li>
</ol>
<p><strong>If banner doesn't appear:</strong></p>
<ul>
<li>Check browser console for JavaScript errors (F12)</li>
<li>Verify no theme/plugin conflicts (disable other plugins temporarily)</li>
<li>Check if banner is hidden by another element (use browser inspector)</li>
</ul>
<h3>Check Admin Menu</h3>
<ol>
<li>Look for <strong>Cookie Consent</strong> in the WordPress admin sidebar</li>
<li>Click it to access settings</li>
<li>You should see 4 tabs:
<ul>
<li>Settings</li>
<li>Cookie Scanner</li>
<li>Consent Logs</li>
<li>Policy Generator</li>
</ul>
</li>
</ol>
<h3>Check Database Tables</h3>
<p><strong>Via phpMyAdmin:</strong></p>
<ol>
<li>Open phpMyAdmin</li>
<li>Select your WordPress database</li>
<li>Look for tables: <code>wp_mbr_cc_consent_log</code> and <code>wp_mbr_cc_blocked_scripts</code></li>
</ol>
<p><strong>Via WP-CLI:</strong></p>
<pre><code class="language-bash">wp db query "SHOW TABLES LIKE 'wp_mbr_cc_%';"
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Issue: "Plugin could not be activated"</h3>
<p><strong>Possible causes:</strong></p>
<ul>
<li>PHP version too old (&lt; 7.4)</li>
<li>Missing required PHP extensions</li>
<li>File permission issues</li>
</ul>
<p><strong>Solution:</strong></p>
<ol>
<li>Check PHP version in <strong>Tools &gt; Site Health</strong></li>
<li>Ensure these PHP extensions are enabled:
<ul>
<li><code>json</code></li>
<li><code>mbstring</code></li>
<li><code>mysqli</code></li>
</ul>
</li>
<li>Check file permissions (755 for folders, 644 for files)</li>
</ol>
<h3>Issue: "Cannot upload plugin - file too large"</h3>
<p><strong>Cause:</strong> PHP upload limits too low</p>
<p><strong>Solution:</strong></p>
<p>Edit <code>php.ini</code> (or ask your host):</p>
<pre><code class="language-ini">upload_max_filesize = 10M
post_max_size = 10M
</code></pre>
<p>Or use FTP upload method instead.</p>
<h3>Issue: Banner not appearing on frontend</h3>
<p><strong>Troubleshooting steps:</strong></p>
<ol>
<li>
<p><strong>Clear browser cache and cookies</strong></p>
<ul>
<li>Use Ctrl+Shift+Delete</li>
<li>Or try incognito/private window</li>
</ul>
</li>
<li>
<p><strong>Check JavaScript console (F12)</strong></p>
<ul>
<li>Look for errors</li>
<li>Verify <code>banner.js</code> is loading</li>
</ul>
</li>
<li>
<p><strong>Check for conflicts</strong></p>
<pre><code class="language-bash"># Temporarily disable all other plugins
wp plugin deactivate --all
wp plugin activate mbr-cookie-consent
</code></pre>
</li>
<li>
<p><strong>Check theme compatibility</strong></p>
<ul>
<li>Switch to a default theme (Twenty Twenty-Three)</li>
<li>If banner appears, your theme has a conflict</li>
</ul>
</li>
<li>
<p><strong>Verify banner is in HTML</strong></p>
<ul>
<li>View page source (Ctrl+U)</li>
<li>Search for <code>mbr-cc-banner</code></li>
<li>If not found, plugin isn't loading properly</li>
</ul>
</li>
</ol>
<h3>Issue: Settings page not saving</h3>
<p><strong>Possible causes:</strong></p>
<ul>
<li>JavaScript error</li>
<li>Browser caching old JS files</li>
<li>Nonce timeout</li>
</ul>
<p><strong>Solution:</strong></p>
<ol>
<li>Hard refresh settings page (Ctrl+Shift+R)</li>
<li>Clear browser cache</li>
<li>Check browser console for errors</li>
<li>Try different browser</li>
</ol>
<h3>Issue: Database tables not created</h3>
<p><strong>Solution:</strong></p>
<p>Manually create tables via phpMyAdmin or WP-CLI:</p>
<pre><code class="language-sql">-- Consent Log Table
CREATE TABLE IF NOT EXISTS `wp_mbr_cc_consent_log` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `user_ip` varchar(45) DEFAULT NULL,
  `consent_data` text NOT NULL,
  `user_agent` text DEFAULT NULL,
  `page_url` varchar(255) DEFAULT NULL,
  `created_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Blocked Scripts Table
CREATE TABLE IF NOT EXISTS `wp_mbr_cc_blocked_scripts` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `identifier` text NOT NULL,
  `type` varchar(50) NOT NULL,
  `category` varchar(50) NOT NULL,
  `description` text DEFAULT NULL,
  `created_at` datetime NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code></pre>
<p>Or deactivate and reactivate the plugin to trigger table creation.</p>
<hr>
<h2>Uninstallation</h2>
<h3>Standard Uninstall (Keeps Data)</h3>
<p>This removes the plugin but keeps your settings and consent logs.</p>
<p><strong>Via WordPress Admin:</strong></p>
<ol>
<li>Navigate to <strong>Plugins &gt; Installed Plugins</strong></li>
<li>Find "MBR Cookie Consent"</li>
<li>Click <strong>Deactivate</strong></li>
<li>Click <strong>Delete</strong></li>
<li>Confirm deletion</li>
</ol>
<p><strong>Via WP-CLI:</strong></p>
<pre><code class="language-bash">wp plugin deactivate mbr-cookie-consent
wp plugin delete mbr-cookie-consent
</code></pre>
<p><strong>What remains:</strong></p>
<ul>
<li>Database tables (consent logs, blocked scripts)</li>
<li>Settings in <code>wp_options</code> table</li>
</ul>
<h3>Complete Uninstall (Remove Everything)</h3>
<p>This removes the plugin AND all data.</p>
<p><strong>Before uninstalling:</strong></p>
<ol>
<li>Export consent logs if needed (<strong>Cookie Consent &gt; Consent Logs &gt; Export CSV</strong>)</li>
<li>Backup settings</li>
</ol>
<p><strong>Via WP-CLI:</strong></p>
<pre><code class="language-bash"># Deactivate plugin
wp plugin deactivate mbr-cookie-consent

# Drop database tables
wp db query "DROP TABLE IF EXISTS wp_mbr_cc_consent_log;"
wp db query "DROP TABLE IF EXISTS wp_mbr_cc_blocked_scripts;"

# Delete options
wp option delete mbr_cc_banner_position
wp option delete mbr_cc_banner_layout
# ... (repeat for all plugin options)

# Delete plugin
wp plugin delete mbr-cookie-consent
</code></pre>
<p><strong>Manual cleanup:</strong></p>
<pre><code class="language-sql">-- Remove database tables
DROP TABLE IF EXISTS wp_mbr_cc_consent_log;
DROP TABLE IF EXISTS wp_mbr_cc_blocked_scripts;

-- Remove options
DELETE FROM wp_options WHERE option_name LIKE 'mbr_cc_%';
</code></pre>
<hr>
<h2>Next Steps</h2>
<p>✅ <strong>Plugin installed successfully!</strong></p>
<p>Now proceed to:</p>
<hr>
<h2>Need Help?</h2>
<ul>
<li>📖 <a href="https://github.com/harbourbob/mbr-cookie-consent/wiki">Full Documentation</a></li>
<li>🐛 <a href="https://github.com/harbourbob/mbr-cookie-consent/issues">Report Issues</a></li>
<li>💬 <a href="https://github.com/harbourbob/mbr-cookie-consent/discussions">Community Discussions</a></li>
<li>📧 <a href="https://madebyrobert.com/contact">Contact Support</a></li>
</ul>
<hr>
<p><strong>Updated:</strong> February 2026 | <strong>Plugin Version:</strong> 1.4.1</p></body></html><!--EndFragment-->
</body>
