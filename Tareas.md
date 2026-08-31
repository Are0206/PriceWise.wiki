## Pitch (borrador)

¿A quién no le ha pasado que compra un producto en un supermercado y, días después, lo encuentra exactamente igual en otro lugar a un precio mucho más bajo? En ese momento uno piensa: "Si hubiera sabido antes, lo habría comprado allí y me habría ahorrado dinero." Este problema ocurre porque la información de precios está dispersa entre diferentes supermercados.

Comparar precios entre supermercados hoy es lento y manual, cada super tiene su propia web/app, así que el usuario debe revisar varias por separado para saber dónde le conviene comprar. No existe forma centralizada de comparar el costo de una lista de compras completa entre supermercados, lo que hace que muchas personas paguen más de lo necesario.

Es por eso que en nuestro equipo conformado por Juan Diego Cortés (Scrum Master), Santiago Arellano, Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño hemos creado **PriceWise**. Una app web donde el usuario busca productos, arma su lista de compras y PriceWise calcula automáticamente en qué supermercado le sale más barata toda la lista, no producto por producto, sino la compra completa. Incluye comparación de precios, visualización de productos y recomendación del supermercado más económico.

Status del proyecto: Fase de análisis y especificación cerrada, Vision Board, público objetivo, priorización MoSCoW y requisitos funcionales (36, con criterios medibles) ya documentados en la wiki. Arquitectura discutida (implementación en Django). Arrancando Sprint 1: desarrollo del MVP con Scrum.


## Retrospective
 
#### What should we continue doing?
 
- Writing every requirement with the formal MoSCoW + Shall/Should/Could/Won't template before touching code — it kept Sprint 1 scope unambiguous.
- One branch and one pull request per requirement, with a clear "Closes #N" link and a short test plan in the PR description.
- Reviewing and merging through pull requests instead of pushing straight to a shared branch.
#### What should we start doing?
 
- Writing automated tests for the `shopping_lists` and `core` apps — right now only the `products` app has real test coverage.
- Merging every feature branch into `develop` first, and only ever promoting `develop` → `main` as its own separate step. Twice this sprint a feature branch got merged straight into `main`, which left `main` and `develop` out of sync.
- A quick heads-up in the team chat before merging a branch that touches shared files (templates, `urls.py`) — most of this sprint's merge conflicts came from two people editing the same file without knowing.
#### What should we stop doing?
 
- Reusing an existing GitHub issue for a different requirement than the one it was created for (issue #8 started as "recommend cheapest product" and was silently repurposed into "recommend cheapest supermarket"). It breaks traceability between the spec and the tracker.
- Merging PRs into `main` directly — issues linked with "Closes #N" only auto-close when merged into the repository's default branch, so issues stayed open on GitHub even after the feature was actually done in `develop`.

#### Sprint 2 update

`main` fell 9 commits behind `develop` again this sprint (RF-12, RF-14, RF-24 all landed only on `develop`) — the exact same "stop doing" item from above happened again. Re-synced both branches; the fix needs to become a habit, not a one-off cleanup.