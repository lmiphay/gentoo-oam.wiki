### Shortcut Menu Entries

The set of menu entries starting with 'Manager...' and ending with 'Configure Local Sound Server...' are shortcuts to these graphical pulseaudio tools:

* paman
* pavucontrol
* pavumeter
* pavumeter --record
* paprefs

If they are not installed, the menu entries will [appear disabled](https://github.com/christophgysin/pasystray/issues/23).

The tools present in portage can be installed with:

`emerge -av paprefs pavucontrol pavumeter`

[paman](http://0pointer.de/lennart/projects/paman/) was [tree cleaned in 2009.](https://archives.gentoo.org/gentoo-dev-announce/message/9a3f2bbc5445ad5271cf7a6c1a0de86d)