To add a table to the document, the table has to be fully configured before.
pdf-creator provides the object `PdfTable` to handle tables as easy as possible.

If the text content doesn't fit into one line of the cell, the cell will automatically be increased by adding another line.
Also, if the cell / table row doesn't fit on the current page, the complete row will be moved to the next page.

If the cell is so small that not even one word fits into it, the word will be split up (as much characters of the word as possible will be put into the line).

### Creating a table
As a first step, you have to create the table object.

#### All columns with equal width
If all of your columns shall have the same width, you can simple pass the total width of the table and the number of columns:
```
PdfTable table = new PdfTable(font, 400, 4);
```

#### Specific column widths
If the widths of the columns shall not be equal, specify the sizes of the columns:
```
LinkedList<Integer> columWidths = new LinkedList<>();
columWidths.add(80);
columWidths.add(150);
columWidths.add(70);
columWidths.add(100);
    	
PdfTable table = new PdfTable(font, columWidths);
```

### Adding cells
#### Basic
Then you add single cells with text content to the table. When creating a cell, you have to set the position of the cell in the table. For this, pdf-creator uses the class `PdfTableCellPosition`, with the row and column as attributes. Note that row and column start both at number 1.
```
PdfTableCell cell = new PdfTableCellBuilder()
                      .withPosition(new PdfTableCellPosition(1, 1))
                      .withContent("Text content of the cell")
                      .build();
```

Don't forget to add the cell to the table:
```
table.addCell(cell);
```

If a cell shall use another font than the one passed to the table, you can specify the font separate when creating the cell:
```
PdfTableCell cell = new PdfTableCellBuilder()
                      .withPosition(new PdfTableCellPosition(1, 1))
                      .withContent("Text content of the cell")
                      .withFont(font)
                      .build();
```

Adding cells to the table doesn't have to be in a specific order.

#### Cells with colspan
A cell can also have a colspan, i.e. it covers more than one column in this particular row. To configure a cell with a colspan, use this constructor for the TableCellPosition:
```
PdfTableCellPosition position = new PdfTableCellPosition(1, 1, 2);
PdfTableCell cell = new PdfTableCellBuilder()
                      .withPosition(position)
                      .withContent("This cell covers the first two columns of the table.")
                      .build();
```
Note that if you have configured the cell as shown in this example, you can't add a table cell at position (1, 2), as this cell is also part of the cell (1, 1) with colspan 2.

#### Background colors in cells
To give a cell a background color, simple pass it to the `PdfTableCellBuilder`:
```
PdfTableCell cell = new PdfTableCellBuilder()
                      .withPosition(new PdfTableCellPosition(1, 1))
                      .withContent("Some text")
                      .withBackgroundColor(new PdfColorBuilder.createPdfColor(Color.RED))
                      .build();
```

## Example
```
PdfFont font = new PdfFontBuilder().build();
PdfFont anotherFont = new PdfFontBuilder().withFont(new PDType1Font(Standard14Fonts.FontName.COURIER_BOLD)).withSize(10).build();

PdfTable table = new PdfTable(font, 300, 3);
PdfTableCell cell = new PdfTableCellBuilder()
                      .withPosition(new PdfTableCellPosition(1, 1))
                      .withContent("Cell 1/1")
                      .build();
table.addCell(cell);
cell = new PdfTableCellBuilder()
         .withPosition(new PdfTableCellPosition(1, 2))
         .withContent("Cell 1/2")
         .build();
table.addCell(cell);
cell = new PdfTableCellBuilder()
         .withPosition(new PdfTableCellPosition(2, 3))
         .withContent("Cell 2/3")
         .build();
table.addCell(cell);
cell = new PdfTableCellBuilder()
         .withPosition(new PdfTableCellPosition(1, 3))
         .withContent("Cell 1/3")
         .build();
table.addCell(cell);
cell = new PdfTableCellBuilder()
         .withPosition(new PdfTableCellPosition(2, 1))
         .withContent("Cell 2/1")
         .withFont(anotherFont)
         .build();
table.addCell(cell);
cell = new PdfTableCellBuilder()
         .withPosition(new PdfTableCellPosition(2, 2)
         .withContent("Cell 2/2 with a little bit more text that doesn't fit in the cell.")
         .build();
table.addCell(cell);
pdfCreator.addTable(table);
```

This code will create this table:

[[https://github.com/holleymcfly/pdf-creator/blob/master/documentation_images/example_table01.jpg|example_table01.jpg]]