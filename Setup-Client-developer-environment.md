# Howto setup a suitable development environment for the client-part of JEL

For the clientside of the application any texteditor will do, since all code in written in javascript, HTML and so forth. However basic [syntax highlightning](http://en.wikipedia.org/wiki/Syntax_highlighting) and other developer friendly features may aid and simplify codewriting you should probably go for a developer-oriented editor. Here are but a few suggestions:

## [Sublime Text](http://en.wikipedia.org/wiki/Sublime_Text) (commercial)

_Nice editor with support for HTML5, javascript, Less, Sass, and more...
Costs a few bucks but it's well spent money. Just download and install, and you are set._

Platforms: Linux, Mac OS X, Windows.

### To add Sublime application to Unity in Ubuntu
Create the file /usr/share/applications/sublime_text.desktop and add the following content:
<pre>
[Desktop Entry]
Type=Application
Terminal=false
Name=Sublime Text 2
StartupNotify=true
GenericName=Text Editor
Comment=Edit text files
Exec=/opt/sublimetext-2/sublime_text %U
Icon=/opt/sublimetext-2/Icon/128x128/sublime_text.png
MimeType=text/plain;text/x-chdr;text/x-csrc;text/x-c++hdr;text/x-c++src;text/x-java;text/x-dsrc;text/x-pascal;text/x-perl;text/x-python;application/x-php;application/x-httpd-php3;application/x-httpd-php4;application/x-httpd-php5;application/xml;text/html;text/css;text/x-sql;text/x-diff;x-directory/normal;inode/directory;
Categories=GNOME;GTK;Utility;TextEditor;Application;Development;
Name[en_US]=Sublime Text 2
X-Ayatana-Desktop-Shortcuts=NewWindow;

[NewWindow Shortcut Group]
Name=New Editor Window
Exec=/opt/sublimetext-2/sublime_text --new-window
TargetEnvironment=Unity
</pre>

## [Notepad++] (http://en.wikipedia.org/wiki/Notepad%2B%2B) (Free/GPL)
_Editor that support a variety of programming languages, all for free._

Platform: Windows only

## [Kate] (http://en.wikipedia.org/wiki/Kate_(text_editor) (Free/LGPL)
_Powerful editor build into the KDE environment, good support for HTML, CSS and Javascript._

Platform: Mostly Linux-based operating systems, but have been ported to Mac OS X and Windows.

## [TextMate] (http://en.wikipedia.org/wiki/TextMate) (commercial)
_Popular editor among Mac OS X developers, haven't really tried it myself._

Platform: OS X

## [Webstorm] (http://www.jetbrains.com/webstorm/) (commercial)
_If you're more into a complete IDE, I can recommend Webstorm._

Platforms: Linux, Mac OS X, Windows.

## [Netbeans] (http://en.wikipedia.org/wiki/NetBeans) (Free/GPL)
_A complete Java IDE with good support for HTML5 and Javascript, all for free. The prefered developer IDE for our serverside code that also could be used for clientside development._

Platforms: Linux, Mac OS X, Windows.