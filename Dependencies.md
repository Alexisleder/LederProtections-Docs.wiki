<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dependencies</h1><p>This page explains the required and optional dependencies for <strong>LederProtections</strong>.</p><hr><h2>Required Dependencies</h2><p>LederProtections requires the following plugins to work:</p>
Dependency | Required | Purpose
-- | -- | --
WorldEdit | Yes | Required by WorldGuard and region handling.
WorldGuard | Yes | Used as the region backend for protections.

<p>LederProtections can run without these optional plugins.</p><hr><h2>Vault</h2><p>Vault is optional.</p><p>Install Vault only if you want to use economy-based features such as:</p><ul><li><p>protection shop purchases;</p></li><li><p>protection upgrade costs;</p></li><li><p>teleport costs.</p></li></ul><p>Vault is a bridge between LederProtections and your economy plugin.</p><p>Vault alone does not create an economy.<br>You still need a compatible economy plugin.</p><p>Example economy-related features:</p><pre><code class="language-text">Protection shop
Protection upgrades with price
Teleport cost
</code></pre><p>If Vault is not installed, economy features should be disabled or unavailable depending on your configuration.</p><hr><h2>PlaceholderAPI</h2><p>PlaceholderAPI is optional.</p><p>Install PlaceholderAPI only if you want to use LederProtections placeholders in other plugins, scoreboards, tab plugins, chat plugins or menus.</p><p>Example placeholders:</p><pre><code class="language-text">%lederprotections_version%
%lederprotections_player_protections_total%
%lederprotections_current_id%
%lederprotections_current_owner%
%lederprotections_current_role%
</code></pre><p>If PlaceholderAPI is not installed, the plugin can still run normally.</p><hr><h2>Dependency Load Order</h2><p>Recommended plugin setup:</p><pre><code class="language-text">plugins/
├─ WorldEdit.jar
├─ WorldGuard.jar
├─ LederProtections.jar
├─ Vault.jar              optional
├─ PlaceholderAPI.jar     optional
└─ EconomyPlugin.jar      optional
</code></pre><p>WorldGuard requires WorldEdit.</p><p>LederProtections requires WorldGuard and WorldEdit.</p><p>Vault requires an economy plugin if you want economy features.</p><hr><h2>Minimum Recommended Setup</h2><p>For a basic protection server:</p><pre><code class="language-text">WorldEdit
WorldGuard
LederProtections
</code></pre><p>This setup allows the protection system to work without economy features.</p><hr><h2>Economy Setup</h2><p>For shop, upgrades or teleport costs:</p><pre><code class="language-text">WorldEdit
WorldGuard
Vault
Economy plugin
LederProtections
</code></pre><p>The exact economy plugin is up to the server owner.</p><hr><h2>Placeholder Setup</h2><p>For placeholders:</p><pre><code class="language-text">WorldEdit
WorldGuard
PlaceholderAPI
LederProtections
</code></pre><p>After installing PlaceholderAPI, restart the server and check that the expansion is registered during startup.</p><p>You may see a console message similar to:</p><pre><code class="language-text">[LederProtections] PlaceholderAPI connected: expansion %lederprotections_*% registered successfully.
</code></pre><hr><h2>Common Dependency Issues</h2><h3>LederProtections does not load</h3><p>Check that:</p><ul><li><p>Java 21 is installed;</p></li><li><p>your server is running Minecraft 1.21.x;</p></li><li><p>WorldEdit is installed;</p></li><li><p>WorldGuard is installed;</p></li><li><p>all plugin versions match your Minecraft version.</p></li></ul><hr><h3>WorldGuard is missing</h3><p>If WorldGuard is missing, LederProtections cannot create or manage protection regions correctly.</p><p>Install WorldGuard and restart the server.</p><hr><h3>WorldEdit is missing</h3><p>WorldGuard requires WorldEdit.</p><p>If WorldEdit is missing, WorldGuard may fail to load, and LederProtections may also fail to connect to its region backend.</p><hr><h3>Economy does not work</h3><p>Check that:</p><ul><li><p>Vault is installed;</p></li><li><p>an economy plugin is installed;</p></li><li><p>the economy plugin is compatible with Vault;</p></li><li><p>economy features are enabled in LederProtections configuration.</p></li></ul><hr><h3>Placeholders do not work</h3><p>Check that:</p><ul><li><p>PlaceholderAPI is installed;</p></li><li><p>the server was restarted after installing PlaceholderAPI;</p></li><li><p>the placeholder is typed correctly;</p></li><li><p>LederProtections loaded successfully.</p></li></ul><hr><h2>Recommended Next Pages</h2><ul><li><p>[[Installation]]</p></li><li><p>[[Configuration]]</p></li><li><p>[[Commands]]</p></li><li><p>[[Permissions]]</p></li><li><p>[[PlaceholderAPI]]</p></li><li><p>[[Shop and Economy]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>