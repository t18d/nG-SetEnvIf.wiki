# bingbots
[bingbots](https://www.bing.com/toolbox/bingbot.json) are known to send `Host:` headers with the value of a server’s IP address. In this case, httpd either returns a [403](https://github.com/t18d/nG-SetEnvIf/blob/66b02779e30b3750e7d145b058a5d11fd005428e/8G-SetEnvIf#L156) or (if on HTTP) [redirects](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=115522444) the request to SSL.  

# Disable mod_rewrite
Having ported the firewall to mod_setenvif, it is possible to also dispense with any remaining rewrite rules. Follow these steps:

1. Using mod_rewrite for [permalink settings](https://glennmessersmith.com/pages/wphtaccess.html) is a relic from earlier versions of httpd. The same effect can now be achieved with
```ApacheConf
SetEnvIf Authorization .+ HTTP_AUTHORIZATION=
FallbackResource /index.php
```

2. Rules for access control can switch to using mod_setenvif or Cloudflare.

# Relationship with mod_alias
When [virtual hosts](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=115522444#RedirectSSL-Usingvirtualhosts(usingredirect)) are used to redirect to SSL, HTTP requests with a `Host:` header containing the server’s IP address or no `Host:` header will get redirected before they can be [blocked](https://github.com/t18d/nG-SetEnvIf/blob/66b02779e30b3750e7d145b058a5d11fd005428e/8G-SetEnvIf#L156). In such cases, one could set up an additional vhost:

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