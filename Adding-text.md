### Adding left aligned text
Adding text to the document is as easy as:
```
pdfCreator.addTextLeftAligned("Some text", font);
```

The given text always begins in a new paragraph.
If the text doesn't fit in one line, it is wrapped to several lines, including creating new pages automatically.

### Adding centered text
Text can also be added centered:
```
pdfCreator.addTextCentered("Awesome pdf-creator", font);
```
The given text always begins in a new paragraph.

### Adding a new, empty line
To add an empty line, write:
```
pdfCreator.addNewLine(font);
```

As the height of the new line depends on the font size, the font has to be passed for adding a new line, too.

### Add text in different styles in one paragraph
It is also possible to add text in one paragraph, whereas only a part of the text has a different style:
```
PdfFont contentFont = new PdfFontBuilder().withFont(new PDType1Font(Standard14Fonts.FontName.TIMES_ROMAN)).withSize(12).build();
PdfFont contentFontBold = new PdfFontBuilder().withFont(new PDType1Font(Standard14Fonts.FontName.TIMES_BOLD)).withSize(18).build();

LinkedList<PdfFormattedText> text = new LinkedList<>();
text.add(new PdfFormattedText("Some text, ", contentFont));
text.add(new PdfFormattedText(" and this part is bold, ", contentFontBold));
text.add(new PdfFormattedText(" and this is normal again.", contentFont));
pdfCreator.addTextLeftAligned(text);
```

The whole text also begins in a new paragraph.