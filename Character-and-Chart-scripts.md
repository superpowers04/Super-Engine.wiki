# Scripting:
As of **0.5.0**, you can provide a script with characters or charts. You can use scripts to add custom features and such to the game while only having it effect one song.
To add a script, you just put a script.hscript in the character or song's folder


# What is HScript:
HScript allows the game to run haxe code while the game is running, apart from being dynamicly typed(Not requiring you to specify types), it's really close to Haxe, which itself is a bit like JS syntax if you're used to it.<br> You can find more about [hscript here](https://lib.haxe.org/p/hscript/), [Haxe here](https://haxe.org/) and [haxeFlixel here](https://haxeflixel.com).<br> Most Flixel classes are exposed to song and character hscripts. Many things should hopefully be easy to port from hardcoded to BR HScript.

# Classes exposed to HScript:

Game:
- PlayState (0.5.1+)
- TitleState
- Character
- debug - If the game is in debug mode or not
- makeRangeArray - Alias for numberArray(max:Int, ?min = 0), Makes array filled with numbers(?)


Haxe:
- [Std](https://api.haxeflixel.com/Std.html)
- [Reflect](https://api.haxeflixel.com/Reflect.html)
- [StringTools](https://api.haxeflixel.com/StringTools.html)
 
Flixel:

- [FlxG](https://api.haxeflixel.com/flixel/FlxG.html) (Many subclasses/functions are disallowed for security reasons)
- [FlxMath](https://api.haxeflixel.com/flixel/math/FlxMath.html)
- [FlxEase](https://api.haxeflixel.com/flixel/tweens/FlxEase.html)
- [FlxTween](https://api.haxeflixel.com/flixel/tweens/FlxTween.html)
- [FlxAngle](https://api.haxeflixel.com/flixel/math/FlxAngle.html)
- [FlxTimer](https://api.haxeflixel.com/flixel/util/FlxTimer.html)
- [FlxSound](https://api.haxeflixel.com/flixel/system/FlxSound.html)
- [FlxGroup](https://api.haxeflixel.com/flixel/group/FlxTypedGroup.html)
- [FlxTrail](https://api.haxeflixel.com/flixel/addons/effects/FlxTrail.html)
- [FlxSprite](https://api.haxeflixel.com/flixel/FlxSprite.html)
- [FlxAnimation](https://api.haxeflixel.com/flixel/animation/FlxAnimation.html)
- [FlxBaseAnimation](https://api.haxeflixel.com/flixel/animation/FlxBaseAnimation.html)


# Character methods:
All methods contain a reference to the character as the first argument<br>
- `startSong ()`<br>
- `endSong ()`<br>
- `initScript ()`<br>
- `new ()`<br>
- `update (elapsed)`<br>
- `playAnim (animName)`<br>
- `noteHitSelf (char,note)` Called when a note is hit by the character<br> 
- `noteHitOpponent (char,note)` Called when a note is hit by the opponent<br> 

# Song methods:
All methods contain a reference to playState as the first argument<br>
- `startSong ()`<br>
- `generateSong ()`<br>
- `endSong ()`<br>
- `initScript ()`<br>
- `update (elapsed)`<br>
- `beatHit ()`<br>
- `stepHit ()`<br>

- `strumNoteAdd (Note,Player)` - Called when a strumNote is added. Player(0.5.1+): True is if it's player strumline, false is not
- `noteHit/noteHitDad (char,note)` - Called when a note is hit<br> 
- `noteCreate (note,rawNote)` - Called on note creation, can be used to make custom notes with note.type. rawNote is the rawJson note the game processes<br>

For unknown reasons, characters cannot be modified/accessed through playState.CHAR, You have to use:
- `charGet(charId:Int,field:String)`, charId is the character's ID, field is the field to access, `charGet(0,"curCharacter")` would return BF's character name
- `charGet(charId:Int, field:String, value:Dynamic)`, charId is the character's ID, field is the field to access, Value is the what to set it to.
- `charAnim(charId:Int,anim:String)`, charId is the character's ID, anim is the animation to play.<br>

For charId: 0=BF,1=Opponent,2=GF

# BRtools
You can use BRtools to load sprites and play sounds without having to worry about the chart or character's folder path.<br>
Available methods:<br>
- `BRtools.loadSparrowSprite(x, y, PATH, ANIMATION, LOOP, FPS)` - Loads a xml and png, <br>example: `spacebarthing = BRtools.loadSparrowSprite(0,0,"sprites/spacebar","spacepress",true);`<br>
- `BRtools.playSound(PATH, VOLUME)` - Plays a sound, example: `BRtools.playSound("sounds/Alarm.ogg",1);`
- `BRtools.cacheSound(PATH)`,`BRtools.cacheSprite(PATH)` - loads a sound/sprite into memory. Example `BRtools.cacheSprite("sprites/spacebar");`

- `BRtools.loadSparrowFrames(PATH)` - Loads and returns a FlxAtlasFrames object, can be used to replace the frames of an object if desired <br>
Example: `OBJECT.frames = BRtools.loadSparrowFrames("sprites/object")`
