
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

The solution to this is to pass a [`SourceSerializerFactory` function](https://elastic.github.io/elasticsearch-net/8.19.16/api/Elastic.Clients.Elasticsearch.ElasticsearchClientSettings.SourceSerializerFactory.html) when creating the `ElasticsearchClientSettings`.  The key is that this allows us to set the serializer's [`JsonSerializerOptions::PropertyNamingPolicy`](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonnamingpolicy?view=net-8.0).

This is done via `NciElasticsearchClientSettingsFactory::Create()` in the `NCI.OCPL.Api.Common` project.  (A corresponding `TestingElasticsearchClientSettingsFactory` class is provided in `NCI.OCPL.Api.Common.Testing` for use in tests.)

**Note:** `JsonPropertyName` overrides naming policies and therefore cannot be used for name overrides as it would affect both directions.


## Other Deserialization

Most other deserialization use cases are handled via custom [`JsonConverter<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.serialization.jsonconverter-1?view=net-8.0) implementations.



### Additional Information

- [JsonSerialization overview](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview)
- [JsonNamingPolicy](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonnamingpolicy?view=net-8.0)
