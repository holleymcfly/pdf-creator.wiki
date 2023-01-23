Currently, an image can be added into the document if it's saved on the local file system.

### Adding an image from the local file system
```
pdfCreator.addImage("C:/Temp/Checkbox.jpg");
```
This method will use the actual size of the given image.
If the image shall be set in a particular size, the following method can be used:
```
int width = 150;
int height = 250;

pdfCreator.addImage("C:/Temp/Checkbox.jpg", width, height);
```
