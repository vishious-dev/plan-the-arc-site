# Plan the Arc

The "under construction" page for the Plan the Arc domain. One static page (`index.html`) with its fonts in `fonts/`.

## Publishing on GitHub Pages

1. Repo › Settings › Pages › Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. Add a file named `CNAME` containing just the domain.
3. At the domain registrar, add these DNS records:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | `<github-user>.github.io` |

4. Once the DNS check passes in Settings › Pages, tick **Enforce HTTPS**.
