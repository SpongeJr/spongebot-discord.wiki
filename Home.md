really rough documentation and style stuff

# style
* semicolons always (no implicit semicolons: "you're better than that" [Google style guide quote])
* Tabs not spaces
* Except when breaking lines, then prefer 2 space indent over flush with last line or indented
* === not ==
* Prefer lines <80 chars. length. Tabs only count for like, 2 spaces though.
* Don't linebreak strings with \
* Use separator //-----... that comes out to 79 chars
* Separators between functions or groups of related functions
* Generally try to match the surrounding code style
* whitespace around binary operators a + b
* no whitespace on unary operators  a++
* Prefer avoiding ECMAScript 6 until all code can be converted

# docs
## spongeBot.{command}s
Anything on the spongeBot object is (potentially) a ! command. Don't put anything there unless you want the user hitting it.

Command format:

.timedCmd: (optional) {
  .howOften: int,
  .gracePeriod: int,
  .failResponse: String (optional)}
}

.cmdGroup: (String) (optional) sets !help category, will appear literally in "Uncategorized" if missing. Capitalize first letter of help groups.

.do: function(message, [parms]) executes when triggered by !
  * message is the Discord.js message object for the message that triggered command, passed along from message handler
  * parms should always expect a String
(and likewise, we should always make life-or-death sure it'll get one)

.help: (String) Short help, shows in full help page, and shows in !help command if .longHelp is missing

.longHelp: (String) (optional) displays in `!help command`. If omitted, .help is used.

.access: (Array) Array of somethings, idk, format to be determined. For now, if this property exists (use 'true' or []) then command will be locked to sponge and arch, and if absent or false command will be available to all