# Disable mod_rewrite
Having ported the firewall to mod_setenvif, it is possible to also dispense with any remaining rewrite rules. Follow these steps:

1. Using mod_rewrite for [permalink settings](https://glennmessersmith.com/pages/wphtaccess.html) is a [relic](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#fallbackresource) from earlier versions of httpd. The same effect can now be achieved with
```ApacheConf
SetEnvIf Authorization .+ HTTP_AUTHORIZATION=$0
FallbackResource /index.php
```

2. Rules for access control can switch to using mod_setenvif or Cloudflare.