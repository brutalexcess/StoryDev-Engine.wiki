When writing a story, you probably want to know how to execute commands that are available within the engine. Every passages "Text" field/property accepts Haxe code; unfortunately that is all it can accept. Consequently, that means that Passages will only accept Haxe code as input. Writing text like it were an actual passage is just not possible. In a way, Passages are functions in and of themselves. The `htmlText` added to Passages now applies text that does not have to be code to run. Anything written here will be written to the display of the Passage directly (even Haxe code is not parsed).

Below is a list of commands you can use in the text field to execute and cause certain things to happen.

### show(string)
The `show` command displays text into a passage. It accepts Markdown-style formatting, such as `**` for bold, and `__` for italics. More formatting options will be applied in future patches.

The show command takes one argument/parameter, which is the text to display in the Passage. This command will only work once. Any repeating commands will reset the text and replace it with the given text.

**Example**
`show('Hello, there!\n\n**This text is bold**\n__This text is emphasised__\n__**This text is bold and italicised.**__');`

### appendShow(string)
The `appendShow` command displays HTML text into the Passage, but appends what currently exists, instead of replacing it.

### appendLink(link, command)
The `appendLink` command will create an anchor link within the HTML text with the 'link' for the text, and the 'command' as the Haxe code to execute when the link is clicked in the Passage.

**Example**
`appendLink("My Text", "appendShow('More text.\n');");`

Output when Rendered:
`[[My Text|appendShow('More text.\n');]]`

This will be parsed to only show `My Text`, which when clicked on will execute everything on the right-side of the `|` but the double close brackets.

### gotoPassage
The most common command will most likely be the `gotoPassage(id);` applied to a link like so: `[[Go to Passage of ID 5|gotoPassage(5);]]`.

In JSON, the Passage properties include:
* id - required by the engine, must be unique
* title - Identify your passages easier; does not actually benefit engine
* text - Any functions, such as "gotoPassage(3);", goes in this field
* htmlText - You can apply all of your writing here, without code.

### string
Gives you access to the [string](http://api.haxe.org/Std.html#string) function from the Std class.

### newLine
The `newLine()` function returns a string that represents a new line. You can use this in appendShow() and appendLink() functions to prevent complications and the misinterpretation of links.

**Example**
`appendLink('My Link', 'appendShow(newLine() + "Hello, there!");');`

### trace
Simply displays a message in the console to allow you to debug your interactive story.

**Example**
`trace('Test.');`

### Math
Gives you access to the [Math](http://api.haxe.org/Math.html) class in Haxe.

### playSound
Plays a sound file at the given path at a given channel and determine whether or not it will loop.

playSound(path, channel, loops);

Where 'path' (string) is the path to the file, 'channel' (int) is the channel where the sound is played, and 'loops' (int) is the number of times the sound is played.

Multiple sounds can be played in the same channel.
Give -1 to the 'loops' parameter for an almost infinite loop, or 1 or more for a given number of loops.

Channel number 0 is the channel for Music, controlled by the Music volume in the game engines options menu.
Channel number 1 applies to Sound Effects (SFX).
Channel number 2 applies to Vocals.

**Example**
`playSound('mysound.ogg', 1, -1);`

### stopChannel
Stops the sound in the given channel from playing.

**Example**
`stopChannel(1);`

### modifyChannel
Modifies a given channel's volume and pitch.

**Example**
`modifyChannel(1, 50, 25);`

Modifies the volume to 50% and increases the pitch by 25%.

### showCharImage
Displays an image beside the Passage, displaying a character, at the given path. When the Passage is changed, the display is reset.

**Example**
`showCharImage('character');`

There is also a second parameter: `showCharImage('character.png', true);`

When the second parameter is set to true, it will prevent resizing and relocating the main Passage (if you use the transPassage() function).

### removeCharImage
Hides the display of the character image.

**Example**
`removeCharImage();`

Just like above, there is an optional parameter to set to `true` if you want to keep the Passage location and size intact.

### showBGImage
Displays a background image behind the Passage. This does not reset when a new Passage is displayed.

**Example**
`showBGImage('background');`

### removeBGImage
Hides the background image, if any.

**Example**
`removeBGImage();`

### goBack
This returns the player to their last played Passage. Most commonly used on a link.

**Example**
    goBack();

### rand
The returns a random number between the inclusive lower-bound number (minimum) and the inclusive upper-bound number (max).

**Example**
    number = rand(0, 50);
    trace(number);

Displays a random number between 0 and 50.

### parseJson
You can parse a string and turn it into usable a JSON object. The following example allows you to parse JSON from a string and display a message:

    myJsonString = '{ "message":"This is **some** text." }';
    myObject = parseJson(myJsonString);
    appendShow(myObject.message);

The resulting text in the passage will contain: This is **some** text.

You can add JSON contents to the object like so:

    myObject.array = [0, 4];
    appendShow(myObject.array[1]);

And the result is: 4.

Here is some more complex JSON handling:

    myObject.anotherObject = { message: "The result of 4 + 6 is: ", code: 4 + 6 };
    data = myObject.anotherObject;
    appendShow(data.message + data.code);

This can be stringified into the following output:

    appendShow("New JSON Structure: " + stringifyJson(myObject));

Which results in: `{"message":"This is some text.","array":[0,4],"anotherObject":{"message":"The result of 4 + 6 is: ","code":10}}`

### stringifyJson
Since the Save and Load function on the options menu only accepts Strings and Floats, you can stringify a Dynamic object into its JSON string representation, which can be parsed back into a JSON object when you reload the game. See example above.

### startEvent
The `startEvent(id);` function puts the given Game Event ID onto a loop. When a new passage is displayed, all Game Events within the loop are called.

The following properties apply to a Game Event:
* id - required by the engine
* code - the code to run when called

**Note: This feature is redundant as of version 1.0.5**

### stopEvent
The `stopEvent(id);` function removes the given Game Event ID from the loop. This Game Event will no longer be called when a new passage is displayed.

**Note: This feature is redundant as of version 1.0.5**

### callEvent
The `callEvent(id);` function simply executes the code of the given Game Event.

**Note: This feature is redundant as of version 1.0.5**

### transCharImage
Allows you to change the size and position of the Character Image within a given time frame. The time given will animate the change from its previous position and size, to the given position and size.

**Example**
    transCharImage(40, 50, 400, 300, 3);

Result:
The Location on the x-axis becomes 40, and on the y-axis becomes 50.
The Width becomes 400 and the height becomes 300.
It takes 3 seconds for the image to animate from its previous size and location to these given values.

If you do not set the second parameter of the `showCharImage` function to true, `transPassage` will not take effect. The same applies to `removeCharImage` on the first parameter.

### transPassage
Has the exact same parameters as `transCharImage` but instead affects the Passage size and location.

The best way to apply this is before showing and transitioning the Character Image. The main reason why is because transPassage will not be applied while the Character Image is displayed. This is to prevent the Character Image from ever resizing the Passage automatically while the second parameter of the `showCharImage` is set to true. If the second parameter in the `showCharImage` function remains false, transPassage will never be applied.

An example of the correct order is as follows:
    transPassage(30, 30, __stageWidth * .5, __stageHeight * .9, 1); showCharImage(\"char0\", true); transCharImage(__stageWidth - 80, 30, 70, 350, 1);

As you may notice, __stageWidth and __stageHeight exist in the parameters.

### __stageHeight & __stageWidth
These variables refer to the game's total width and height, allowing you to modify the sizes and locations of the Passage and Character Image based on the percentage of these variables.