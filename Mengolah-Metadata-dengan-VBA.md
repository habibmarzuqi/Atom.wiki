1. Jika tabel berbentuk seperti 
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/54d71666-006e-41d1-8ba7-01ff82b949fc)
2. Pertama insert baris jika berkas berbeda dengan sebelumnya <br>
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
3. lalu isi kolom yg td baru diisi dengan berkas yg sesuai<br>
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