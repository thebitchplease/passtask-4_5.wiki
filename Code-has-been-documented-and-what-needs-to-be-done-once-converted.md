Dominant part of the codes have been archived with outlines of what the capacity does and some even have comments to show the designing or return estimations of the capacity. Muddled calculations are additionally furnished with a concise proclamation on what it does. 

In the wake of changing over the code from VB to C#, the principal thing that must be done is to have somebody that knows about the two dialects to ensure that the changed over codes are right. From that point onward, the group should attempt to construct and run the code. In the event that it neglects to run, the issues must be recognized and fixed. This procedure will be rehashed until the program can be effectively ran. At that point, the troubleshooting procedure of the useful and none useful issues of the amusement can start.
# TOOLS FOR CONVERTING
http://converter.telerik.com/ 

# Things to do after code conversion
Fix the error existed
Adding class name before certain methods
Fix the switch case (removing object keyword)
Add in any missing documentation
Fix method such as missing x and y (SeaGrid)
Download the required files from swingame
Validate functionalities remain the same
Fix code which is unreachable
Repositioned some xml documentation

Missing Code Documentation
Players.cs
public int Hits
public int Score
public IEnumerator GetShipEnumerator()
public virtual void RandomizeDeployment()
IEnumerator IEnumerable.GetEnumerator ()
Ship.cs
public int Column
public Direction Direction
public Ship (ShipName ship)
public void Hit ()
public bool IsDestroyed
public enum ShipName
GameController.cs
private static void PlayHitSequence (int row, int column, bool showAnimation)
private static void PlayMissSequence (int row, int column, bool showAnimation)
GameResource.cs
private static void LoadFonts ()
private static void LoadImages ()
private static void LoadSounds ()
private static void LoadMusic ()
private static void ShowLoadingScreen ()
private static void PlaySwinGameIntro ()
private static void ShowMessage (string message, int number)
private static void EndLoadingScreen (int width, int height)
private static void NewFont
private static void NewImage
private static void NewTransparentColorImage
private static void NewSound
private static void NewMusic
private static void FreeFonts ()
private static void FreeImages ()
private static void FreeSounds ()
private static void FreeMusic ()
public static void FreeResources ()
UnilityFunctions.cs
public static void AddExplosion (int row, int col)
public static void AddSplash (int row, int col)
private static List _Animations = new List ()
private static void AddAnimation (int row, int col, string image)
public static void UpdateAnimations ()
public static void DrawAnimations ()
public static void DrawAnimationSequence ()