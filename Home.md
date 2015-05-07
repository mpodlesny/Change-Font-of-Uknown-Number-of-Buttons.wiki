        Public Sub pubsubResetButtonFonts(f As System.Windows.Forms.Form, btnActive As System.Windows.Forms.Button)

        Dim ctlButton As Control 'button controls
        Dim ctlGroupBox As Control 'group box controls
        Dim fFont As New Font("Microsoft Sans Serif", 8.25, FontStyle.Regular)
        Dim bFont As New Font("Microsoft Sans Serif", 8.25, FontStyle.Bold)

        'all of the buttons that are affected reside in group box controls, therefore we check every group box on the form, then 
        'we check all of the buttons inside the groupbox
        For Each ctlGroupBox In f.Controls
            If (TypeOf ctlGroupBox Is GroupBox) Then
                For Each ctlButton In ctlGroupBox.Controls
                    If (TypeOf ctlButton Is Button) Then
                        ctlButton.ForeColor = Color.Black
                        ctlButton.Font = fFont
                    End If
                Next ctlButton
            End If
        Next

        'set whichever button is clicked to blue and bold
        btnActive.ForeColor = Color.Blue
        btnActive.Font = bFont

    End Sub

The calling function would be paced in a button's click event and would look like the following:
        Private Sub Button1_Click(sender As System.Object, e As System.EventArgs) Handles BUtton1.Click
           pubsubResetButtonFonts(Me, sender)
        End Sub