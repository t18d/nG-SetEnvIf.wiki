## Post-quantum KEM
```bash
# Requires ninja_build and cmake
mkdir ~/oqs/ && cd ~/oqs/
git clone --depth=1 https://github.com/open-quantum-safe/liboqs.git
cd liboqs
mkdir build && cd build
cmake -GNinja .. -DCMAKE_INSTALL_PREFIX=./oqs 
ninja
ninja install

git clone --depth=1 https://github.com/open-quantum-safe/oqs-provider/
cd oqs-provider
export liboqs_DIR=~/oqs/liboqs/build/oqs/
cmake -S . -B _build && cmake --build _build && ctest --test-dir _build && cmake --install _build
```

and activate [oqs-provider](https://github.com/open-quantum-safe/oqs-provider/blob/main/USAGE.md#configuration-file) and [KEM](https://github.com/open-quantum-safe/oqs-provider/blob/main/USAGE.md#configuration-parameter). Finally,

```ApacheConf
SSLOpenSSLConfCmd Curves x25519_kyber768:x25519:P-256:P-384
```

## URL normalisation 
Since 8.3.3, nG-SetEnvIf no longer checks percent-encoded versions of RFC 3986‘s unreserved characters when doing so can lead to excessive backtracking. A reverse proxy that implements URL normalisation (_eg_ [Cloudflare](https://developers.cloudflare.com/rules/normalization/how-it-works/#rfc-3986-normalization)) is able to mitigate this particular risk much more thoroughly.

## AI crawlers
Start with [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt). If a bot ignores `robots.txt`, move it to nG-SetEnvIf under `[USER AGENT]`.

## Spam emails
The best defence against spammers is [JS obfuscation](https://spencermortensen.com/articles/email-obfuscation/#text-xor), which also offers better UX than contact form.

## Wordpress
### Disable `mod_rewrite` altogether
Having ported the firewall to `mod_setenvif`, it is possible to also dispense with any remaining rewrite rules. Follow these steps:

1. Using `mod_rewrite` for [permalink settings](https://glennmessersmith.com/pages/wphtaccess.html) is a [relic](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#fallbackresource) from httpd 2.2. The same effect can now be achieved with `mod_dir`:
```ApacheConf
# This still takes precedence over nG-SetEnvIf.
SetEnvIf Authorization .+ HTTP_AUTHORIZATION=$0
FallbackResource /index.php
```

2. Rules for access control can switch to using `mod_setenvif` or Cloudflare’s free-tier WAF.

### Rate-limit 404s
nG [deals in 403s](https://github.com/t18d/nG-SetEnvIf/blob/6f14cbf1353c7bf8fc9ea580490e0f3d997c056d/8G-SetEnvIf#L163). To fend off excessive 404s, use Wordfence. For best performance, opt out of ‘extended protection’.

## Cloudflare
Whether used primarily for [page caching](https://gist.github.com/isaumya/af10e4855ac83156cc210b7148135fa2) or DDoS mitigation, Cloudflare can complement the functionality of nG-SetEnvIf.

### Cipher suites
An adaptation of CF’s [Match on origin](https://developers.cloudflare.com/ssl/reference/cipher-suites/matching-on-origin/) recipe:

```ApacheConf
SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLProxyProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLOpenSSLConfCmd Curves x25519_kyber768:x25519:P-256:P-384
SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
SSLProxyCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
SSLHonorCipherOrder on
```

### Origin pulls
To stop requests circumventing CF proxy, configure httpd for Authenticated Origin Pulls. For best performance, choose the ECC version of private key for origin CA certificate, opt out of root certificate, and [set SSLUseStapling to off](https://community.cloudflare.com/t/ssl-stapling-ignored-error-issuer-certificate-not-found/372982/2). Then, comment out `Listen 80`.

### ECDSA vs RSA
In case the primary edge certificate uses RSA, switch to ECDSA by setting certificate authority to `lets_encrypt` via [API call](https://community.cloudflare.com/t/expired-letsencrypt-root-certificate/311185/16).

### WAF
To add additional rules to nG-SetEnvIf, combine them into a Custom Rule for CF’s free-tier WAF. Doing so not only takes advantage of the non-[backtracking](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) algorithm of [RE2](https://blog.cloudflare.com/making-the-waf-40-faster/) (as opposed to [PCRE](https://swtch.com/~rsc/regexp/regexp1.html) used in httpd), but streamlines maintenance when upgrading nG-SetEnvIf.

### Extra normalisation
Cloudflare performs [extra URL normalisation](https://developers.cloudflare.com/rules/normalization/how-it-works/#cloudflare-normalization) that takes place before httpd's [MergeSlashes](https://httpd.apache.org/docs/2.4/mod/core.html#mergeslashes).