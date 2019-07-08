Sample Report Example:
```java
public class BoxableTables {
    // Create a new font object selecting one of the PDF base fonts
    static PDFont fontPlain = PDType1Font.HELVETICA;
    static PDFont fontBold = PDType1Font.HELVETICA_BOLD;
    static PDFont fontItalic = PDType1Font.HELVETICA_OBLIQUE;

    static String saveAs = "D:/Yash/ReportBoxable.pdf";
    public static void main(String[] args) throws IOException {
        List<List<String>> reportData = getReportData();
        String[] tableHeaders = getTableHeaders();
        
        PDDocument document = new PDDocument();
        
        createPageTable(document, tableHeaders, reportData);
        
        // Save the results and ensure that the document is properly closed:
        document.save( new File( saveAs ) );
        document.close();
    }
    public static String[] getTableHeaders() {
        String[] strarr = {"ID", "DATE", "Random String"};
        return strarr;
    }
    public static List<List<String>> getReportData() {
        List<List<String>> reportData = new ArrayList<List<String>>();
        DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd hh:mm");
        String date = dateFormat.format(Calendar.DATE);
        for (int i = 0; i < 100; i++) {
            String randomString = java.util.UUID.randomUUID().toString();
            String valueOf = String.valueOf(i);
            String[] strarr = {valueOf, date, randomString};
            List<String> asList = Arrays.asList( strarr );
            reportData.add( asList );
        }
        return reportData;
    }
    public static Integer createPageTable(PDDocument document, String[] tableHeaders, List<List<String>> reportData) throws IOException {
        int totalRecordsUpdated = 0, currentRecord = 0;
        
        // TODO: Boxable Table with Headers and Data
        int perPageRecords = 15;
        
        for (int pageNumber = 0; currentRecord < reportData.size(); pageNumber++) {
            System.out.println("===== PDF PAGE ["+ pageNumber + "] Records : "+currentRecord);
            
            PDPage currentPage = new PDPage(PDRectangle.A4);
            document.addPage(currentPage);
            PDPageContentStream pageCS = new PDPageContentStream(document, currentPage);
            header(currentPage, pageCS);
            
            // A4 Sheet = [Width : Height]=[595.27563 : 841.8898]
            float xSpaces= currentPage.getMediaBox().getWidth();
            float ySpaces = currentPage.getMediaBox().getHeight();
            System.out.format("Total Page Cells [X:Width=%f]:[Y:Height=%f]\n", xSpaces, ySpaces);
            
            // Leave Space WRT to page. So, that table can start.
            float margin = 10, yStartTop = 50;
            float bottomMargin = 20 - ySpaces;
            // y position is your coordinate of top left corner of the table
            float yStartTable = ySpaces - yStartTop;
            
            // yStartNewPage: Y position where possible new page of Table will start
            float yStartNewPage = ySpaces - 100;
            
            float tableWidth = xSpaces - (2 * margin); // Remove Table Left and Right Spaces.
            
            boolean drawLines = true, drawContent = true;
            BaseTable table = new BaseTable(yStartTable, yStartNewPage, bottomMargin,
                    tableWidth, margin, document, currentPage, drawLines, drawContent);
            
            createRow(table, tableHeaders, null, true);
            for (int pageRecordsCount=0; currentRecord < reportData.size() && pageRecordsCount < perPageRecords;
                    currentRecord++, pageRecordsCount++) {
                totalRecordsUpdated++;
                
                List<String> reportDataArryList = reportData.get(currentRecord);
                System.out.println("Cell Data: "+ reportDataArryList.toString());
                createRow(table, null, reportDataArryList, false);
            }
            
            table.draw();
        }
        return totalRecordsUpdated;
    }
    
    public static void header(PDPage currentPage, PDPageContentStream pageCS) throws IOException {
        float yStartTop = 20;
        float y_Spaces = currentPage.getMediaBox().getHeight();
        float y_pageStart = y_Spaces - yStartTop;
        
        // TODO: Header String
        String headString = "Boxable - A java library to build tables in PDF documents.";
        
        pageCS.beginText();
        pageCS.setFont( fontBold, 12 );
        //setting the coordinates from where the text will be displayed on the page (first one is the column, second is for row)
        pageCS.newLineAtOffset(15, y_pageStart);
        
        pageCS.showText( headString );
        pageCS.endText();
        
        //  Per page create only one PDPageContentStream object, close when it completed.
        drawHorizonatalLine(currentPage, pageCS, yStartTop + 5);
        pageCS.close();
    }
    public static void drawHorizonatalLine(PDPage currentPage, PDPageContentStream pageCS, float yStartTop) throws IOException {
        pageCS.setLineWidth(1f);
        pageCS.setStrokingColor(Color.GREEN);
        
        float xSpaces= currentPage.getMediaBox().getWidth();
        float ySpaces = currentPage.getMediaBox().getHeight();
        float xCoordinates = 20, yCoordinates = ySpaces - yStartTop;
        pageCS.moveTo(xCoordinates, yCoordinates);
        pageCS.lineTo(xSpaces - 20, yCoordinates);
        
        pageCS.stroke();
        //pageCS.close();
    }
    
    public static void footer(PDPage currentPage, PDPageContentStream pageCS) throws IOException {
        float y_Spaces = currentPage.getMediaBox().getHeight();
        float y_pageStart = y_Spaces - 560;
        // TODO: Footer Page Number, Records Per Page 1-45.
    }
    
    static float rowHeight = 15, cellWidthPercentage;
    public static void createRow(BaseTable table, String[] tableHeaders, List<String> rowData, boolean headers) {
        be.quodlibet.boxable.Row<PDPage> row = table.createRow(rowHeight);
        if(headers && tableHeaders != null) {
            float rowWidth = row.getWidth();
            float cellWidth = ( rowWidth / tableHeaders.length );
            cellWidthPercentage = getPercentage(cellWidth, rowWidth);
            
            System.out.format("[Row:Width=%f]:[Cell:Width=%f]\n", rowWidth, cellWidthPercentage);
            for (int cellColumnCount = 0; cellColumnCount < tableHeaders.length; cellColumnCount++) {
                String cellData = tableHeaders[cellColumnCount];
                Cell<PDPage> cell = row.createCell(cellWidthPercentage, cellData);
                cell.setFont(fontBold);
                cell.setFontSize(20);
                cell.setValign(VerticalAlignment.MIDDLE);
                cell.setAlign(HorizontalAlignment.CENTER);
            }
        } else if (rowData != null) {
            for (Iterator<String> iterator = rowData.iterator(); iterator.hasNext();) {
                String cellData = iterator.next();
                Cell<PDPage> cell = row.createCell(cellWidthPercentage, cellData);
                cell.setFont(fontPlain);
                cell.setFontSize(18);
                cell.setValign(VerticalAlignment.MIDDLE);
                cell.setAlign(HorizontalAlignment.LEFT);
            }
        }
        table.addHeaderRow(row);
    }
    public static float getPercentage(float toAmount, float totalAmount) {
        float percentage = toAmount * 100  / totalAmount;
        System.out.format("percentage[%f] = [toAmount=%f]/[totalAmount=%f]\n", percentage, toAmount, totalAmount);
        return percentage;
    }
}
```