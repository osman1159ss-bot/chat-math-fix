# chat-math-fix

Convert LaTeX from AI chats for GitHub and Obsidian. **[Use it in your browser](https://osman1159ss-bot.github.io/math/)**

<p dir="rtl">يحوّل معادلات محادثات الذكاء الاصطناعي للشكل اللي يفهمه قتهب وObsidian. <a href="https://osman1159ss-bot.github.io/math/">جرّبها في المتصفح</a>.</p>

AI chats often write formulas between `\( \)` and `\[ \]`, while GitHub and Obsidian expect `$` and `$$`. This converts between them and leaves code and prices such as $5 alone.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const MathFix = require('./mathfix.js');

MathFix.convert(markdown, 'obsidian');  // or 'github', or 'latex' to go back
```

In a page, load `mathfix.js` with a script tag and use `window.MathFix`.

## On the command line

```sh
node mathfix.js github answer.md > fixed.md
```

## Limits

- The GitHub option follows GitHub's documentation and has not been tested on GitHub itself, nor in the Obsidian app. The preview on the web page is drawn by KaTeX and GitHub uses MathJax, so a rare command may differ. Check the result there before you rely on it.
- Code is left alone, and so are prices like `$5`. When a price could get mixed up with a formula next to it, it is protected: `\$5` for Obsidian, `<span>$</span>5` for GitHub. Both show as a normal `$5`.
- If copying lost the backslashes and left `[ \frac{a}{b} ]`, it is repaired when it stands on its own line and has LaTeX commands in it. `( x^2 )` inside a sentence is left as it is, because it can't be told apart from ordinary brackets.
- A formula with a missing bracket stays as it is. So does a plain word such as `\(optional\)` with no math symbol in it.
- Inside tables, `|` in a formula becomes `\vert`, because a bar would split the cell.

## Background

Public reports of this problem:

- https://forum.cursor.com/t/regression-chat-no-longer-renders-inline-latex/165555
- https://forum.obsidian.md/t/provide-and-latex-syntax/685

## Tests

```sh
npm install
npm test
```

## License

[MIT](LICENSE)
