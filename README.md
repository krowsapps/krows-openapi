# Krows API, described

`openapi.json` is the whole [Krows API](https://developers.krows.app/api/) in OpenAPI 3.1: every route, field, value and error. It is the same file that makes the documentation and the official libraries, and it is checked against what the API really answers.

The latest one is always at https://developers.krows.app/openapi.json

## What to do with it

- **Try the API.** Import it in Postman, Insomnia or Bruno and put your key as a bearer token.
- **Make a library for your language.** For example, with [OpenAPI Generator](https://openapi-generator.tech):

  ```bash
  npx @openapitools/openapi-generator-cli generate -i openapi.json -g java -o krows-java
  ```

- **Give it to an assistant.** For a lighter version, use https://developers.krows.app/llms-full.txt

For JavaScript and Python there are official libraries: [krows-node](https://github.com/krowsapps/krows-node) and [krows-python](https://github.com/krowsapps/krows-python).

## Changes

The version is a date and goes in `info.version`. New fields, routes and events can appear without changing it, so ignore what you don't know. Anything that could break your program comes with a new date, and is told first in the [changelog](https://developers.krows.app/changelog/).
