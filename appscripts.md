function doGet(e) {
 var ss = SpreadsheetApp.getActiveSpreadsheet();


 // === First sheet ===
 var storeSheet = ss.getSheetByName("Store");
 var storeData = getSheetData(storeSheet);


 // === Second sheet ===
 var headerSheet = ss.getSheetByName("Header");
 var headerData = getSheetData(headerSheet);


 // Combine both sheets into one JSON object
 var allData = {
   header: headerData,
   items: storeData
 };


 return ContentService
   .createTextOutput(JSON.stringify(allData))
   .setMimeType(ContentService.MimeType.JSON);
}


// Helper function to convert a sheet to JSON array
function getSheetData(sheet) {
 if (!sheet) return [];  // safety check
 var data = sheet.getDataRange().getValues();
 var headers = data[0]; // first row as headers
 var jsonArray = [];


 for (var i = 1; i < data.length; i++) {
   var row = {};
   for (var j = 0; j < headers.length; j++) {
     row[headers[j]] = data[i][j];
   }
   jsonArray.push(row);
 }
 return jsonArray;
}


function exportSheetsToJSON() {
 var folderId = "15SKCm9SHI_ZYgz7_cP-uCVWCv7qeATYE";  // replace with your Drive folder ID
 var folder = DriveApp.getFolderById(folderId);


 var ss = SpreadsheetApp.getActiveSpreadsheet();


 // === Header tab ===
 var headerSheet = ss.getSheetByName("Header");
 var headerData = getSheetData(headerSheet);


 // === Store tab ===
 var storeSheet = ss.getSheetByName("Store");
 var storeData = getSheetData(storeSheet);


 // Combine everything into one JSON object
 var allData = {
   header: headerData,
   items: storeData
 };


 // Replace existing store.json or create a new one
 createOrReplaceFile(folder, "store.json", JSON.stringify(allData));
}






function createOrReplaceFile(folder, fileName, content) {
 var files = folder.getFilesByName(fileName);
 while (files.hasNext()) {
   files.next().setTrashed(true);
 }
 folder.createFile(fileName, content, MimeType.PLAIN_TEXT);
}


// Sheet connection helper
function SheetConn(SheetName) {
 var strFileID = SpreadsheetApp.getActiveSpreadsheet().getId();
 var ss = SpreadsheetApp.openById(strFileID);
 var sheet = ss.getSheetByName(SheetName);
 return sheet;
}


// Find last populated row
function getLastPopulatedRow(SheetConn, SourceRange) {
 var s = SheetConn;
 var data = s.getRange(SourceRange + s.getLastRow()).getValues();
 var populated = false;


 for (var i = data.length - 1; i > 0; i--) {
   for (var j = 0; j < data[0].length; j++) {
     if (data[i][j]) {
       populated = true;
       break;
     }
   }
   if (populated) break;
 }
 i++;
 return i;
}
