Leather Engine was made a long time ago, so modern chart formats aren't supported.
After some testing, I figured out that **Psych 0.6.3** can generate compatible charts, and it's what I used in the Demo.
**Codename Engine** also has the ability to generate compatible charts by exporting to the legacy FNF format (the pre-darnell update format).

Charts themselves need to be very barebones. No events or special notes will be recognized by the parser, so make sure it only has the basic camera events and the notes themselves.
BPM changes are also natively supported, using the "Change BPM" event from base FNF (also present in Psych 0.6.3).
Special notes _can_ work if you put them on the Psych charter, but you'll have to manually replace data in the .json file with a text editor, for it to correspond to a valid special note name inside Leather Engine.

All events are coded within the engine itself on a separate scene. This makes it a bit harder to work with, but a lot more flexible too. That scene can contain as many child nodes as you want, and they can each have very complex scripts and behaviors.
This will be covered more in detail on a different page of this wiki.

Songs and Charts are in the same folder: `VsSonicExeUltimate/Assets/Songs/<song name here>`

![](https://github.com/Olimac31/ExeUltimate-public/blob/main/wiki/imagen_2025-04-30_152123461.png)

Additionally, there's a **Custom Resource** that is necessary for the song's metadata to be usable by the engine.
This allows it to be displayed on the Freeplay menu (res://Scenes/main-week-menu.tscn).


