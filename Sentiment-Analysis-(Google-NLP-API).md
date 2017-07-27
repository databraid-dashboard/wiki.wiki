## HTTP Request
`POST https://language.googleapis.com/v1beta2/documents:analyzeSentiment`


## Request Body

```javascript
{
    "document": {
        "type": enum(Type),	→ object(Document)
  	"language": string,
  	"content": string,
    },
    "encodingType": UTF...,	→ enum(EncodingType)
}
```

#### object(Document)
**_type_** -	TYPE_UNSPECIFIED	The content type is not specified.
	PLAIN_TEXT		Plain text
	HTML			HTML

**_language_** - The language of the document (if not specified, the language is automatically detected). Both ISO and BCP-47 language codes are accepted. Language Support lists currently supported languages for each API method.

**_content_** - The content of the input in string format.

#### enum(EncodingType)
The encoding type used by the API to calculate sentence offsets for the sentence sentiment. If EncodingType is not specified, encoding-dependent information (such as beginOffset) will be set at -1.


## Response Body

```javascript
{
    "documentSentiment": {	        → object(Sentiment)
        "magnitude": number,
  	"score": number,
    },
    "language": string,
    "sentences": [	                → array(Sentences)
        {
            "text": {		        → object(TextSpan)
                "content": string,
  		"beginOffset": number,
  	    },
 	    "sentiment": {		→ object(Sentiment)
    		"magnitude": number,
  		"score": number,
  	    },
    	}
    ],
}
```

#### object(Sentiment)
**_magnitude_** - A non-negative number in the [0, +inf) range, which represents the absolute magnitude of sentiment regardless of score (positive or negative).

**_score_** - Sentiment score between -1.0 (negative sentiment) and 1.0 (positive sentiment).

#### array(Sentences)
The sentiment for all the sentences in the document.

#### object(TextSpan)
**_content_** - The content of the output text.

**_beginOffset_** - The API calculates the beginning offset of the content in the original document according to the EncodingType specified in the API request. (**Not useful to us?)

#### object(Sentiment)
See above (for individual sentences instead of the whole document though)
