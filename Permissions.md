<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Permissions</h1><p>This page lists the main permissions used by <strong>LederProtections</strong>.</p><p>Permissions can be managed with any compatible permissions plugin, such as LuckPerms.</p><hr><h2>Permission Overview</h2>

| Permission | Default | Description |
| -- | -- | -- |
| lederprotections.use | true | Allows access to basic LederProtections features. |
| lederprotections.shop | true | Allows opening and using the protection shop. |
| lederprotections.border | true | Allows showing visual protection borders. |
| lederprotections.sethome | true | Allows setting protection teleport points when allowed. |
| lederprotections.upgrade | true | Allows upgrading owned protections. |
| lederprotections.info | op | Allows viewing runtime information. |
| lederprotections.update | op | Allows receiving update notifications. |
| lederprotections.admin | op | Grants administrative LederProtections access. |
| lederprotections.admin.protections | op | Allows opening the admin protection browser. |
| lederprotections.bypass.rules | op | Allows bypassing the internal protection rule engine. | 

<p>These are useful if you want different limits depending on protection size.</p><p>Example use case:</p><pre><code class="language-text">Default players:
- can own several small protections
- can own fewer medium protections
- cannot own large protections

VIP players:
- can own more protections
- can use larger protection stones
</code></pre><hr><h2>Example LuckPerms Setup</h2><h3>Basic player group</h3><pre><code class="language-text">lp group default permission set lederprotections.use true
lp group default permission set lederprotections.shop true
lp group default permission set lederprotections.border true
lp group default permission set lederprotections.sethome true
lp group default permission set lederprotections.upgrade true
lp group default permission set lederprotections.stone.4 true
lp group default permission set lederprotections.stone.8 true
lp group default permission set lederprotections.stone.16 true
</code></pre><hr><h3>Admin group</h3><pre><code class="language-text">lp group admin permission set lederprotections.admin true
lp group admin permission set lederprotections.admin.protections true
lp group admin permission set lederprotections.info true
lp group admin permission set lederprotections.update true
</code></pre><hr><h3>Allow larger stones for a rank</h3><pre><code class="language-text">lp group vip permission set lederprotections.stone.32 true
lp group vip permission set lederprotections.stone.64 true
</code></pre><hr><h3>Set protection limit for a group</h3><pre><code class="language-text">lp group default permission set lederprotections.limit.3 true
lp group vip permission set lederprotections.limit.10 true
</code></pre><hr><h2>Recommended Permission Groups</h2><h3>Default players</h3><pre><code class="language-text">lederprotections.use
lederprotections.shop
lederprotections.border
lederprotections.sethome
lederprotections.upgrade
lederprotections.stone.4
lederprotections.stone.8
lederprotections.stone.16
</code></pre><h3>Trusted players or VIP ranks</h3><pre><code class="language-text">lederprotections.stone.32
lederprotections.stone.64
lederprotections.limit.10
</code></pre><h3>Moderators</h3><pre><code class="language-text">lederprotections.info
lederprotections.update
</code></pre><h3>Administrators</h3><pre><code class="language-text">lederprotections.admin
lederprotections.admin.protections
lederprotections.info
lederprotections.update
</code></pre><h3>Owners</h3><pre><code class="language-text">lederprotections.admin
lederprotections.bypass.rules
lederprotections.limit.unlimited
</code></pre><hr><h2>Security Recommendations</h2><p>Do not give these permissions to normal players:</p><pre><code class="language-text">lederprotections.admin
lederprotections.admin.protections
lederprotections.bypass.rules
lederprotections.limit.unlimited
</code></pre><p>Be especially careful with:</p><pre><code class="language-text">lederprotections.bypass.rules
</code></pre><p>This permission bypasses the protection rule engine and should only be used by trusted staff.</p><hr><h2>Recommended Next Pages</h2><ul><li><p>[[Commands]]</p></li><li><p>[[Configuration]]</p></li><li><p>[[Protection Stones]]</p></li><li><p>[[Roles and Members]]</p></li><li><p>[[Update Checker]]</p></li><li><p>[[Anti-Exploit Protection]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>