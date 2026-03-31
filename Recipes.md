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

SSLOpenSSLConfCmd Curves X25519MLKEM768:x25519:P-256:P-384

```

For nginx, see Cloudflare’s [PQC support](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) page.

See also djb’s application-independent [PQConnect](https://www.pqconnect.net/).

## PGO
### PHP

[Template](https://bugs.php.net/bug.php?id=73111)

```sh

make prof-gen
sapi/cgi/php-cgi -T 100 /path/to/index.php 'pagename=uri/path/to/page' >/dev/null
make prof-clean
make prof-use && make install

```

### MySQL

[MTR training build](https://amperecomputing.com/tuning-guides/mysql-tuning-guide)

> [!NOTE]
> The upstream binary release for MySQL 9.7.0 is now built using PGO.

## URL normalisation 
Since 8.3.3, nG-SetEnvIf no longer checks percent-encoded versions of RFC 3986‘s unreserved characters when doing so can lead to excessive backtracking. A reverse proxy that implements URL normalisation (_eg_ [Cloudflare](https://developers.cloudflare.com/rules/normalization/how-it-works/#rfc-3986-normalization)) is able to mitigate this particular risk much more thoroughly.

## AI crawlers
Start with [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt). If a bot ignores `robots.txt`, move it to nG-SetEnvIf under `map $http_user_agent` or `[USER AGENT]` (but see [Cloudflare](#waf)).

If a bot pollutes your logs with repeated requests despite being blocked, they can be silenced using the following method:

```Nginx

# nginx
if ($http_user_agent ~ facebook) {
    access_log off;
    return 444;
}

```

```ApacheConf

# Apache
SetEnvIf User-Agent facebook dontlog
CustomLog "logs/access_log" common env=!dontlog

```

## Spam emails
The most effective defence against spammers is [JS obfuscation](https://spencermortensen.com/articles/email-obfuscation/#text-xor), which also offers better UX than contact form.

## Wordpress
### Disable `mod_rewrite` (Apache)
Having ported the firewall to `mod_setenvif`, it is possible to also dispense with any remaining rewrite rules. Follow these steps:

1. Using `mod_rewrite` for [permalink settings](https://glennmessersmith.com/pages/wphtaccess.html) is a [relic](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#fallbackresource) from httpd 2.2. The same effect can now be achieved with `mod_dir`:

```ApacheConf

SetEnvIf Authorization .+ HTTP_AUTHORIZATION=$0
FallbackResource /index.php

```

2. Rules for access control can switch to using `mod_setenvif` or Cloudflare’s free-tier WAF.

### Rate-limit 404s
The best way to stem excessive 404s is to use Wordfence.

> [!NOTE]
> nginx’s ngx_http_limit_req_module provides similar, but more rudimentary, capabilities.

## SELinux

[A Practical Guide](https://blog.hofstede.it/selinux-a-practical-guide-for-fedora-and-rhel/)

[NGINX SELinux Reference](https://www.getpagespeed.com/server-setup/nginx/nginx-selinux-configuration)

[How to Secure a WordPress Installation](https://oneuptime.com/blog/post/2026-03-04-secure-wordpress-selinux-rhel/view)

> [!TIP]
> If you’ve compiled your own server or PHP under a prefix (_eg_ for [PGO](#PGO)), use [Fedora’s policy](https://github.com/fedora-selinux/selinux-policy/blob/rawhide/policy/modules/contrib/apache.fc) as a model to craft your own rules for process/file types.

## Cloudflare
Whether used primarily for [page caching](https://gist.github.com/isaumya/af10e4855ac83156cc210b7148135fa2) or DDoS mitigation, Cloudflare can complement the functionality of nG-SetEnvIf.

### Cipher suites (Apache)
An adaptation of CF’s [snippet for nginx](https://developers.cloudflare.com/ssl/reference/cipher-suites/matching-on-origin/):

```ApacheConf

SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLProxyProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLOpenSSLConfCmd Curves X25519MLKEM768:x25519:P-256:P-384
SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
SSLProxyCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
SSLHonorCipherOrder on

```

### ECDSA vs RSA
In case the primary edge certificate uses the slower RSA, switch to ECDSA by setting certificate authority to `lets_encrypt` via [API call](https://community.cloudflare.com/t/expired-letsencrypt-root-certificate/311185/16).

### Origin CA certificate
CF’s [origin CA certificate](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) is a ‘domain-specific’ certificate for the origin that offers [better performance and reduced bandwidth consumption](https://blog.cloudflare.com/cloudflare-ca-encryption-origin/#5-optimized-certificates-increase-performance-and-reduce-origin-bandwidth-consumption). It’s a good move once you’ve determined your origin server will always sit behind edge servers.

Pick the ECC version for the same reason [as above](#ecdsa-vs-rsa).

> [!TIP]
> Your other servers/virtual hosts that aren’t proxied by CF still require certificates issued by a public CA and full-chain PEM files. You can automate the renewal of these with certbot.

### Authenticated origin pulls
CF’s authenticated origin pulls are a form of mutual TLS. A similar effect can be easily achieved with a [catch-all server](https://nginx.org/en/docs/http/server_names.html#:~:text=catch%2Dall%20server) to save the extra trip during handshake:

```Nginx

# nginx
server {
    listen      443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name  _;
    …
    return       444;
}

```

### WAF
The best way to extend nG-SetEnvIf is to set up a Custom Rule in CF’s free-tier WAF. Doing so not only allows you to take advantage of the non-[backtracking](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) algorithm of [RE2](https://blog.cloudflare.com/making-the-waf-40-faster/) (as opposed to [PCRE](https://swtch.com/~rsc/regexp/regexp1.html)), but also means you don’t have to keep track of your patch every time you upgrade nG-SetEnvIf.

### Extra normalisation
Note that Cloudflare performs [extra URL normalisation](https://developers.cloudflare.com/rules/normalization/how-it-works/#cloudflare-normalization).