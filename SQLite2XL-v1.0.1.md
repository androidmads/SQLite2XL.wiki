## Features
1. Added Functionality to Import Excel into SQLite Database.
2. Added Functionality to Export Blob into Image.
3. Added Functionality to Export List of tables specified.
## How to Download
add the following library in your app level gradle file
```groovy
compile 'com.ajts.androidmads.SQLite2Excel:library:1.0.1'
```
## How to Use
#### The steps to use this Library
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
## Export SQLite to Excel
##### This line is used to save the exported file in default location.
```java
SqliteToExcel sqliteToExcel = new SqliteToExcel(this, "helloworld.db");
```
##### This line is used to save the exported file in used preferred location.
```java
SqliteToExcel sqliteToExcel = new SqliteToExcel(this, "helloworld.db", directory_path);
```
##### This code snippet is used to Export a single table in a database to Excel Sheet
```java
sqliteToExcel.exportSingleTable("table1", "table1.xls", new SQLiteToExcel.ExportListener() {
     @Override
     public void onStart() {

     }
     @Override
     public void onCompleted(String filePath) {
     
     }
     @Override
     public void onError(Exception e) {

     }
});
```
##### This following code snippet is used to Export a list of table in a database to Excel Sheet
```java
sqliteToExcel.exportSpecificTables(tablesList, "table1.xls", new SQLiteToExcel.ExportListener() {
     @Override
     public void onStart() {

     }
     @Override
     public void onCompleted(String filePath) {
     
     }
     @Override
     public void onError(Exception e) {

     }
});
```
##### This code snippet is used to Export a every table in a database to Excel Sheet
```java
sqliteToExcel.exportAllTables("table1.xls", new SQLiteToExcel.ExportListener() {
     @Override
     public void onStart() {

     }
     @Override
     public void onCompleted(String filePath) {
     
     }
     @Override
     public void onError(Exception e) {

     }
});
```
## Import Excel into Database
The following snippet is used to initialize the library for Importing Excel
```java
ExcelToSQLite excelToSQLite = new ExcelToSQLite(getApplicationContext(), "helloworld.db");
```
##### The following code is used to Import Excel from Assets
```java
excelToSQLite.importFromAsset("assetFileName.xls", new ExcelToSQLite.ImportListener() {
	@Override
	public void onStart() {

	}

	@Override
	public void onCompleted(String dbName) {

	}

	@Override
	public void onError(Exception e) {

	}
});
```
##### The following code is used to Import Excel from user directory
```java
excelToSQLite.importFromAsset(directory_path, new ExcelToSQLite.ImportListener() {
	@Override
	public void onStart() {

	}

	@Override
	public void onCompleted(String dbName) {

	}

	@Override
	public void onError(Exception e) {

	}
});
```