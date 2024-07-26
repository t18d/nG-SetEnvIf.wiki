## Good bots
Googlebot and [bingbot](https://www.bing.com/toolbox/bingbot.json) are known to send requests to a server’s IP address once in a while. In such cases, httpd either returns a [403](https://github.com/t18d/nG-SetEnvIf/blob/66b02779e30b3750e7d145b058a5d11fd005428e/8G-SetEnvIf#L156) or (if on HTTP) [redirects](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=115522444) the request to HTTPS. Good bots don’t take offence.

## Conflicts with Wordpress plugins
### Autoptimize/Asset CleanUp
CSS/JS files produced by these plugins are named using hash digest. See [Conflicts with hash digest](https://github.com/t18d/nG-SetEnvIf/wiki/Known-Issues#conflicts-with-hash-digest).

### WebP Express
Prevents `webp-express/htaccess-capability-tests/pass-info-from-rewrite-to-script-through-env/test.php` from running.

This wouldn’t matter if bulk conversion and Alter HTML are used to generate static pages.

The redirect rules, if used, can also be set up manually in `httpd.conf` with `mod_alias`.

## Conflicts with hash digest
Filenames containing hash digest may cause false positives. [Test](https://perishablepress.com/ng-firewall-logging/) with `mod_rewrite` and adjust any affected rules.

## Foreign-language URLs
Rules under `[HTTP REFERRER]` are known to block navigation when a site’s URLs do contain one of the outlawed expressions, particularly in a multilingual context. _Libido_, for example, is a common Latin word. Check all the URLs before deploying.

## Relationship with `mod_alias`
When [virtual hosts](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=115522444#RedirectSSL-Usingvirtualhosts(usingredirect)) are used to redirect to HTTPS, HTTP requests with a `Host:` header containing the server’s IP address or no `Host:` header will get redirected before they can be [blocked](https://github.com/t18d/nG-SetEnvIf/blob/66b02779e30b3750e7d145b058a5d11fd005428e/8G-SetEnvIf#L156). In such cases, one could set up an additional vhost:

```ApacheConf
# This can be placed before other vhosts    
# to double as a ‘catch-all’ and block  
# requests without Host: header.
<VirtualHost *:80>  
    ServerName your IP address  
    <Location />  
        Require all denied  
    </Location>  
</VirtualHost>
```

## `.user.ini`
Services that scan for vulnerabilities are known to get blocked when trying to access this file, which is a sign the firewall works as intended.