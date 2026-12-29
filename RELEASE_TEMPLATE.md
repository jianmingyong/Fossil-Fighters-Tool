Change Logs from v2.3.0:
- CLI: Added `--extract-only` option for decompress to speed up extracting nds files only.

Change Logs from v2.4.0:
- GUI: Added recursive compress option so you can put all the related files into their respective folders and compress all in one go.

Extra Files Supported:
- `motion` folder - Containing UI/Sprites.
- `image` folder - Containing Background Images / misc.
- `text` folder - Containing Game Texts.
- `msg` folder - Containing Game Message Texts.

Note:
- For image, you are required to have both the corresponding *_arc.bin file and the target image file in order to work. You will only need to drag the folder containing these files to bulk extract them :)
- For music, you can use https://github.com/Kermalis/VGMusicStudio/releases/tag/v0.2.1 (Require the snd_data.sdat file in `etc` folder)
- For GUI version, decompression DO NOT export extra file other than the origin bin files.
- CLI and GUI version are standalone, they do not depend on each other. Although GUI version do require the dll/so/dylib files in order to run.

For CLI (fftool):
To use this program, simply drag the file / folder that you want to decompress into the `fftool` and it will do the job for you.

For GUI (fftoolgui):
Double click `fftoolgui.exe` or use the console to open the program `./fftoolgui`. Sorry in advance that linux and macOS users will need to use the console to open the program.