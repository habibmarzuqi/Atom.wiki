### 1. Jika tabel berbentuk seperti 
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/54d71666-006e-41d1-8ba7-01ff82b949fc)
### 2. Pertama insert baris jika berkas berbeda dengan sebelumnya <br>
Sub AddRowsForNonMatchingCellsInColumnC()
    Dim ws As Worksheet
    Set ws = ActiveSheet
    
    Dim i As Long
    ' Mulai dari baris terakhir di kolom C dan bergerak ke atas
    For i = ws.Cells(ws.Rows.Count, "C").End(xlUp).Row To 2 Step -1
        ' Periksa jika nilai sel di kolom C tidak sama dengan sel di atasnya
        If ws.Cells(i, 3).Value <> ws.Cells(i - 1, 3).Value Then
            ' Menambahkan baris baru di bawah baris saat ini
            ws.Rows(i).Insert Shift:=xlDown, CopyOrigin:=xlFormatFromLeftOrAbove
        End If
    Next i
End Sub
### 3. lalu isi kolom yg td baru diisi dengan berkas yg sesuai<br>
Sub FillEmptyInColumnDFromColumnC()
    Dim ws As Worksheet
    Set ws = ActiveSheet
    
    Dim i As Long
    Dim lastRow As Long
    lastRow = ws.Cells(ws.Rows.Count, "D").End(xlUp).Row ' Dapatkan baris terakhir dengan data di kolom D

    ' Mulai loop dari baris pertama hingga baris terakhir di kolom D
    For i = 1 To lastRow
        ' Periksa jika sel di kolom D kosong
        If IsEmpty(ws.Cells(i, "D")) Then
            ' Isi sel di kolom D dengan nilai dari kolom C di baris yang sama
            ws.Cells(i, "D").Value = ws.Cells(i + 1, "C").Value
        End If
    Next i
End Sub

### 4. Menambahkan / Insert Row Level Item sesuai dengan jumlah image
Dengan kondisi buat tabel di sheet2 yang berisi nomor dan jumlah image <html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/kl/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/kl/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


nomor | jumlah
-- | --
2000 | 73
2001 | 239
2002 | 87
2003 | 348
2004 | 78
2005 | 152



</body>

</html>


Sub InsertRowsBasedOnCondition()
    Dim ws1 As Worksheet, ws2 As Worksheet
    Dim lastRowSheet2 As Long, i As Long
    Dim searchValue As String, insertRows As Long
    Dim foundCell As Range
    
    ' Define worksheets
    Set ws1 = ThisWorkbook.Sheets("Sheet1")
    Set ws2 = ThisWorkbook.Sheets("Sheet2")
    
    ' Start from last row in Sheet2 to avoid overlap issues
    lastRowSheet2 = ws2.Cells(ws2.Rows.Count, "B").End(xlUp).Row
    
    ' Loop through Sheet2 from bottom to top
    For i = lastRowSheet2 To 1 Step -1
        searchValue = ws2.Cells(i, "B").Value
        insertRows = ws2.Cells(i, "C").Value
        
        ' Skip if searchValue is empty or insertRows is not a number
        If searchValue = "" Or Not IsNumeric(insertRows) Then
            GoTo NextIteration
        End If
        
        ' Find searchValue in Sheet1 Column A
        Set foundCell = ws1.Columns("A:A").Find(What:=searchValue, LookIn:=xlValues, LookAt:=xlWhole)
        
        If Not foundCell Is Nothing Then
            ' Insert rows below the found cell
            foundCell.Offset(1, 0).Resize(insertRows).EntireRow.Insert Shift:=xlDown
        End If
        
NextIteration:
    Next i
    
    MsgBox "Proses selesai!"
End Sub