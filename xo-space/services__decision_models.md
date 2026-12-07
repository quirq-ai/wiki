<!-- quirq-wiki-generated repo=xo-space dir=services/decision_models -->

# xo-space / services/decision_models

Source: [services/decision_models](https://github.com/quirq-ai/xo-space/tree/main/services/decision_models) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Decision models behind one interface: Levanto Sage and TypeSafe Jev. Functions: `provider`,
`ask`.

[`services/decision_models/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/decision_models/__init__.py) · code · 2691 bytes

### interface.py

What every decision model speaks: the questions, the answers and the :class:Provider each
provider package exposes as `PROVIDER`. Classes: `Choice`, `Tags`, `Answer`, `Result`,
`Ask`, `Provider`. Functions: `kind_of`, `failed`, `applies_from`.

[`services/decision_models/interface.py`](https://github.com/quirq-ai/xo-space/blob/main/services/decision_models/interface.py) · code · 2742 bytes

### keys.py

Decision-model API keys: `/secrets/router.env` (design §0.81, ch 17 §2.6). Functions:
`path`, `read`, `write`.

[`services/decision_models/keys.py`](https://github.com/quirq-ai/xo-space/blob/main/services/decision_models/keys.py) · code · 1803 bytes

### transport.py

The one HTTP call every provider client makes: read the provider's key from `router.env`
(per call, so connecting it takes effect at once), POST JSON with it as a bearer token, and
turn what came back into a :class:Reply. Classes: `Reply`. Functions: `post`.

[`services/decision_models/transport.py`](https://github.com/quirq-ai/xo-space/blob/main/services/decision_models/transport.py) · code · 2140 bytes

_Generated 2026-12-07 17:41 UTC from `main`._
