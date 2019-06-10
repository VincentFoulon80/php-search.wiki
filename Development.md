# Create your own Tokenizers

The only thing you need to do when you want to create a Tokenizer is implementing the TokenizerInterface.

You'll have to create a function `tokenize` where you'll have an array of tokens as parameters, and you'll need to return another array with these same tokens after treatment.
You can take a look at some already existing Tokenizers bundled with this engine :
[WhiteSpaceTokenizer](https://github.com/VincentFoulon80/php-search/blob/master/Tokenizers/WhiteSpaceTokenizer.php), [LowerCaseTokenizer](https://github.com/VincentFoulon80/php-search/blob/master/Tokenizers/LowerCaseTokenizer.php), [TrimPunctuationTokenizer](https://github.com/VincentFoulon80/php-search/blob/master/Tokenizers/TrimPunctuationTokenizer.php)...  
[(Full list)](https://github.com/VincentFoulon80/php-search/tree/master/Tokenizers)