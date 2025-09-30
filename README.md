## Google Fonts

A font finder, can download and properly cache google fonts or parse local paths, fail-safe

`string findfont(string)` returns an absolute path to a font, string can be a path, local path, '~' path, or google font name.

Follows freedesktop and material design standards, making this enterprize grade; mmmk.

https://fonts.google.com/

```d
unittest{
	"Noto Sans cuneiFoRm".findfont.writeln;
	"Bitcount Grid Double Ink".findfont.writeln;
	"Bebas Neue".findfont.writeln;
	"Bungee Spice".findfont.writeln;
	"Satisfy".findfont.writeln;
	"Righteous".findfont.writeln;
	"~/.config/???/font.ttf".findfont.writeln;
	findfont().writeln;
}
```
