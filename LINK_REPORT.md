# External-link report

Checked on 19 July 2026 using full HTTPS requests with redirects enabled. Publisher services that block automated visitors are identified separately rather than labeled broken.

## Summary

- **Conclusive broken links:** none found.
- **Redirected link:** the Theoretical Economics paper URL redirects twice to the Econometric Society’s current article page.
- **Automation-restricted links:** ACM returned `403 Forbidden`; IEEE returned `202 Accepted` with an automated-visitor challenge. Both destinations appear valid, and the ACM DOI/title was independently confirmed through the Crossref DOI registry.
- **HTTP link upgraded:** the source site used `http://yichun.weebly.com/`. It does not redirect automatically, but its HTTPS version works and is used throughout the migrated site.

## Results

| Destination | Source URL / purpose | Result | Final destination or note |
|---|---|---:|---|
| Direct Implementation with Evidence | `https://econtheory.org/ojs/index.php/te/article/view/20240783` | 200 after 2 redirects | `https://www.econometricsociety.org/publications/theoretical-economics/2024/05/13/Direct-implementation-with-evidence` |
| Yi-Chun Chen | `http://yichun.weebly.com/` | 200, no redirect | Insecure source URL; migrated link uses tested `https://yichun.weebly.com/` (200) |
| Yifei Sun | `https://sunyifei.weebly.com/` | 200 | Unchanged |
| Correlated equilibrium implementation | `https://dl.acm.org/doi/10.1145/3736252.3742653` | 403 to automated check | DOI `10.1145/3736252.3742653` and exact title confirmed by Crossref; not classified as broken |
| Transactive Energy Market Framework | `https://ieeexplore.ieee.org/document/9388941` | 202 | IEEE automated-visitor challenge; not classified as broken |
| Jianguo Wang | `https://jianguowang.weebly.com/` | 200 | Unchanged |
| CV | `https://drive.google.com/file/d/1w7sxZJsSeeOi9BboqRI8Y5lOgFFC_05R/view?usp=sharing` | 200 | Google Drive viewer loads; confirm public sharing manually before launch |
| Implementation with Uncertain Evidence | `https://arxiv.org/abs/2209.10741` | 200 | Unchanged |
| SWUFE talk video | `https://www.youtube.com/watch?v=2pQqYRKqpRU` | 200 | Unchanged |
| Flickr portfolio | `https://www.flickr.com/photos/soumen08/` | 200 | Unchanged |
| Bramhiny Kite (Shadows) | `https://www.flickr.com/photos/soumen08/47172431521/in/dateposted-public/` | 200 | Unchanged |
| Small Blue Kingfisher | `https://www.flickr.com/photos/soumen08/47172433231/in/dateposted-public/` | 200 | Unchanged |
| Misty Mornings | `https://www.flickr.com/photos/soumen08/46258293825/in/dateposted-public/` | 200 | Unchanged |
| Email | `mailto:banerjee.soumen@u.nus.edu` | Syntax only | Address recovered from the source page’s protected email link; delivery was not tested |

## Recommendation before publishing

Open the CV, ACM, and IEEE links once in a normal signed-out browser. Automated status checks cannot confirm the CV’s sharing permissions or fully load the publisher challenge pages.
