### Page format
pdf-creator supports all default page formats of org.apache.pdfbox.pdmodel.common.PDRectangle, which are
* A0 to A6
* LEGAL
* LETTER

Also, all custom page sizes can be passed to the builder. These may work, too, but are not supported.

You can set the page format as follows:
```
PdfCreator pdfCreator = new PdfCreatorBuilder().withPageFormat(PDRectangle.A4);
```

### Setting margins
Also when creating a pdfCreator, the margins for all four borders can be set:
```
PdfCreator pdfCreator = new PdfCreatorBuilder()
   .withPageMarginLeft(40)
   .withPageMarginRight(20)
   .withPageMarginTop(40)
   .withPageMarginBottom(30);
```
Please note, that the margins top and bottom do **not** apply to the headers and borders.