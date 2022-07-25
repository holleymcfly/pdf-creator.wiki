### Adding left aligned text
Adding text to the document is as easy as:
```
pdfCreator.addTextLeftAligned("Some text", font);
```

If the text doesn't fit in one line, it is wrapped to several lines, including creating new pages automatically.

### Adding centered text
Text can also be added centered:
```
pdfCreator.addTextCentered("Awesome pdf-creator", font);
```

### Adding a new, empty line
To add an empty line, write:
```
pdfCreator.addNewLine(font);
```

As the height of the new line depends on the font size, the font has to be passed for adding a new line, too.