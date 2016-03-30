To write a plugin, you need a `manifest.json` file in its root directory. That file should be formatted like so:

    {
        name: String,
        version: Version,
        description: String,
        permissions: {
            required: [String],
            optional: [String],
        },
        scripts: [Path],
        storage: [{}],
        gitRepo: URL,
        author: String
    }
### Name attribute
### Version attribute
### Description attribute
### Permissions attribute
### Scripts attribute
### Storage attribute
### GitRepo attribute
### Author attribute