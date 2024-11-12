## The ‘\\\\’ problem 
A major difference between `mod_setenvif` and `mod_rewrite` lies in how they deal with multiple backslashes in regex.

`mod_rewrite` has its own parser (‘[what an inclined parser](https://github.com/apache/httpd/blob/201d732767aa6ff022a06f450ee4f77f8560f421/modules/mappers/mod_rewrite.c#L2844)’!):
```C
    /*
     * determine second argument
     */
    quote = (*str == '"' || *str == '\'') ? *str++ : '\0';
    *a2 = str;

    for (; *str; ++str) {
        if ((apr_isspace(*str) && !quote) || (*str == quote)) {
            break;
        }
        if (*str == '\\' && apr_isspace(str[1])) {
            ++str;
            continue;
        }
    }
```
`mod_setenvif`, by contrast, relies on `ap_getword_conf`, which [strips out every other backslash](https://github.com/apache/httpd/blob/201d732767aa6ff022a06f450ee4f77f8560f421/server/util.c#L865):
```C
    for (i = 0; i < len; ++i) {
        if (start[i] == '\\' && (start[i + 1] == '\\'
                                 || (quote && start[i + 1] == quote)))
            *resp++ = start[++i];
        else
            *resp++ = start[i];
    }
```
To counter this effect, nG-SetEnvIf uses more backslashes than upstream.

## Catastrophic backtracking
Each rule has been run through [RegexStaticAnalysis](https://github.com/NicolaasWeideman/RegexStaticAnalysis) and v5.1.0 of [ReDoS Detector](https://github.com/tjenkinson/redos-detector) and, where necessary, refactored to avoid catastrophic backtracking.

See further [SoK: A Literature and Engineering Review of Regular Expression Denial of Service](https://arxiv.org/abs/2406.11618).

## `Host` header
An addition to upstream is the rule blocking blank or IP-based `Host` request headers.

See further [The importance of name-based virtual hosts](https://utcc.utoronto.ca/~cks/space/blog/web/NameBasedVirtualHostsImportance).