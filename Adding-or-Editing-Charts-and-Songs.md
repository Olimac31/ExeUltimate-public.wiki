Leather Engine was made a long time ago, so modern chart formats aren't supported.

After some testing, I figured out that **Psych 0.6.3** can generate compatible charts, and it's what I used in the Demo. **Codename Engine** also has the ability to generate compatible charts by exporting to the legacy FNF format (the pre-darnell update format).

***

Charts themselves need to be **very barebones**. No events or special notes will be recognized by the parser, so make sure it only has the basic camera events and the notes themselves.

**BPM changes** are natively supported, using the "Change BPM" event from base FNF (also present in Psych 0.6.3). **Special notes** _can_ work if you put them on the Psych charter, but you'll have to manually replace data in the .json file with a text editor, for it to correspond to a valid special note name inside Leather Engine.

All **events are coded within the engine** itself on a separate scene. This makes it a bit harder to work with, but a lot more flexible too. That scene can contain as many child nodes as you want, and they can each have very complex scripts and behaviors.

This will be covered more in detail on a different page of this wiki.

***

**Songs and Charts** are in the same folder: `VsSonicExeUltimate/Assets/Songs/<song name here>`

![](https://github.com/Olimac31/ExeUltimate-public/blob/main/wiki/imagen_2025-04-30_152123461.png)

Additionally, there's a **Custom Resource** that is necessary for the song's metadata to be usable by the engine.
This allows it to be displayed on the Freeplay menu (res://Scenes/main-week-menu.tscn).

![image](https://github.com/user-attachments/assets/b7a754e5-8bd9-407b-ac6c-3797f42b96d2)

The resource in question is called **SongMetadata.gd**, and you can create and edit it inside Godot. You can open it and edit it with a text editor, of course, but working with Godot tools is far easier.

Once you have the **Chart** and **Inst + Voices**, there's **3 additional steps** for it to be properly displayed on the Freeplay Menu:
1) **Add it to the Freeplay Menu array**

![image](https://github.com/user-attachments/assets/0ea5b9ea-fecf-49a0-92cf-7e90dda1ebf1)

2) **Add it to UnlockedSongs.gd**

![image](https://github.com/user-attachments/assets/0ecf433c-8239-4718-a9e7-9d5972575fdf)

3) **Add a thumbnail in the exe_thumbnails.png grid and add it as an animation on the exe_thumbnails.tres SpriteFrames resource.**

![image](https://github.com/user-attachments/assets/22d503f8-de4f-463d-b4b9-7d4998288356)

After that, it's done! Your new song will be displayed on the Freeplay menu and will be playable :)

