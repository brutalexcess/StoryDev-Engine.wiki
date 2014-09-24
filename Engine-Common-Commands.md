When writing a story, you probably want to know how to execute commands that are available within the engine. Every passages "Text" field/property accepts Haxe code; unfortunately that is all it can accept. Consequently, that means that Passages will only accept Haxe code as input. Writing text like it were an actual passage is just not possible. In a way, Passages are functions in and of themselves.

Below is a list of commands you can use in the text field to execute and cause certain things to happen.

### show(string)
The `show` command displays HTML text into a passage. If you want to know what HTML properties and attributes are accepted, you can find out on the [Flash HTML Text](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/text/TextField.html#htmlText) website.
The show command takes one argument/parameter, which is the text to display in the Passage. This command will only work once. Any repeating commands will reset the text and replace it with the given text.

**Example**
`show('Hello, there!\n\n<b>This text is bold</b>\n<i>This text is emphasised</i>\n<u>And this text is underlined.</u>\n<font color='#f00'>You can also colour text.</font>);`

### appendShow(string)
The `appendShow` command displays HTML text into the Passage, but appends what currently exists, instead of replacing it.

### appendLink(link, command)
The `appendLink` command will create an anchor link within the HTML text with the 'link' for the text, and the 'command' as the Haxe code to execute when the link is clicked in the Passage.

**Example**
`appendLink("My Text", "appendShow('More text.\n');");`

Output in Passage:
`<a href="event:appendShow('More text.\n');">My Text</a>`

### string
Gives you access to the [string](http://api.haxe.org/Std.html#string) function from the Std class.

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

When a sound is played in the same channel as another sound, the latter is replaced by the former.
Give -1 to the 'loops' parameter for an almost infinite loop, or 1 or more for a given number of loops.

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
`showCharImage('character.png');`

### removeCharImage
Hides the display of the character image.

**Example**
`removeCharImage();`

### showBGImage
Displays a background image behind the Passage. This does not reset when a new Passage is displayed.

**Example**
`showBGImage('background.png');`

### removeBGImage
Hides the background image, if any.

**Example**
`removeBGImage();`

### goBack
This returns the player to their last played Passage. Most commonly used on a link.

**Example**
`goBack();`

### save
This saves the current state of the player's progress, which includes the data of all known variables. This can be overwritten - use with caution.

**Example**
`save();`

### load
This loads the previously saved game state.

**Example**
`load();`