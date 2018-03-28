Pour pouvoir compiler le gamemode il faut utiliser le compilateur de Zeex.

Le compilateur est disponible ici : [https://github.com/pawn-lang/compiler/releases](https://github.com/pawn-lang/compiler/releases)

Il faut ensuite télécharger ces includes, pour pouvoir compiler : 

- [YSI4](https://github.com/pawn-lang/YSI-Includes)
- [easydialog](https://github.com/Awsomedude/easyDialog)
- [sscanf](https://github.com/maddinat0r/sscanf)
- [mysql R41 by BlueG](https://github.com/pBlueG/SA-MP-MySQL)
- [streamer by Incognito](https://github.com/samp-incognito/samp-streamer-plugin)

Vous devez également télécharger les includes correspondant à ces plugins : 

- [sscanf](https://github.com/maddinat0r/sscanf)
- [mysql R41 by BlueG](https://github.com/pBlueG/SA-MP-MySQL)
- [streamer by Incognito](https://github.com/samp-incognito/samp-streamer-plugin)

Il faut ensuite compiler le gamemode de cette manière (path étant le chemin du fichier) : 

`.\pawncc.exe path\Dynamic-Gamemode\gamemodes\DynamicSRP.pwn`