Sub PindahKolomBkeCJikaCKosong()
    Dim ws As Worksheet
    Dim LastRow As Long
    Dim i As Long
    
    ' Menentukan worksheet yang akan dioperasikan
    Set ws = ThisWorkbook.Sheets("metadata3")
    
    ' Menentukan baris terakhir dengan data di kolom B
    LastRow = ws.Cells(ws.Rows.Count, "B").End(xlUp).Row
    
    ' Memindahkan isi kolom B ke kolom C jika kolom C kosong
    For i = 2 To LastRow
        If IsEmpty(ws.Cells(i, "C")) Then
            ws.Cells(i, "C").Value = ws.Cells(i, "B").Value
            ' ws.Cells(i, "B").Value = "" ' Kosongkan isi kolom B
        End If
    Next i
End Sub