# The ‘\\\\’ problem 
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
        while (*strend && *strend != quote) {
            if (*strend == '\\' && strend[1] &&
                (strend[1] == quote || strend[1] == '\\')) {
                strend += 2;
            }
            else {
                ++strend;
            }
        }
```
To counter this effect, nG-SetEnvIf uses more backslashes than upstream.