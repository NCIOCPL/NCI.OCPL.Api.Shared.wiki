
**WIP:** This will all go into effect after the [Elasticsearch 8 update](https://github.com/NCIOCPL/NCI.OCPL.Api.Shared/issues/96)

## Overview

Different naming conventions are used as data moves from Elasticsearch database to the Web API front end.

For example, in Sitewide Search, the front end application makes use of the page title, a description, a link to the page, and the page type. These are stored in Elasticsearch using `snake_case` and presented to the front end application using `camelCase` (by default, the [.NET framework serializes to JSON using the property's exact name as it appears in code](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/customize-properties)).

Additionally, there are some "advanced" cases.

In the Sitewide Search example, the page description is retrieved from Elasticsearch as `metatag.description` and output to API's consumer as `contentType`. Depending on page being scraped, the Elasticsearch data may have the description as a single string, an array of string (sometimes nested in another array), or not at all.

In the case of the Glossary and Drug Dictionary APIs, the output can be polymorphic. ([Items in the `GlossaryTerm::Media` array may be either `Image` or `Video` objects](https://github.com/NCIOCPL/glossary-api/wiki/Glossary). Drug Dictionary results are an array of [`IDrugResource` objects, which are individually either `DrugAlias` or `DrugTerm` objects.](https://github.com/NCIOCPL/drug-dictionary-api/wiki/Drug-Dictionary-Object-Relationships))

So, serialization has to get "fancy."

## Converting from `snake_case`.

By default, when deserializing, .NET uses expects keys in the JSON to exactly match the property names.

Our convention for storing data in Elasticsearch is to use `snake_case`.

The solution to this is to pass a `SourceSerializerFactory` function when creating the `ElasticsearchClientSettings`.  This is done via `NciElasticsearchClientSettingsFactory::Create()` in the `NCI.OCPL.Api.Common` project.





---

`PascalCase` when performing JSON serialization. WebApis change this to `camelCase`. So, we need to get fancy.

Property names are stored in the Elasticsearch database using `snake_case` naming conventions.  The `NCI.OCPL.Api.Common` package accommodates this by overriding the serializer's property naming policy when creating the `ElasticsearchClient` instance.  (For unit tests, the `NCI.OCPL.Api.Common.Testing` package creates the `NciElasticsearchClientSettingsFactory` which provides the same functionality.)

For backwards compatibility, property names in the `relatedResources` and `media` arrays are presented to the end user with `PascalCase`.  For related resources, the property naming policy is overridden in `RelatedResourceJsonConverter::Write()`.  For media objects, it is overridden in `MediaJsonConverter::Write()`.  Both overrides are accomplished by removing the provided naming policy and letting .NET fall back to `PascalCase`.  (For whatever reason, the .NET framework does not provide an explicit native PascalCase policy.)

Example:
```json
    "relatedResources": [
        {
            "Type": "External",
            "Url": "https://www.cancer.gov/types/breast",
            "Text": "Breast Cancer"
        }
    ],
    "media": [
        {
            "Type": "Image",
            "ImageSources": [
                {
                    "Size": "original",
                    "Src": "https://nci-media-dev.cancer.gov/pdq/media/images/415520.jpg"
                },
                {
                    "Size": "571",
                    "Src": "https://nci-media-dev.cancer.gov/pdq/media/images/415520-571.jpg"
                },
                {
                    "Size": "750",
                    "Src": "https://nci-media-dev.cancer.gov/pdq/media/images/415520-750.jpg"
                }
            ],
            "Ref": "CDR0000415520",
            "Alt": "Drawing of female breast anatomy showing the lymph nodes, nipple, areola, chest wall, ribs, muscle, fatty tissue, lobe, ducts, and lobules.",
            "Caption": "Anatomy of the female breast. The nipple and areola are shown on the outside of the breast. The lymph nodes, lobes, lobules, ducts, and other parts of the inside of the breast are also shown."
        }
    ]
```

### Additional Information

- [JsonSerialization overview](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview)
- [JsonNamingPolicy](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonnamingpolicy?view=net-8.0)
