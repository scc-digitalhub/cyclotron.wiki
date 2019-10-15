The Deck.gl Widget wraps [Deck.gl](https://deck.gl/#/) to create a stack of visual layers, usually representing geographical data. The following table illustrates the configuration properties available.

Property                   | JSON Key             | Description
-------------------------- | -------------------- | --------------
Data Source                | dataSource           | Name of the Data Source providing data for one layer
View State                 | viewState            | `viewState` property (see [docs](https://deck.gl/#/documentation/deckgl-api-reference/deck?section=views-array-)). Zoom defaults to 0.
Additional Deck Properties | additionalDeckProps  | Additional supported Deck properties (e.g. `getTooltip`). See https://deck.gl/#/documentation/deckgl-api-reference/deck
Layers                     | layers               | Deck layers

### Layers
Layers property defines a set of transparent overlays, each one representing a data collection that will be added to the deck. Layers can be interactive if the appropriate event (e.g. on click, on hover, on drag) handlers are configured (see [Adding interactivity](https://deck.gl/#/documentation/developer-guide/adding-interactivity)).

Deck.gl provides several layer types. The widget currently supports all the [Core Layers](https://deck.gl/#/documentation/deckgl-api-reference/layers/overview).

Property                 | JSON Key         | Default | Description
------------------------ | ---------------- | ------- | --------------
**Type**                 | **type**         |         | Layer type (required)
Configuration Properties | configProperties |         | Object
Use Data Source          | useDataSource    | false   | Use the Data Source to provide data for this layer (alternative to `data` property). The data will be used for the first layer found with this property set to true.

## Examples
