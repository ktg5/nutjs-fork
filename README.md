# nutjs-fork
This repo contains forks of complied (aka modules from the `node_modules` folder) of [nut.js](https://github.com/nut-tree/nut.js) & [libnut & libnut-win32](https://github.com/nut-tree/libnut-core), which are used for my open-source repo, [twitchevents-project](https://github.com/ktg5/twitchevents-project). These forks from the "nut-tree" org/team are used for:
    * listening to keyboard & mouse events
    * setting & moving mouse
    * and sending keyboard events

One of the things that's different about this fork is the additions I've added to the `nut-js.MouseClass.move` function. To explain this, within the `libnut` forks there's a function called `moveMouseRelative`, which moves the mouse relative to the point given, rather than moving the mouse to the exact point on the screen. I got this piece of code from [this issue on the nut.js repo](https://github.com/nut-tree/libnut-core/issues/26#issuecomment-932771819). To use said function from `libnut` back into `nut.js`, using the `nut-js.MouseClass.move` function, you can set the `relative` arg. to `true`.

This was a really big need for the twitchevents-project, as one of the first events made--`vote/shake`--would work really terribliy without this `moveMouseRelative` function.

I wanted to put this all into a different repo to make the "Languages" tab on the twitchevents-project repo to not have "C" & "C++" on it, because I don't know those languages at the time of writing. I just took some code from that issue page & somehow put it all together.

xdd
