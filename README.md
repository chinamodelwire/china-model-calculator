# China Model Calculator

A free, no-signup calculator for comparing what a real agent workload costs across 23 Chinese LLM APIs — including cached-token pricing, which is where the expensive mistakes hide. Picking by list input price alone can be off by orders of magnitude once cache hits (or zero cache hits) enter the picture; this tool exists to catch that before you deploy.

**Use it in one minute:** open https://chinamodelwire.github.io/china-model-calculator , enter your workload (input/output tokens, cache-hit share, calls per month), and compare the monthly cost per model side by side. No account, nothing to install. To run it locally, clone this repo and open `index.html` in a browser.

Coverage: 23 Chinese LLM APIs, with prices checked against official pricing pages (see `models-2026-12-17.csv` for the dated snapshot in this repo). Prices change; the date on the data matters more than the third decimal.

## Gateway discount watch (checked 2026-12-18)

Notes from checking B.AI gateway pricing against official prices:

- B.AI standard prices are approximately the official prices. We do not claim a resale markup.
- Some gateway discounts run on site-wide shared quotas. Per B.AI's promo docs, a request over quota "is billed at the regular price", and discounts can change without notice — so a discounted rate you see today is not a rate you can budget on.
- As of our Dec 15 check, the older DeepSeek 1017 build carried a discount on the gateway while the newer 1214 build was at standard price. Which build a discount applies to matters as much as the discount itself.
- Open question, not an assertion: how cache-write tokens are billed on the gateway is something we have not verified yet.

Sources: https://docs.b.ai/llmservice/promotions-and-pricing-notices/ and the B.AI pricing page.

## Who makes this

China Model Wire tracks Chinese model versions and API pricing. Corrections welcome — open an issue if a price or model version here looks wrong.
