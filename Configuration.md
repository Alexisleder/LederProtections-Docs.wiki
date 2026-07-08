<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1><p>This page explains the main configuration files used by <strong>LederProtections</strong>.</p><p>LederProtections generates its configuration files after the first server startup.</p><hr><h2>Configuration Files</h2><p>After installing and starting the server once, LederProtections creates its plugin folder:</p><pre><code class="language-text">plugins/
└─ LederProtections/
   ├─ config.yml
   ├─ stones.yml
   └─ lang/
      ├─ en.yml
      └─ es.yml
</code></pre><p>Main files:</p>

| File | Purpose |
| -- | -- |
| config.yml | Main plugin configuration. |
| stones.yml | Protection stone types, radius, prices and upgrade paths. |
| lang/en.yml | English messages. |
| lang/es.yml | Spanish messages. |

<p>You can edit these files to customize plugin messages.</p><p>After editing language files, restart the server or reload the plugin if supported.</p><hr><h2>Reloading Configuration</h2><p>If you change configuration files, you can reload the plugin if you have permission:</p><pre><code class="language-text">/lep reload
</code></pre><p>However, for important changes, a full server restart is recommended.</p><p>Important changes may include:</p><ul><li><p>stone definitions;</p></li><li><p>region behavior;</p></li><li><p>economy behavior;</p></li><li><p>language files;</p></li><li><p>dependency changes.</p></li></ul><hr><h2>Recommended Configuration Workflow</h2><p>Recommended workflow:</p><ol><li><p>Stop the server.</p></li><li><p>Edit <code inline="">config.yml</code> or <code inline="">stones.yml</code>.</p></li><li><p>Start the server.</p></li><li><p>Run <code inline="">/lep check</code>.</p></li><li><p>Run <code inline="">/lep version</code>.</p></li><li><p>Test <code inline="">/p</code>.</p></li><li><p>Test placing and removing a protection stone.</p></li><li><p>Check the console for warnings or errors.</p></li></ol><hr><h2>Common Configuration Issues</h2><h3>The shop does not work</h3><p>Check that:</p><ul><li><p><code inline="">shop.enabled</code> is enabled;</p></li><li><p>Vault is installed;</p></li><li><p>an economy plugin is installed;</p></li><li><p>the player has permission to use the shop.</p></li></ul><hr><h3>Upgrades do not work</h3><p>Check that:</p><ul><li><p>upgrade paths are configured in <code inline="">stones.yml</code>;</p></li><li><p>Vault is installed if upgrades have a cost;</p></li><li><p>the player has enough money;</p></li><li><p>the target upgrade area does not overlap another protection;</p></li><li><p>the player has permission to upgrade.</p></li></ul><hr><h3>Teleport does not work</h3><p>Check that:</p><ul><li><p>teleportation is enabled;</p></li><li><p>the player has permission;</p></li><li><p>the player is not moving during warmup;</p></li><li><p>Vault is installed if teleport cost is enabled;</p></li><li><p>the protection has a valid teleport location.</p></li></ul><hr><h3>Players cannot create protections</h3><p>Check that:</p><ul><li><p>the stone type exists in <code inline="">stones.yml</code>;</p></li><li><p>the player has permission to use that stone;</p></li><li><p>the area does not overlap another protection;</p></li><li><p>WorldGuard and WorldEdit are loaded correctly;</p></li><li><p>the protection limit has not been reached.</p></li></ul><hr><h2>Recommended Next Pages</h2><ul><li><p>[[Protection Stones]]</p></li><li><p>[[Commands]]</p></li><li><p>[[Permissions]]</p></li><li><p>[[Shop and Economy]]</p></li><li><p>[[Update Checker]]</p></li><li><p>[[Diagnostics]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>