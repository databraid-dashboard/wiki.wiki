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

### object(Document)
**_type_** -	TYPE_UNSPECIFIED	The content type is not specified.
	PLAIN_TEXT		Plain text
	HTML			HTML

**_language_** - The language of the document (if not specified, the language is automatically detected). Both ISO and BCP-47 language codes are accepted. Language Support lists currently supported languages for each API method.

**_content_** - The content of the input in string format.

### enum(EncodingType)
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

### object(Sentiment)
**_magnitude_** - A non-negative number in the [0, +inf) range, which represents the absolute magnitude of sentiment regardless of score (positive or negative).

**_score_** - Sentiment score between -1.0 (negative sentiment) and 1.0 (positive sentiment).

### array(Sentences)
The sentiment for all the sentences in the document.

### object(TextSpan)
**_content_** - The content of the output text.

**_beginOffset_** - The API calculates the beginning offset of the content in the original document according to the EncodingType specified in the API request. (**Not useful to us?)

### object(Sentiment)
See above (for individual sentences instead of the whole document though)


## Client Setup
1. Create an account with Google Cloud Platform (enter personal info. including billing)
2. Create a project in your account
3. Enable the Cloud Natural Language API
  * API Manager → Library → ‘Natural Language API’ → ‘Enable API’
4. Authenticate to the Cloud Natural Language API service from your code
  * You should obtain:
    * Service account key file (in JSON) 
      * API Manager → Credentials → ‘Create Credentials’ → Service account key
        * Service account key: Instead of having a simple API key pop-up on your screen to copy and paste, using a service account gives you a JSON file that you have to save immediately to the machine that the application is running on. This is the identity file to authenticate your application from your computer/server.
      * GOOGLE_APPLICATION_CREDENTIALS environment variable
        * `export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service_account.json`
5. Authenticate to your service account
  * `gcloud auth activate-service-account --key-file=service-account-key-file`