# Homepage Collections Widget
This component displays a grid of Material Design cards showing four randomly selected collections from Collection Discovery. The template shows a portion of the collection's header image, the collection name, and, in a tooltip, the collection description. A button shows at the end leading to the collection root page (which for us is actually a sub-collection of the root "collection lobby").
![Rendered collectionswidget](../../../../readme-files/collectionswidget.jpg)
This component is imported into our [landing-page component](../landing-page/).

## Services
The component retrieves a JSON array containing collection data that is generated and stored via Library Open Workflows. The component uses a service, [CachedHttpService](../services/cached-http.service.ts), to retrieve the data and cache it in browser LocalStorage. 

To select a randomized set for display, the component uses a service called [ArrayUtilsService](../services/array-utils.service.ts).

## Adapting this component
Some values are supplied via our VIEW_CONSTANTS import. Other institutions should remove this import and substitute explicit values as desired.

The main thing to consider if you adapt this component is how you will supply the JSON object.

This widget retrieves the JSON dynamically, which allows it to automatically adjust to changes in our collections. Alternatively, you could create a static JSON object and store it in the component directory. [View an example](https://gist.github.com/jkarlsen/83af377596febca42f2e7c8e44c3306d) of a such a file using the structure found in this component.

If you used a static file you'd need to make the following changes:

* Add *signal* to the first import from @angular/core
* Remove the *toSignal* and *map* imports (they won't be used)
* Remove the *CachedHttpService* import and the line `private cachedHttp = inject(CachedHttpService);`
* import the static JSON object. If you saved the object in the component directory as collections.ts, and you used the constant name *CollectionsData*, then you would use the following:
`import { CollectionsData } from './collections';`
* remove the block beginning *collections.toSignal(*...
* replace it with e.g.: 
```
collections = signal<CollectionItem[]>(
    this.arrayUtils.shuffle([...CollectionsData]).slice(0, 4)
);
```