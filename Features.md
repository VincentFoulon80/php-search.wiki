# Feature list

- Fully Customizable [schema and configuration](https://github.com/VincentFoulon80/php-search/wiki/Configuration#basic-configuration)
- Indexing StdClass or array following your schemas
- Scoring of your results, with customizable score boost for each field in your schema
- [Tokenization](https://en.wikipedia.org/wiki/Lexical_analysis#Tokenization) of the data, with [ready-to-use tokenizers](https://github.com/VincentFoulon80/php-search/tree/master/Tokenizers)
- Stemming functionnality supporting 12 languages (Danish, Dutch, English, French, German, Italian, Norwegian, Portuguese, Romanian, Russian, Spanish and Swedish). [Huge thanks to Wamania with his stemming library](https://github.com/wamania/php-stemmer)
- [Faceting](https://en.wikipedia.org/wiki/Faceted_search) of your fields (based on your schema)
- Some [Fuzzy Search](https://en.wikipedia.org/wiki/Approximate_string_matching) with customizable cost
- A basic [Autocompletion](https://github.com/VincentFoulon80/php-search/wiki/Usage#autocomplete-search) system
- Some strong [caching system](https://en.wikipedia.org/wiki/Cache_(computing)) to improve performances of already performed queries ([You can still clear it at any time if needed](https://github.com/VincentFoulon80/php-search/wiki/Usage#clearing-the-cache))
- A simple [QueryBuilder](https://github.com/VincentFoulon80/php-search/wiki/Usage#using-querybuilder-and-querysegment-to-help-create-queries) to help you create queries faster with a more readable code
- Possibility to search exact values on specific fields, or do a regular search on them (see [QueryBuilder and QuerySegment](https://github.com/VincentFoulon80/php-search/wiki/Usage#using-querybuilder-and-querysegment-to-help-create-queries) for more informations.

# 1.0 TODO List
- Adding Tokenizers that filter stop words (like "the", "this", "a","in", etc...) **(DONE)**
- Connect results tokens so the engine can suggest similar documents **(DONE)**