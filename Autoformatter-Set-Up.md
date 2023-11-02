Our autoformatter autoformats your code to meet our [code standards](https://github.com/Decatur-High-GlobalDynamics/Common-Library-And-Wiki/wiki/Code-Standards). To set it up:

First, copy [this](https://raw.githubusercontent.com/Decatur-High-GlobalDynamics/Common-Library-And-Wiki/main/.vscode/java-formatter.xml) URL. It's a link to our config file.

Next, open settings in VSCode by clicking the gear icon in the bottom left, then clicking Settings, or doing [Ctrl] + [,]

Finally, set the following settings:
* Editor: Default Formatter - Language Support for Java(TM) by Red Hat
* Editor: Format On Paste - Checked
* Editor: Format On Save - Checked
* Editor: Sticky Tab Stops - Checked
* Editor: Insert Spaces - Unchecked
* Java > Format > Settings > Profile - 4026Style
* Java > Format > Settings > Url - the URL you copied earlier

You're done! Just go back to a file and hit Ctrl + S to format your code.