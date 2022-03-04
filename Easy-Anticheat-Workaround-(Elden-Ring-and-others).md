For games that use Easy Anticheat purely as network protection, this method can be used to have the process show up on the Game Haptics Router Process List.

Method taken from [this Windows Central article](https://www.windowscentral.com/how-disable-anti-cheat-elden-ring):

Assuming Steam is being used (but this should work with most game stores, just change the path):

1. Go to the Steam library location where you installed Elden Ring.
1. Go to steamapps > ELDEN RING > game.
1. Rename start_protected_game.exe to something else. (I added "_original" to the end of the file name.)
1. Make a copy of elden_ring.exe.
1. Rename this newly made copy to start_protected_game.exe.
1. Run the game through Steam as normal.

Elden Ring should display a notice that offline mode has been activated. You should now be able to enjoy the game (albeit a little more) without the anti-cheat software running, but you won't be able to participate in online play.