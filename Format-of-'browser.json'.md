The file `browser.json` is MUST be a valid JSON object.
#Metadata
Under the base object, metadata properties MAY be set. These properties may include:
 - `version`
 - `lastUpdated`

##Browsers
Under the main object, there MUST be an array under the key `browsers`, containing multiple browser definitions.

## Browser definition objects
The browser definition objects MUST have the following properties:

     interface BrowserDefinition {
        String name,
        String mfr,
        PatternRule[] patternRules,
        ParseRule[] parseRules
    }

### ParseRule Objects
There are many different kinds of ParseRule's.

    enum UATarget {
        RAW,
        NAME,
        VERSION,
        DETAILS
    }

#### Key/Value `ParseRule`

    interface TokenProductParseRule {
        int token,
        String key,
        UATarget target
    }

In this, `token` is the parsed UA token to search in, starting from 0. Negative numbers represent are counted from the end of the token list. `key` is the key to store the data under. `target` is an attribute of the parsed UA token to search in. For example:

    {
        token: 2,
        key: "browser.version",
        target: "version"
    }

Will take the 'version' field of the second token and store it under `browser.version`.

#### Static parse rule
In contrast to the rues above, that manipulate the data stored in UA tokens, a static parse rule only sets a k/v pair to a certain value. These can be used to set data that was validated by the `PatternRule`s.

    interface StaticParseRule {
        String key,
        String value,
        OPTIONAL boolean safe
    }

Where `key` is the key to set and `value` contains the data to store. `safe` is unused.