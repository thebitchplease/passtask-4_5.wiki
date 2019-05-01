Dominant part of the codes have been archived with outlines of what the capacity does and some even have comments to show the designing or return estimations of the capacity. Muddled calculations are additionally furnished with a concise proclamation on what it does. 

In the wake of changing over the code from VB to C#, the principal thing that must be done is to have somebody that knows about the two dialects to ensure that the changed over codes are right. From that point onward, the group should attempt to construct and run the code. In the event that it neglects to run, the issues must be recognized and fixed. This procedure will be rehashed until the program can be effectively ran. At that point, the troubleshooting procedure of the useful and none useful issues of the amusement can start.
# Here is the code without documentation:
## GameResources
`Private Sub ShowLoadingScreen()
        _Background = SwinGame.LoadBitmap(SwinGame.PathToResource("SplashBack.png", ResourceKind.BitmapResource))
        SwinGame.DrawBitmap(_Background, 0, 0)
        SwinGame.RefreshScreen()
        SwinGame.ProcessEvents()
        _Animation = SwinGame.LoadBitmap(SwinGame.PathToResource("SwinGameAni.jpg", ResourceKind.BitmapResource))
        _LoadingFont = SwinGame.LoadFont(SwinGame.PathToResource("arial.ttf", ResourceKind.FontResource), 12)
        _StartSound = Audio.LoadSoundEffect(SwinGame.PathToResource("SwinGameStart.ogg", ResourceKind.SoundResource))
		_LoaderFull = SwinGame.LoadBitmap(SwinGame.PathToResource("loader_full.png", ResourceKind.BitmapResource))
		_LoaderEmpty = SwinGame.LoadBitmap(SwinGame.PathToResource("loader_empty.png", ResourceKind.BitmapResource))
        PlaySwinGameIntro()
    End Sub`

`Private Sub PlaySwinGameIntro()
        Const ANI_X As Integer = 143, ANI_Y As Integer = 134, ANI_W As Integer = 546, ANI_H As Integer = 327, ANI_V_CELL_COUNT As Integer = 6, ANI_CELL_COUNT As Integer = 11

        Audio.PlaySoundEffect(_StartSound)
        SwinGame.Delay(200)

        Dim i As Integer
        For i = 0 To ANI_CELL_COUNT - 1
	        SwinGame.DrawBitmap(_Background, 0, 0)
	        SwinGame.DrawBitmapPart(_Animation, (i \ ANI_V_CELL_COUNT) * ANI_W, (i mod ANI_V_CELL_COUNT) * ANI_H, ANI_W, ANI_H, ANI_X, ANI_Y)
	        SwinGame.Delay(20)
            SwinGame.RefreshScreen()
            SwinGame.ProcessEvents()
        Next i

        SwinGame.Delay(1500)

    End Sub`

`Private Sub ShowMessage(ByVal message As String, ByVal number As Integer)
        Const TX As Integer = 310, TY As Integer = 493, TW As Integer = 200, TH As Integer = 25, STEPS As Integer = 5, BG_X As Integer = 279, BG_Y As Integer = 453

		Dim fullW As Integer

		fullW = 260 * number \ STEPS
		SwinGame.DrawBitmap(_LoaderEmpty, BG_X, BG_Y)
		SwinGame.DrawBitmapPart(_LoaderFull, 0, 0, fullW, 66, BG_X, BG_Y)

		SwinGame.DrawTextLines(message, Color.White, Color.Transparent, _LoadingFont, FontAlignment.AlignCenter, TX, TY, TW, TH)

        SwinGame.RefreshScreen()
        SwinGame.ProcessEvents()
    End Sub`

` Private Sub EndLoadingScreen(ByVal width As Integer, ByVal height As Integer)
        SwinGame.ProcessEvents()
        SwinGame.Delay(500)
        SwinGame.ClearScreen()
        SwinGame.RefreshScreen()
        SwinGame.FreeFont(_LoadingFont)
        SwinGame.FreeBitmap(_Background)
        SwinGame.FreeBitmap(_Animation)
        SwinGame.FreeBitmap(_LoaderEmpty)
        SwinGame.FreeBitmap(_LoaderFull)
        Audio.FreeSoundEffect(_StartSound)
        SwinGame.ChangeScreenSize(width, height)
    End Sub`

`Private Sub NewFont(ByVal fontName As String, ByVal filename As String, ByVal size As Integer)
        _Fonts.Add(fontName, SwinGame.LoadFont(SwinGame.PathToResource(filename, ResourceKind.FontResource), size))
    End Sub`

` Private Sub NewImage(ByVal imageName As String, ByVal filename As String)
        _Images.Add(imageName, SwinGame.LoadBitmap(SwinGame.PathToResource(filename, ResourceKind.BitmapResource)))
    End Sub

    Private Sub NewTransparentColorImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color)
        _Images.Add(imageName, SwinGame.LoadBitmap(SwinGame.PathToResource(fileName, ResourceKind.BitmapResource), True, transColor))
    End Sub

    Private Sub NewTransparentColourImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color)
        NewTransparentColorImage(imageName, fileName, transColor)
    End Sub

    Private Sub NewSound(ByVal soundName As String, ByVal filename As String)
        _Sounds.Add(soundName, Audio.LoadSoundEffect(SwinGame.PathToResource(filename, ResourceKind.SoundResource)))
    End Sub

    Private Sub NewMusic(ByVal musicName As String, ByVal filename As String)
        _Music.Add(musicName, Audio.LoadMusic(SwinGame.PathToResource(filename, ResourceKind.SoundResource)))
    End Sub`

`Private Sub FreeFonts()
        Dim obj As Font
        For Each obj In _Fonts.Values
            SwinGame.FreeFont(obj)
        Next
    End Sub

    Private Sub FreeImages()
        Dim obj As Bitmap
        For Each obj In _Images.Values
            SwinGame.FreeBitmap(obj)
        Next
    End Sub

    Private Sub FreeSounds()
        Dim obj As SoundEffect
        For Each obj In _Sounds.Values
            Audio.FreeSoundEffect(obj)
        Next
    End Sub

    Private Sub FreeMusic()
        Dim obj As Music
        For Each obj In _Music.Values
            Audio.FreeMusic(obj)
        Next
    End Sub

    Public Sub FreeResources()
        FreeFonts()
        FreeImages()
        FreeMusic()
        FreeSounds()
		SwinGame.ProcessEvents()
    End Sub
End Module`
## UtilityFunction
`    Public Sub AddExplosion(ByVal row As Integer, ByVal col As Integer)
        AddAnimation(row, col, "Splash")
    End Sub

    Public Sub AddSplash(ByVal row As Integer, ByVal col As Integer)
        AddAnimation(row, col, "Splash")
    End Sub`

`Private _Animations As New List(Of Sprite)()

    Private Sub AddAnimation(ByVal row As Integer, ByVal col As Integer, ByVal image As String)
        Dim s As Sprite
        Dim imgObj as Bitmap

        imgObj = GameImage(image)
        imgObj.SetCellDetails(40, 40, 3, 3, 7)

        Dim animation as AnimationScript
        animation = SwinGame.LoadAnimationScript("splash.txt")

        s = SwinGame.CreateSprite(imgObj, animation)
        s.X = FIELD_LEFT + col * (CELL_WIDTH + CELL_GAP)
        s.Y = FIELD_TOP + row * (CELL_HEIGHT + CELL_GAP)

        s.StartAnimation("splash")
        _Animations.Add(s)
    End Sub`

`Public Sub UpdateAnimations()
        Dim ended As New List(Of Sprite)()
        For Each s As Sprite In _Animations
            SwinGame.UpdateSprite(s)
            If s.animationHasEnded Then
                ended.Add(s)
            End If
        Next

        For Each s As Sprite In ended
            _Animations.Remove(s)
            SwinGame.FreeSprite(s)
        Next
    End Sub`

`Public Sub DrawAnimations()
        For Each s As Sprite In _Animations
            SwinGame.DrawSprite(s)
        Next
    End Sub

    Public Sub DrawAnimationSequence()
        Dim i as Integer
For i  = 1 To ANIMATION_CELLS * FRAMES_PER_CELL
            UpdateAnimations()
            DrawScreen()
        Next
    End Sub
End Module`