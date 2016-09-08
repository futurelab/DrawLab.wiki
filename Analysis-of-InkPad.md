**First of all Thanks for sharing this code Steve Sprang. You are an amazing innovator. The code is a real gift.**

- InkPad uses CGContext to draw things. (Which seems very performant)
- InkPad has Utility code scattered all over the place. Instead of Building purpose built Universal Utility libs
- InkPad has 70k lines of code (pretty solid for a one man job) Great apps has usually > 100k (10k-20k lines are empty)
- InkPad has very little commentary in the code. 
- InkPad is now abandoned code
- I feel that InkPad was built in one go, and then it became too big to manage for one person. 
- There is no explanation in the code for any design decision that was made while building it
- There is some comments in the math heavy classes
- InkPad is built with Obj-c
- InkPad is built for iPhone and iPad in the same app code (which doesn't help making the code more readable)
- InkPad has really long classes. (Some Compartmentalisation would go along way)
- InkPad uses NSNotification to pass messages around in the app
- Classes seem to be very intertwined. WDDrawingController.m for instance. Classes would be much easier to understand if they had one clear purpose. Design patterns would make the code more modular and readable. 
- A lot of generic code could be made re-usable through static functions In Utility classes. Instead very similar code is scattered all over the place
- WDLayer uses CGContext to render its subLayers (CompoundPaths and Paths etc) IT uses tranceperancylayer if the alpha is less than 1.0
- WDUtilities is a Utlity class with reusable methods. But without explaining what each method does it becomes less re-usable
- WDCanvas class has alot of vital parts. Its also the perfect example of lenthy classes that should be broken up
- WdDrawSharpPoint in https://github.com/sprang/Inkpad/blob/develop/Classes/WDCanvas.m is interestig. It probably realigns to draw at whole pixels in variouse devices. 

## Useful findings: 

convert quad to cubic curve: WDUtils.m and // convert quadratic to cubic: http://fontforge.sourceforge.net/bezier.html


## Todo's: 

- Figure out how the CanvasController works
- Figure out how the Undo manager works
- Find sources that inspired InkPad
- Find the boolean path sweeper code. (WDPathFinder seems to small) 

## Epilog: 

It happens to a lot of Software projects. The code gets too inter-winded and complicated and becomes to difficult to manage and improve. It works but it's almost impossible to improve in a meaningful way unless you re-write it from scratch with Modularity as your main focus, and then repurpose some of the re-usable parts. Like Curve fitting algorithms etc. The Eraser tool is pretty good in this regard. 