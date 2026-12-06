---
title: Inventor 第二堂｜虎鉗各部件 iLogic 程式
tags: Inventor, iLogic, 虎鉗, GDGoC NCU
---

# Inventor 第二堂｜虎鉗各部件 iLogic 程式

GDG on Campus NCU｜Autodesk Inventor 2026

📑 [課堂簡報｜Inventor 第二堂：組合件與工程圖操作](https://docs.google.com/presentation/d/1JdLTuCMANMKLLgRmBvTB4FDBCFaS7dSf/edit?usp=sharing&ouid=103575682035785326595&rtpof=true&sd=true)

每個部件各有一段完整、可獨立執行的程式。複製所需部件的整段程式碼，即可在空白零件中建立草圖與實體特徵，再由課堂手動組裝。

本頁包含六個主要零件與兩種沉頭螺絲；所有規則均只處理單一零件，不建立組合件、不放置元件，也不建立組合約束。

[TOC]

## 使用方式

1. 新增一份「標準公制零件」（Standard (mm).ipt），結束草圖編輯；若樣板已有空白草圖，先刪除該草圖。
2. 在「管理（Manage）→ iLogic → 加入規則（Add Rule）」新增規則，規則名稱可用對應的零件檔名主名。
3. 刪除編輯器原有文字，複製下方對應部件程式碼區塊的**全部內容**，從註解及 `Imports` 到最後的 `End Class`，再貼入規則。
4. 按「儲存並執行／確定」。每段已包含必要函式，不需要另外加入共用程式。
5. 建立完成後，依下表名稱另存為 `.ipt`，所有零件放在同一個教材資料夾。
6. 換下一個部件時，重新新增空白零件。沉頭螺絲各建一份檔案，組裝時重複放置即可。

> 每段程式會自動建立草圖、擠出／切除或旋轉特徵，並檢查實體與外形尺寸。執行成功後仍須手動儲存零件。若文件已有草圖或特徵，程式會停止；不要在完成的零件上重複執行。

## 零件與檔名

| 零件 | 儲存檔名 | 組裝所需數量 | 內容 |
| --- | --- | ---: | --- |
| 底座（Base） | `Base.ipt` | 1 | 外輪廓、擠出、導槽與安裝孔 |
| 固定鉗口（Fixed_Jaw） | `Fixed_Jaw.ipt` | 1 | 本體、沉頭孔與 V 型槽 |
| 螺紋座（Block） | `Block.ipt` | 1 | 本體、沉頭孔與螺桿通孔 |
| 滑動鉗口（Sliding_Jaw） | `Sliding_Jaw.ipt` | 1 | 本體、導向腳、導向唇、盲孔與端板孔 |
| 端板（End_Plate） | `End_Plate.ipt` | 1 | 本體、導向唇與兩個沉頭孔 |
| 螺桿（Screw） | `Screw.ipt` | 1 | 旋轉本體與方形端部 |
| 40 mm 沉頭螺絲（M8_CSK_40） | `M8_CSK_40.ipt` | 4 | 旋轉本體與一字槽；固定鉗口及螺紋座各用兩支 |
| 20 mm 沉頭螺絲（M8_CSK_20） | `M8_CSK_20.ipt` | 2 | 旋轉本體與一字槽；端板使用兩支 |

## 1. 底座（Base）

儲存為 `Base.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **240 × 88 × 25 mm**。

```vbnet
' 底座（Base）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "底座")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "底座")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 Base")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "底座")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("底座建立完成。請另存為 Base.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "Base"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "Base")
        ApplyAppearance(doc, "Base")
        MakeBase(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {240, 88, 25}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeBase(doc As PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Dim sk As PlanarSketch = Sketch(cd, "Z", 0, "Base_outline")
        ' Main body 190 x 88, centred between two 25 mm mounting ears.
        Line(sk, 0, -13, 0, 13)
        Arc(sk, 6, 13, 0, 13, 6, 19, True)
        Line(sk, 6, 19, 20, 19)
        Arc(sk, 20, 24, 20, 19, 25, 24, False)
        Line(sk, 25, 24, 25, 44)
        Line(sk, 25, 44, 215, 44)
        Line(sk, 215, 44, 215, 24)
        Arc(sk, 220, 24, 215, 24, 220, 19, False)
        Line(sk, 220, 19, 234, 19)
        Arc(sk, 234, 13, 234, 19, 240, 13, True)
        Line(sk, 240, 13, 240, -13)
        Arc(sk, 234, -13, 240, -13, 234, -19, True)
        Line(sk, 234, -19, 220, -19)
        Arc(sk, 220, -24, 220, -19, 215, -24, False)
        Line(sk, 215, -24, 215, -44)
        Line(sk, 215, -44, 25, -44)
        Line(sk, 25, -44, 25, -24)
        Arc(sk, 20, -24, 25, -24, 20, -19, False)
        Line(sk, 20, -19, 6, -19)
        Arc(sk, 6, -13, 6, -19, 0, -13, True)
        Extrude(doc, sk, BedHeight, PartFeatureOperationEnum.kJoinOperation, "Main_casting")
        Box(doc, 25, -44, BedHeight, 2, 88, 7, False, "Left_end_stop")
        Box(doc, 213, -44, BedHeight, 2, 88, 7, False, "Right_end_stop")
        ' The 2 mm stop width is obtained from 18 mm hole offset minus 16 mm jaw half-thickness.
        Box(doc, 32, -44.1, GrooveBottom, 176, 7.1, GrooveHeight, True, "Left_side_guide")
        Box(doc, 32, 37, GrooveBottom, 176, 7.1, GrooveHeight, True, "Right_side_guide")
        Box(doc, 37, -31, -0.1, 166, 62, 6.7, True, "Underside_relief")
        ' Open-ended slots in the mounting ears, 12 mm wide.
        Box(doc, -1, -6, -0.1, 20, 12, 18.2, True, "Left_mount_slot_opening")
        Bore(doc, "Z", -0.1, 19, 0, 12, 18.2, "Left_mount_slot_end")
        Box(doc, 221, -6, -0.1, 20, 12, 18.2, True, "Right_mount_slot_opening")
        Bore(doc, "Z", -0.1, 221, 0, 12, 18.2, "Right_mount_slot_end")
        For Each x As Double In New Double() {43, 197}
            For Each y As Double In New Double() {-25, 25}
                Bore(doc, "Z", -0.1, x, y, 8, 18.2, "M8_mount_" & Tag(x) & "_" & Tag(y))
            Next
        Next
        CustomProperty(doc, "Thread_Callout", "4 x M8 tapped holes; nominal-major-diameter teaching representation")
        CustomProperty(doc, "Derived_Dimensions", "Bed 18; stops 2; side-groove bottom 6; groove height 6.6; see dimension record")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Bore(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, diameter As Double, depth As Double, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, axis, start, label & "_profile")
        sk.SketchCircles.AddByCenterRadius(SketchPoint(sk, u, v), diameter / 20)
        Extrude(doc, sk, depth, PartFeatureOperationEnum.kCutOperation, label)
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Arc(sk As PlanarSketch, cx As Double, cy As Double, x1 As Double, y1 As Double, x2 As Double, y2 As Double, clockwise As Boolean)
        Dim p0 As Point2d = SketchPoint(sk, 0, 0)
        Dim px As Point2d = SketchPoint(sk, 1, 0)
        Dim py As Point2d = SketchPoint(sk, 0, 1)
        Dim determinant As Double = (px.X - p0.X) * (py.Y - p0.Y) - (px.Y - p0.Y) * (py.X - p0.X)
        Dim counterClockwise As Boolean = Not clockwise
        If determinant < 0 Then counterClockwise = Not counterClockwise
        sk.SketchArcs.AddByCenterStartEndPoint(SketchPoint(sk, cx, cy), SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2), counterClockwise)
    End Sub

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 2. 固定鉗口（Fixed_Jaw）

儲存為 `Fixed_Jaw.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **32 × 88 × 32 mm**。

```vbnet
' 固定鉗口（Fixed_Jaw）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "固定鉗口")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "固定鉗口")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 Fixed_Jaw")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "固定鉗口")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("固定鉗口建立完成。請另存為 Fixed_Jaw.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "Fixed_Jaw"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "Fixed_Jaw")
        ApplyAppearance(doc, "Fixed_Jaw")
        MakeFixedJaw(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {32, 88, 32}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeFixedJaw(doc As PartDocument)
        Box(doc, 0, -44, 0, 32, 88, 32, False, "Jaw_body")
        For Each y As Double In New Double() {-25, 25}
            CskHole(doc, "Z", 0, 16, y, 32, "Mount_" & Tag(y))
        Next
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Y", -44, "V_groove_profile")
        ' For a Y-normal sketch the local coordinates are Z, X.
        Polygon(sk, New Double(,) {{9.4, 32.1}, {22.6, 32.1}, {16, 25.5}})
        Extrude(doc, sk, 88, PartFeatureOperationEnum.kCutOperation, "V_groove_90deg")
        CustomProperty(doc, "V_Groove", "90 deg, 13 mm mouth, 6.5 mm depth")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Bore(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, diameter As Double, depth As Double, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, axis, start, label & "_profile")
        sk.SketchCircles.AddByCenterRadius(SketchPoint(sk, u, v), diameter / 20)
        Extrude(doc, sk, depth, PartFeatureOperationEnum.kCutOperation, label)
    End Sub

    Private Sub CskHole(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, thickness As Double, label As String)
        Bore(doc, axis, start - 0.1, u, v, 8, thickness + 0.2, label & "_through")
        ' Revolve the exact 90-degree countersink section, avoiding taper sign ambiguity.
        Dim low As Double = start + thickness - 2.5
        Dim high As Double = start + thickness
        Dim sk As PlanarSketch
        Dim centreLine As SketchLine
        If axis = "Z" Then
            sk = Sketch(doc.ComponentDefinition, "Y", v, label & "_csk_profile")
            Polygon(sk, New Double(,) {{low, u}, {low, u + 4}, {high, u + 6.5}, {high, u}})
            centreLine = Line(sk, low - 1, u, high + 1, u)
        ElseIf axis = "Y" Then
            sk = Sketch(doc.ComponentDefinition, "Z", u, label & "_csk_profile")
            Polygon(sk, New Double(,) {{v, low}, {v + 4, low}, {v + 6.5, high}, {v, high}})
            centreLine = Line(sk, v, low - 1, v, high + 1)
        Else
            Throw New ArgumentException("Countersink supports Y and Z axes")
        End If
        centreLine.Construction = True
        Dim feat As RevolveFeature = doc.ComponentDefinition.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), centreLine, PartFeatureOperationEnum.kCutOperation)
        feat.Name = label & "_countersink"
        sk.Visible = False
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 3. 螺紋座（Block）

儲存為 `Block.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **32 × 88 × 32 mm**。

```vbnet
' 螺紋座（Block）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "螺紋座")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "螺紋座")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 Block")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "螺紋座")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("螺紋座建立完成。請另存為 Block.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "Block"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "Block")
        ApplyAppearance(doc, "Block")
        MakeBlock(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {32, 88, 32}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeBlock(doc As PartDocument)
        Box(doc, 0, -44, 0, 32, 88, 32, False, "Block_body")
        For Each y As Double In New Double() {-25, 25}
            CskHole(doc, "Z", 0, 16, y, 32, "Mount_" & Tag(y))
        Next
        Bore(doc, "X", -0.1, 0, 16, 12, 32.2, "Square_thread_bore")
        CustomProperty(doc, "Thread_Callout", "Square thread, nominal diameter 12 mm, pitch 2 mm assumed; cosmetic representation")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Bore(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, diameter As Double, depth As Double, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, axis, start, label & "_profile")
        sk.SketchCircles.AddByCenterRadius(SketchPoint(sk, u, v), diameter / 20)
        Extrude(doc, sk, depth, PartFeatureOperationEnum.kCutOperation, label)
    End Sub

    Private Sub CskHole(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, thickness As Double, label As String)
        Bore(doc, axis, start - 0.1, u, v, 8, thickness + 0.2, label & "_through")
        ' Revolve the exact 90-degree countersink section, avoiding taper sign ambiguity.
        Dim low As Double = start + thickness - 2.5
        Dim high As Double = start + thickness
        Dim sk As PlanarSketch
        Dim centreLine As SketchLine
        If axis = "Z" Then
            sk = Sketch(doc.ComponentDefinition, "Y", v, label & "_csk_profile")
            Polygon(sk, New Double(,) {{low, u}, {low, u + 4}, {high, u + 6.5}, {high, u}})
            centreLine = Line(sk, low - 1, u, high + 1, u)
        ElseIf axis = "Y" Then
            sk = Sketch(doc.ComponentDefinition, "Z", u, label & "_csk_profile")
            Polygon(sk, New Double(,) {{v, low}, {v + 4, low}, {v + 6.5, high}, {v, high}})
            centreLine = Line(sk, v, low - 1, v, high + 1)
        Else
            Throw New ArgumentException("Countersink supports Y and Z axes")
        End If
        centreLine.Construction = True
        Dim feat As RevolveFeature = doc.ComponentDefinition.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), centreLine, PartFeatureOperationEnum.kCutOperation)
        feat.Name = label & "_countersink"
        sk.Visible = False
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 4. 滑動鉗口（Sliding_Jaw）

儲存為 `Sliding_Jaw.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **50 × 95 × 44 mm**。

```vbnet
' 滑動鉗口（Sliding_Jaw）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "滑動鉗口")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "滑動鉗口")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 Sliding_Jaw")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "滑動鉗口")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("滑動鉗口建立完成。請另存為 Sliding_Jaw.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "Sliding_Jaw"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "Sliding_Jaw")
        ApplyAppearance(doc, "Sliding_Jaw")
        MakeSlidingJaw(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {50, 95, 44}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeSlidingJaw(doc As PartDocument)
        ' Local X spans the 50 mm jaw width. Local Y spans the 95 mm saddle.
        Box(doc, -25, 0, 0, 50, 95, 32, False, "Saddle_body")
        Box(doc, -25, 0, -12, 50, 7, 12, False, "Integral_guide_leg")
        Box(doc, -25, 7, -12, 50, 6, 6, False, "Integral_guide_lip")
        ' Bore starts at X=0 and cuts along +X through the 25 mm half-width.
        Bore(doc, "X", 0, 51, 16, 13, 25.1, "Spindle_blind_bore")
        For Each z As Double In New Double() {24, 8}
            Bore(doc, "Y", 80, z, 0, 8, 15.1, "End_plate_M8_" & Tag(z))
        Next
        Plane(doc.ComponentDefinition, "Y", 95, "EndPlateMount")
        Plane(doc.ComponentDefinition, "Y", 82, "BoltOriginY")
        Plane(doc.ComponentDefinition, "Z", 24, "BoltHeight24")
        Plane(doc.ComponentDefinition, "Z", 8, "BoltHeight8")
        CustomProperty(doc, "Thread_Callout", "2 x M8, selected depth 15 mm; nominal-major-diameter teaching representation")
        CustomProperty(doc, "Spindle_Bore", "13 mm diameter x 25 mm deep, centre 44 mm from open end")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Bore(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, diameter As Double, depth As Double, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, axis, start, label & "_profile")
        sk.SketchCircles.AddByCenterRadius(SketchPoint(sk, u, v), diameter / 20)
        Extrude(doc, sk, depth, PartFeatureOperationEnum.kCutOperation, label)
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub
End Class
```

## 5. 端板（End_Plate）

儲存為 `End_Plate.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **50 × 13 × 44 mm**。

```vbnet
' 端板（End_Plate）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "端板")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "端板")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 End_Plate")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "端板")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("端板建立完成。請另存為 End_Plate.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "End_Plate"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "End_Plate")
        ApplyAppearance(doc, "End_Plate")
        MakeEndPlate(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {50, 13, 44}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeEndPlate(doc As PartDocument)
        Box(doc, -25, 0, -12, 50, 7, 44, False, "Plate_body")
        Box(doc, -25, -6, -12, 50, 6, 6, False, "Guide_lip")
        For Each z As Double In New Double() {24, 8}
            ' A Y-normal sketch uses local coordinates Z, X.
            CskHole(doc, "Y", 0, z, 0, 7, "Plate_mount_" & Tag(z))
        Next
        CustomProperty(doc, "Drawing_Correction", "Source hole spacing 17 mm changed to 16 mm to match the sliding jaw")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Bore(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, diameter As Double, depth As Double, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, axis, start, label & "_profile")
        sk.SketchCircles.AddByCenterRadius(SketchPoint(sk, u, v), diameter / 20)
        Extrude(doc, sk, depth, PartFeatureOperationEnum.kCutOperation, label)
    End Sub

    Private Sub CskHole(doc As PartDocument, axis As String, start As Double, u As Double, v As Double, thickness As Double, label As String)
        Bore(doc, axis, start - 0.1, u, v, 8, thickness + 0.2, label & "_through")
        ' Revolve the exact 90-degree countersink section, avoiding taper sign ambiguity.
        Dim low As Double = start + thickness - 2.5
        Dim high As Double = start + thickness
        Dim sk As PlanarSketch
        Dim centreLine As SketchLine
        If axis = "Z" Then
            sk = Sketch(doc.ComponentDefinition, "Y", v, label & "_csk_profile")
            Polygon(sk, New Double(,) {{low, u}, {low, u + 4}, {high, u + 6.5}, {high, u}})
            centreLine = Line(sk, low - 1, u, high + 1, u)
        ElseIf axis = "Y" Then
            sk = Sketch(doc.ComponentDefinition, "Z", u, label & "_csk_profile")
            Polygon(sk, New Double(,) {{v, low}, {v + 4, low}, {v + 6.5, high}, {v, high}})
            centreLine = Line(sk, v, low - 1, v, high + 1)
        Else
            Throw New ArgumentException("Countersink supports Y and Z axes")
        End If
        centreLine.Construction = True
        Dim feat As RevolveFeature = doc.ComponentDefinition.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), centreLine, PartFeatureOperationEnum.kCutOperation)
        feat.Name = label & "_countersink"
        sk.Visible = False
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 6. 螺桿（Screw）

儲存為 `Screw.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **156 × 12 × 12 mm**。

```vbnet
' 螺桿（Screw）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "螺桿")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "螺桿")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 Screw")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "螺桿")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("螺桿建立完成。請另存為 Screw.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "Screw"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "Screw")
        ApplyAppearance(doc, "Screw")
        MakeScrew(doc)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {156, 12, 12}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeScrew(doc As PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Dim sk As PlanarSketch = Sketch(cd, "Z", 0, "Spindle_half_section")
        Polygon(sk, New Double(,) {{0, 0}, {152, 0}, {152, 6}, {0, 6}})
        Dim axis As SketchLine = Line(sk, -1, 0, 153, 0)
        axis.Construction = True
        Dim feat As RevolveFeature = cd.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), axis, PartFeatureOperationEnum.kJoinOperation)
        feat.Name = "Spindle_revolution"
        sk.Visible = False
        Dim tip As PlanarSketch = Sketch(cd, "X", 152, "Square_tip_profile")
        Rectangle(tip, -3, -3, 3, 3)
        Extrude(doc, tip, 4, PartFeatureOperationEnum.kJoinOperation, "Square_tip_6")
        CustomProperty(doc, "Thread_Callout", "Square thread diameter 12 mm; pitch 2 mm selected; 19 mm grip zone")
        CustomProperty(doc, "Unspecified_Detail", "Square-tip protrusion selected as 4 mm; 152 mm source dimension ends before this protrusion")
        CustomProperty(doc, "Model_Thread", "Smooth nominal envelope; assembly motion is defined separately")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 7. 40 mm 沉頭螺絲（M8_CSK_40）

儲存為 `M8_CSK_40.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **12.8 × 12.8 × 40 mm**。

```vbnet
' 40 mm 沉頭螺絲（M8_CSK_40）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "40 mm 沉頭螺絲")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "40 mm 沉頭螺絲")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 M8_CSK_40")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "40 mm 沉頭螺絲")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("40 mm 沉頭螺絲建立完成。請另存為 M8_CSK_40.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "M8_CSK_40"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "M8_CSK_40")
        ApplyAppearance(doc, "M8_CSK_40")
        MakeFastener(doc, 40)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {12.8, 12.8, 40}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeFastener(doc As PartDocument, length As Double)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Dim sk As PlanarSketch = Sketch(cd, "Y", 0, "Fastener_half_section")
        Polygon(sk, New Double(,) {{0, 0}, {length, 0}, {length, 6.4}, {length - 2.5, 3.9}, {0, 3.9}})
        Dim axis As SketchLine = Line(sk, -1, 0, length + 1, 0)
        axis.Construction = True
        Dim feat As RevolveFeature = cd.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), axis, PartFeatureOperationEnum.kJoinOperation)
        feat.Name = "Fastener_revolution"
        sk.Visible = False
        Box(doc, -7, -0.7, length - 1.2, 14, 1.4, 1.3, True, "Driver_slot")
        CustomProperty(doc, "Fastener", "Teaching countersunk fastener, nominal M8, head 12.8 mm, overall length " & Tag(length))
        CustomProperty(doc, "Representation", "7.8 mm smooth shank, 12.8 mm head; thread not modeled")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 8. 20 mm 沉頭螺絲（M8_CSK_20）

儲存為 `M8_CSK_20.ipt`。零件自身座標的 X × Y × Z 外形範圍約為 **12.8 × 12.8 × 20 mm**。

```vbnet
' 20 mm 沉頭螺絲（M8_CSK_20）獨立建模規則；在空白零件中執行。
' 程式中的幾何數字以 mm 表示；API 點座標由輔助函式轉成 cm。
Imports Inventor
Imports System
Imports System.Globalization

Public Class ThisRule
    Public Sub Main()
        Dim target As Inventor.Document = ThisDoc.Document
        If target.DocumentType <> DocumentTypeEnum.kPartDocumentObject Then
            System.Windows.Forms.MessageBox.Show("請先新增標準公制零件，再執行本規則。", "20 mm 沉頭螺絲")
            Exit Sub
        End If
        Dim doc As PartDocument = DirectCast(target, PartDocument)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        If cd.Features.Count > 0 OrElse cd.SurfaceBodies.Count > 0 OrElse cd.Sketches.Count > 0 Then
            System.Windows.Forms.MessageBox.Show("請在沒有草圖與特徵的空白零件中執行；本規則不會清除既有模型。", "20 mm 沉頭螺絲")
            Exit Sub
        End If

        Dim work As Inventor.Transaction = ThisApplication.TransactionManager.StartTransaction(doc, "建立 M8_CSK_20")
        Try
            Dim builder As New VisePartBuilder(ThisApplication)
            builder.Build(doc)
            work.End()
        Catch ex As Exception
            work.Abort()
            System.Windows.Forms.MessageBox.Show("建立失敗，已復原本次建模。" & vbCrLf & ex.ToString(), "20 mm 沉頭螺絲")
            Exit Sub
        End Try
        ThisApplication.ActiveView.GoHome()
        ThisApplication.ActiveView.Fit()
        System.Windows.Forms.MessageBox.Show("20 mm 沉頭螺絲建立完成。請另存為 M8_CSK_20.ipt。", "完成")
    End Sub
End Class

Public Class VisePartBuilder
    Private ReadOnly app As Inventor.Application
    Private ReadOnly tg As TransientGeometry
    Private Const BedHeight As Double = 18.0
    Private Const GrooveBottom As Double = 6.0
    Private Const GrooveHeight As Double = 6.6

    Public Sub New(application As Inventor.Application)
        app = application
        tg = app.TransientGeometry
    End Sub

    Public Sub Build(doc As PartDocument)
        doc.UnitsOfMeasure.LengthUnits = UnitsTypeEnum.kMillimeterLengthUnits
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Plane(cd, "X", 0, "Datum_X")
        Plane(cd, "Y", 0, "Datum_Y")
        Plane(cd, "Z", 0, "Datum_Z")
        doc.PropertySets.Item("{32853F0F-3444-11D1-9E93-0060B03C1CA6}").Item("Part Number").Value = "M8_CSK_20"
        CustomProperty(doc, "Drawing_Source", "1123_E.pdf / PDF 67 / printed 54")
        CustomProperty(doc, "Part_Identity", "M8_CSK_20")
        ApplyAppearance(doc, "M8_CSK_20")
        MakeFastener(doc, 20)
        If Not doc.Update2(False) Then Throw New InvalidOperationException("模型更新失敗。")
        If cd.SurfaceBodies.Count <> 1 Then Throw New InvalidOperationException("預期為一個實體。")
        If Not cd.SurfaceBodies.Item(1).IsSolid Then Throw New InvalidOperationException("模型不是封閉實體。")
        For Each feature As PartFeature In cd.Features
            If feature.HealthStatus <> HealthStatusEnum.kUpToDateHealth Then
                Throw New InvalidOperationException(feature.Name & ": " & feature.HealthStatus.ToString())
            End If
        Next
        If cd.MassProperties.Volume <= 0 Then Throw New InvalidOperationException("實體體積必須大於零。")
        Dim bounds As Inventor.Box = cd.SurfaceBodies.Item(1).RangeBox
        Dim expected As Double() = {12.8, 12.8, 20}
        Dim actual As Double() = {(bounds.MaxPoint.X - bounds.MinPoint.X) * 10, (bounds.MaxPoint.Y - bounds.MinPoint.Y) * 10, (bounds.MaxPoint.Z - bounds.MinPoint.Z) * 10}
        For index As Integer = 0 To 2
            If Math.Abs(actual(index) - expected(index)) > 0.2 Then
                Throw New InvalidOperationException("外形尺寸不符：軸 " & index.ToString() & ", 預期 " & expected(index).ToString() & " mm，實際 " & actual(index).ToString() & " mm。")
            End If
        Next
        For Each sk As PlanarSketch In cd.Sketches
            sk.Visible = False
        Next
    End Sub

    Private Sub MakeFastener(doc As PartDocument, length As Double)
        Dim cd As PartComponentDefinition = doc.ComponentDefinition
        Dim sk As PlanarSketch = Sketch(cd, "Y", 0, "Fastener_half_section")
        Polygon(sk, New Double(,) {{0, 0}, {length, 0}, {length, 6.4}, {length - 2.5, 3.9}, {0, 3.9}})
        Dim axis As SketchLine = Line(sk, -1, 0, length + 1, 0)
        axis.Construction = True
        Dim feat As RevolveFeature = cd.Features.RevolveFeatures.AddFull(sk.Profiles.AddForSolid(), axis, PartFeatureOperationEnum.kJoinOperation)
        feat.Name = "Fastener_revolution"
        sk.Visible = False
        Box(doc, -7, -0.7, length - 1.2, 14, 1.4, 1.3, True, "Driver_slot")
        CustomProperty(doc, "Fastener", "Teaching countersunk fastener, nominal M8, head 12.8 mm, overall length " & Tag(length))
        CustomProperty(doc, "Representation", "7.8 mm smooth shank, 12.8 mm head; thread not modeled")
    End Sub

    Private Function Plane(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As WorkPlane
        Dim origin As Inventor.Point = Nothing
        Dim u As UnitVector = Nothing
        Dim v As UnitVector = Nothing
        Basis(axis, distance, origin, u, v)
        Dim result As WorkPlane = cd.WorkPlanes.AddFixed(origin, u, v)
        result.Name = label
        result.Visible = False
        Return result
    End Function

    Private Sub Basis(axis As String, distance As Double, ByRef origin As Inventor.Point, ByRef u As UnitVector, ByRef v As UnitVector)
        Select Case axis
            Case "X"
                origin = Point(distance, 0, 0)
                u = tg.CreateUnitVector(0, 1, 0)
                v = tg.CreateUnitVector(0, 0, 1)
            Case "Y"
                origin = Point(0, distance, 0)
                u = tg.CreateUnitVector(0, 0, 1)
                v = tg.CreateUnitVector(1, 0, 0)
            Case "Z"
                origin = Point(0, 0, distance)
                u = tg.CreateUnitVector(1, 0, 0)
                v = tg.CreateUnitVector(0, 1, 0)
            Case Else
                Throw New ArgumentException("Unknown axis " & axis)
        End Select
    End Sub

    Private Function Sketch(cd As PartComponentDefinition, axis As String, distance As Double, label As String) As PlanarSketch
        Dim support As WorkPlane = Plane(cd, axis, distance, label & "_plane")
        Dim result As PlanarSketch = cd.Sketches.Add(support, False)
        result.Name = label
        Return result
    End Function

    Private Sub Box(doc As PartDocument, x As Double, y As Double, z As Double, sx As Double, sy As Double, sz As Double, cut As Boolean, label As String)
        Dim sk As PlanarSketch = Sketch(doc.ComponentDefinition, "Z", z, label & "_profile")
        Rectangle(sk, x, y, x + sx, y + sy)
        Dim operation As PartFeatureOperationEnum = If(cut, PartFeatureOperationEnum.kCutOperation, PartFeatureOperationEnum.kJoinOperation)
        Extrude(doc, sk, sz, operation, label)
    End Sub

    Private Sub Extrude(doc As PartDocument, sk As PlanarSketch, depth As Double, operation As PartFeatureOperationEnum, label As String)
        Dim profile As Profile = sk.Profiles.AddForSolid()
        Dim definition As ExtrudeDefinition = doc.ComponentDefinition.Features.ExtrudeFeatures.CreateExtrudeDefinition(profile, operation)
        definition.SetDistanceExtent(Tag(depth) & " mm", PartFeatureExtentDirectionEnum.kPositiveExtentDirection)
        Dim feat As ExtrudeFeature = doc.ComponentDefinition.Features.ExtrudeFeatures.Add(definition)
        feat.Name = label
        sk.Visible = False
    End Sub

    Private Function Line(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double) As SketchLine
        Return sk.SketchLines.AddByTwoPoints(SharedPoint(sk, x1, y1), SharedPoint(sk, x2, y2))
    End Function

    Private Sub Rectangle(sk As PlanarSketch, x1 As Double, y1 As Double, x2 As Double, y2 As Double)
        sk.SketchLines.AddAsTwoPointRectangle(SketchPoint(sk, x1, y1), SketchPoint(sk, x2, y2))
    End Sub

    Private Sub Polygon(sk As PlanarSketch, vertices As Double(,))
        Dim count As Integer = vertices.GetLength(0)
        For index As Integer = 0 To count - 1
            Dim nextIndex As Integer = (index + 1) Mod count
            Line(sk, vertices(index, 0), vertices(index, 1), vertices(nextIndex, 0), vertices(nextIndex, 1))
        Next
    End Sub

    Private Function Point(x As Double, y As Double, z As Double) As Inventor.Point
        Return tg.CreatePoint(x / 10, y / 10, z / 10)
    End Function

    Private Function SketchPoint(sk As PlanarSketch, u As Double, v As Double) As Point2d
        Dim support As WorkPlane = DirectCast(sk.PlanarEntity, WorkPlane)
        Dim normal As UnitVector = support.Plane.Normal
        Dim origin As Inventor.Point = support.Plane.RootPoint
        Dim modelPoint As Inventor.Point
        If Math.Abs(normal.X) > 0.9 Then
            modelPoint = tg.CreatePoint(origin.X, u / 10, v / 10)
        ElseIf Math.Abs(normal.Y) > 0.9 Then
            modelPoint = tg.CreatePoint(v / 10, origin.Y, u / 10)
        Else
            modelPoint = tg.CreatePoint(u / 10, v / 10, origin.Z)
        End If
        Return sk.ModelToSketchSpace(modelPoint)
    End Function

    Private Shared Function Tag(value As Double) As String
        Return value.ToString("0.########", CultureInfo.InvariantCulture)
    End Function

    Private Sub CustomProperty(doc As Object, name As String, value As String)
        Dim document As Inventor.Document = DirectCast(doc, Inventor.Document)
        Dim properties As PropertySet = document.PropertySets.Item("{D5CDD505-2E9C-101B-9397-08002B2CF9AE}")
        properties.Add(value, name)
    End Sub

    Private Sub ApplyAppearance(doc As PartDocument, key As String)
        Dim r As Byte = 70
        Dim g As Byte = 75
        Dim b As Byte = 80
        Select Case key
            Case "Base" : r = 54 : g = 102 : b = 139
            Case "Screw" : r = 190 : g = 195 : b = 200
            Case "Fixed_Jaw" : r = 150 : g = 160 : b = 166
            Case "Block" : r = 70 : g = 88 : b = 105
            Case "Sliding_Jaw" : r = 210 : g = 130 : b = 50
            Case "End_Plate" : r = 90 : g = 110 : b = 125
        End Select
        Dim appearance As Asset = doc.Assets.Add(AssetTypeEnum.kAssetTypeAppearance, "Generic", , "Vise " & key)
        Dim diffuse As ColorAssetValue = DirectCast(appearance.Item("generic_diffuse"), ColorAssetValue)
        diffuse.Value = app.TransientObjects.CreateColor(r, g, b)
        doc.ActiveAppearance = appearance
    End Sub

    Private Function SharedPoint(sk As PlanarSketch, u As Double, v As Double) As Inventor.SketchPoint
        Dim target As Point2d = SketchPoint(sk, u, v)
        For Each candidate As Inventor.SketchPoint In sk.SketchPoints
            If candidate.Geometry.DistanceTo(target) < 0.0000001 Then Return candidate
        Next
        Return sk.SketchPoints.Add(target, False)
    End Function
End Class
```

## 模型說明

- 尺寸沿用虎鉗教材模型；參考為 `1123_E.pdf` 第 67 頁（印刷頁碼 54）。本頁不附原始圖面。
- 端板孔距採 **16 mm**，與滑動鉗口配合；原圖端板標示為 17 mm。
- 螺桿採直徑 12 mm 的簡化外形，方形端部突出量採 4 mm。螺紋以外形與文字註記表示，沒有切出實際牙形；2 mm 導程屬教學模型的補定值。
- 沉頭螺絲為教學用簡化模型：桿徑 7.8 mm、頭徑 12.8 mm、一字槽；40 mm 與 20 mm 為含頭總長。它們是鎖固零件，與傳動螺桿 `Screw` 不同。
- 程式中的幾何輸入以 mm 表示；Inventor API 的點座標以 cm 計算，轉換已包含在程式中。
- 草圖以指定座標建立，未逐一加入可供尺寸驅動的完整草圖約束。若要練習尺寸約束，請另建練習草圖。

## 檢查與常見狀況

| 狀況 | 處理方式 |
| --- | --- |
| 提示需要空白零件 | 重新新增標準公制零件，確認沒有既有草圖與特徵 |
| 出現重複的 `Sub Main` 或 `Class` 錯誤 | 清空編輯器後，重新貼入單一部件的一整段程式 |
| 模型生成後找不到檔案 | 規則建立的是目前文件內的模型；按「另存新檔」存成對應的 `.ipt` |
| 想再建立一支相同螺絲 | 不必重跑規則；組合件中重複放置同一個 `.ipt` |
| 草圖看不到 | 展開零件特徵，對所需草圖按右鍵開啟可見性；規則完成時會隱藏草圖 |
| 建模失敗 | 錯誤訊息會顯示例外內容，本次交易會復原；保留完整訊息供講師檢查 |

本次獨立規則已檢查程式結構、各區塊完整性及底座輪廓連接；尚未在 Inventor 2026 中重新執行這八段拆分規則。

## 官方操作參考

- [進階 iLogic 技術參考｜Inventor 2026](https://help.autodesk.com/cloudhelp/2026/CHT/Inventor-iLogic/files/GUID-32B66838-22E4-4A0A-B5BB-862350C76B36.htm)
- [SketchLines.AddByTwoPoints：使用既有草圖端點](https://help.autodesk.com/cloudhelp/2025/ENU/Inventor-API/files/SketchLines_AddByTwoPoints.htm)
- [SketchArcs.AddByCenterStartEndPoint：圓弧方向與端點](https://help.autodesk.com/cloudhelp/2023/ENU/Inventor-API/files/SketchArcs_AddByCenterStartEndPoint.htm)
