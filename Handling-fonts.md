The pdf-creator needs the font that shall be used for the next or current item to add.
The font is of type `PdfFont` that contains the font type and its size. A `PdfFont` can be created like this:
```
PdfFont font = new PdfFont(new PDType1Font(Standard14Fonts.FontName.TIMES_ROMAN), 12);
```