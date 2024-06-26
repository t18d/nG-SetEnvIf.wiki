## Disable `mod_rewrite`
Having ported the firewall to `mod_setenvif`, it is possible to also dispense with any remaining rewrite rules. Follow these steps:

1. Using `mod_rewrite` for [permalink settings](https://glennmessersmith.com/pages/wphtaccess.html) is a [relic](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#fallbackresource) from httpd 2.2. The same effect can now be achieved with `mod_dir`:
```ApacheConf
# This still takes precedence over nG-SetEnvIf.
SetEnvIf Authorization .+ HTTP_AUTHORIZATION=$0
FallbackResource /index.php
```

2. Rules for access control can switch to using `mod_setenvif` or Cloudflare’s free-tier WAF.

## Wordpress-specific recipes
### Rate-limit 404s
nG [deals in 403s](https://github.com/t18d/nG-SetEnvIf/blob/6f14cbf1353c7bf8fc9ea580490e0f3d997c056d/8G-SetEnvIf#L163). To fend off excessive 404s, use Wordfence. For best performance, opt out of ‘extended protection’.

## Use Cloudflare
Whether used primarily for [page caching](https://wordpress.org/support/topic/automatic-platform-optimization-for-wordpress/) or DDoS mitigation, Cloudflare can complement the functionality of nG-SetEnvIf.

### Origin pulls
To stop requests circumventing CF proxy, configure httpd for Authenticated Origin Pulls. For best performance, choose the ECC version of private key for origin CA certificate, opt out of root certificate, and [set SSLUseStapling to off](https://community.cloudflare.com/t/ssl-stapling-ignored-error-issuer-certificate-not-found/372982/2). Then, comment out `Listen 80`.

### ECDSA vs RSA
In case the primary edge certificate uses RSA, switch to ECDSA by setting certificate authority to `lets_encrypt` via [API call](https://community.cloudflare.com/t/expired-letsencrypt-root-certificate/311185/16).

### WAF
To add additional rules to nG-SetEnvIf, combine them into a Custom Rule for CF’s free-tier WAF. Doing so not only takes advantage of the non-[backtracking](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) algorithm of [RE2](https://blog.cloudflare.com/making-the-waf-40-faster/) (as opposed to [PCRE](https://swtch.com/~rsc/regexp/regexp1.html) used in httpd), but streamlines maintenance when upgrading nG-SetEnvIf.

### URL normalisation
Depending on your specific settings, [CF’s URL normalisation](https://developers.cloudflare.com/rules/normalization/settings/) can take over some of the functionality of nG-SetEnvIf.