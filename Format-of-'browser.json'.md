The file `browser.json` MUST be a valid JSON object.
#Metadata
Under the base object, metadata properties MAY be set. These properties may include:
 - `version`
 - `lastUpdated`

##Browsers
Under the main object, there MUST be an array under the key `browsers`, containing multiple browser definitions.

## Browser definition objects
The browser definition objects MUST have the following properties:

     interface BrowserDefinition {
        attribute String name,
        attribute String mfr,
        attribute PatternRule[] patternRules,
        attribute ParseRule[] parseRules
    }

### ParseRule Objects
There are many different kinds of `ParseRule`s.

    enum UATarget {
        RAW,
        NAME,
        VERSION,
        DETAILS
    }

#### Key/Value `ParseRule`

    interface TokenProductParseRule : ParseRule {
        attribute int token,
        attribute String key,
        attribute UATarget target
    }

In this, `token` is the parsed UA token to search in, starting from 0. Negative numbers represent are counted from the end of the token list. `key` is the key to store the data under. `target` is an attribute of the parsed UA token to search in. For example:

    {
        token: 2,
        key: "browser.version",
        target: "version"
    }

Will take the 'version' field of the second token and store it under `browser.version`.

#### Regex `ParseRule`
When the simple moving of data doesn't do what you need, you can fix it with regular expressions.

    interface RegexParseRule : ParseRule {
        attribute int token,
        optional attribute UATarget target = RAW,
        attribute String regex,
        attribute Dictionary groups
    }

In this model, `token` is the token to apply the regular expression to, and `target` is the field of the token to do so to (if not set, it defaults to `RAW`). `regex` is the regular expression (for Java; remember to double-escape stuff, because JSON strings also require backslash-escaping), and `groups` controls how the data is stored.

In contrast to other rules, which can only set one k/v pair at a time, a `RegexParseRule` can set as many as required. To use this, you must use [named groups](https://blogs.oracle.com/xuemingshen/entry/named_capturing_group_in_jdk7) in your expression. In the dictionary `groups`, there are multiple ways to control how the named groups are stored. The simplest is:

    (String group) : (String key)

Simply, the text (or null) matched under named group `group` will be stored under `key`. This statement can also be expressed like this:

    (String group) : {
        attribute String key
    }

However, by expressing it the second way, you can insert transformers:

    (String group) : {
        attribute String key,
        optional attribute StringTransformation[] transform
    }

StringTransformation is defined as:

    interface StringTransformation {
        attribute String action
    }

Currently, there's only one one `StringTransformation` supported, but it's pretty useful:

    interface StringReplaceTransformation : StringTransformation {
        attribute String action = "replace",
        attribute String from,
        attribute String to
    }

Simply put, it replaces each match of `from` with `to`. For clarification, `action` MUST be set to `"replace"`.

#### Static `ParseRule`
In contrast to the rues above, that manipulate the data stored in UA tokens, a static parse rule only sets a k/v pair to a certain value. These can be used to set data that was validated by the `PatternRule`s.

    interface StaticParseRule : ParseRule {
        attribute String key,
        attribute String value,
        optional attribute boolean safe = false
    }

Where `key` is the key to set and `value` contains the data to store. `safe` is unused.