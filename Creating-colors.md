A text can be written in any color, when the color is assigned to the font that shall be used.
There are several ways to define a color.

### Creating a Color using AWT
```
PdfColor color = PdfColorBuilder.createPdfColor(Color.BLUE);
```
This method is very easy to use and very readable. But there are only some predefined colors in this AWT class.

### Creating a Color using CMYK values
```
PdfColor color = PdfColorBuilder.createPdfColor(0.2f,0.9f,0.2f,0.1f);
```
This method takes the values for the intensity (as percent between 0 and 1) of the colors cyan, magenta, yellow and black.

### Creating a Color using RGB values
```
PdfColor color = PdfColorBuilder.createPdfColor(147, 20, 253);
```
This method takes the values for the red, green and blue colors in a range from 0 to 255.
