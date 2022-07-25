### Creating a simple document
To create a pdf-creator, the PdfCreatorBuilder has to be used like this:
```
PdfCreator pdfCreator = new PdfCreatorBuilder().build();
```

### Creating a document with header
The pdf-creator can add a standard header, which consists of some left-aligned text, followed by a line. If the header is set when the page is created, it will be added to each page of the document.
```
PdfCreator pdfCreator = new PdfCreatorBuilder().withHeader("The header text", headerFont).build();
```

### Creating a document with footer
The pdf-creator can also add a footer that consists of a line and some text, for example:

```
String date = new SimpleDateFormat("EEEEE dd. MMMMM yyyy, HH:mm:ss").format(new Date());
PdfCreator pdfCreator = new PdfCreatorBuilder().withFooter(date, footerFont).build();
```

### Setting more than one option
Of course, you can concatenate the options using the PdfCreatorBuilder:
```
PdfCreator pdfCreator = new PdfCreatorBuilder()
    .withHeader("The header text", headerFont)
    .withFooter(date, footerFont)
    .build();
```