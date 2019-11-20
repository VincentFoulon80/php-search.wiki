# Summary

- [Configuration](https://github.com/VincentFoulon80/php-search/wiki/Configuration)
    - [Basic Configuration](https://github.com/VincentFoulon80/php-search/wiki/Configuration#basic-configuration)
    - [Configuring the search engine](https://github.com/VincentFoulon80/php-search/wiki/Configuration#configuring-the-search-engine)
- [Usage](https://github.com/VincentFoulon80/php-search/wiki/Usage)
    - [Indexing documents](https://github.com/VincentFoulon80/php-search/wiki/Usage#indexing-documents)
    - [Searching through your documents](https://github.com/VincentFoulon80/php-search/wiki/Usage#searching-through-your-documents)
    - [Using QueryBuilder to help create queries](https://github.com/VincentFoulon80/php-search/wiki/Usage#using-querybuilder-to-help-create-queries)
    - [Autocomplete search](https://github.com/VincentFoulon80/php-search/wiki/Usage#autocomplete-search)
    - [Clearing the cache](https://github.com/VincentFoulon80/php-search/wiki/Usage#clearing-the-cache)
    - [Rebuilding the index](https://github.com/VincentFoulon80/php-search/wiki/Usage#rebuilding-the-index)
- [Troubleshooting](https://github.com/VincentFoulon80/php-search/wiki/Troubleshooting)
    - [v0.6](https://github.com/VincentFoulon80/php-search/wiki/Troubleshooting#v061)
- [Development](https://github.com/VincentFoulon80/php-search/wiki/Development)
    - [Create your own Tokenizers](https://github.com/VincentFoulon80/php-search/wiki/Development#create-your-own-tokenizers)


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
- A simple [QueryBuilder](https://github.com/VincentFoulon80/php-search/wiki/Usage#using-querybuilder-to-help-create-queries) to help you create queries faster with a more readable code

# Things to do
- Improve the search with AND / OR operands
- Allowing fields to be searched with "greater than" and "lesser than" conditions