        /battleships/
          build.sh - Compiles program  
          clean.sh - Removes files from Bin folder  
          run.sh - Executes battleships game
          contributors.txt - Credits 
          out.txt - Compiler output 
          README.md - Notes for user before using
        /bin/
        /lib/
          cygpath
          SwinGame.dll
          SwinGame.dll.mdb
          /godly/
            libSGSDK.dylib
          /mac/
            libSGSDK.dylib
          /sdl13/
            libSGSDK.dylib
          /win/
            jpeg.dll
            libfreetype-6.dll
            libogg-0.dll
            libpng12-0.dll
            libpng13.dll
            libtiff-3.dll
            libvorbis-0.dll
            libvorbisfile-3.dll
            mikmod.dll
            ogg.dll
            SDL.dll
            SDL_gfx.dll
            SDL_image.dll
            SDL_mixer.dll
            SDL_net.dll
            SDL_ttf.dll
            SGSDK.dll
            smpeg.dll
            swingame.rc
            zlib1.dll
        /resources/
            /animation/
                splash.txt - SwinGame splash animation
                startup.txt - SwinGame splash screen on startup
            /bundles/
                FileDialog.txt
                splash.txt - Load resources used for splash screen
            /fonts/
                arial.ttf - Font type
                cour.ttf - Font type
                ffaccess.ttf - Font type
                maven_pro_regular.ttf - Font type
            /images/
                28x.png - Images for battleships game
                5x.jpg - Images for battleships game
            /panels/
                FileDialog.txt
            /sounds/
                error.wav - Sound for error
                hit.wav - Sound for hit battleship
                horrordrone.mp3
                lose.wav - Lost game sound
                sink.wav - Sunken battleship sound
                SwinGameStart.ogg - Swingame Start .OGG file type
                SwinGameStart.wav - Swingame Start .WAV file type
                watershot.wav - Missed battleship sound
                winner.wav - Won game sound
            highscores.txt - High Scores records
            SwinGame.ico - Swingame Icon
            SwinGame.icns

        /src/
            /Model/
                AIHardPlayer.vb - Code for Hard AI
                AIMediummPlayer.vb - Code for Medium AI
                AIOption.vb - Code to set AI difficulty
                AIPlayer.vb - AI Player functions
                AttackResult.vb - Returns result after shot
                BattleShipsGame.vb - Main Game Control
                Direction.vb - Orientation of ship
                ISeaGrid.vb - Grid Interface (readonly)
                Player.vb - Player settings e.g. own grid and enemys grid
                ResultOfAttack.vb - Returns attack results
                SeaGrid.vb - Game Grid
                SeaGridAdapter.vb - Changes grid to add ships where water should be and masks positions.
                Ship.vb - Types and attributes of ships
                ShipName.vb - Ship names
                Tile.vb - Info on each tile
                TileView.vb - Visibility statuses for tiles
            DeploymentController.vb - Controls players actions in deployment phase
            DiscoveryController.vb - Controls handled in battle phase
            EndingGameController.vb - Controls for end of game
            GameController.vb - Controlling game, managing user input and displaying current state of game
            GameLogic.vb - Initiates and loads the game
            GameResources.vb - Loads the game resources
            GameState.vb - State of game
            HighScoreController.vb - Controls and displays high scores
            MenuController.vb - controls and draws user interface
            UtilityFunctions.vb - Utility and drawing for mouse
        /tmp/