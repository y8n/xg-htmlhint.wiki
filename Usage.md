You can learn how to use HTMLHint here.

## Cli

1. install & hint

        npm install htmlhint -g
        htmlhint -V
        htmlhint --help
        htmlhint test.html

2. results

           test.html
              L5 |    </head>
                      ^ <title> must be present in <head> tag. (title-require)
              L8 |    </body>
                      ^ Tag must be paired, missing: [ </div> ], start tag match failed [ <div> ] on line 7. (tag-pair)

        2 errors in 1 files

3. config rules

    search `.htmlhintrc` file in current directory and all parent directorys:

        htmlhint
        htmlhint test.html

    custom config file:

        htmlhint --config htmlhint.conf test.html

    custom rules:

        htmlhint --rules tag-pair,id-class-value=underline test.html

    Inline rules in `test.html`:

        <!--htmlhint tag-pair,id-class-value:underline -->
        <html>
        <head>
            ...

## Javascript with node

1. install

        npm install htmlhint --save

2. Hint your html code:

        var HTMLHint  = require("htmlhint").HTMLHint;
        var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});

## Javascript with browser

1. Download: [https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js](https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js)

2. Hint your html code:

        <script type="text/javascript" src="htmlhint.js"></script>
        <script type="text/javascript">
            var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});
        </script>

## About Rules

Read more about all rules: [Rules](Rules)

If rules is undefined, it will use default ruleset:
````json
{
    "tagname-lowercase": true,
    "attr-lowercase": true,
    "attr-value-double-quotes": true,
    "doctype-first": true,
    "tag-pair": true,
    "spec-char-escape": true,
    "id-unique": true,
    "src-not-empty": true,
    "attr-no-duplication": true,
    "title-require": true
}
````

## How to report bugs

You can create a [new issue](https://github.com/yaniswang/HTMLHint/issues/new) in GitHub and describe your problem or suggestion.