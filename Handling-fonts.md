The pdf-creator needs the font that shall be used for the next or current item to add.
The font is of type `PdfFont` that contains the font type, its size and its color. A `PdfFont` can be created using the PdfFontBuilder like this:
```
PdfFont font = new PdfFontBuilder()
   .withFont(new PDType1Font(Standard14Fonts.FontName.TIMES_ROMAN))
   .withSize(12)
   .withColor(PdfColorBuilder.createPdfColor(Color.BLUE))
   .build();
```

The most simple way to create a PdfFont is like this:
```
PdfFont font = new PdfFontBuilder().build();
```

This returns a PdfFont with its defaults, which is:
* Font type: TIMES_ROMAN
* Font size: 12
* Font color: Black