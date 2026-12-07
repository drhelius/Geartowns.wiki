Geartowns has a built-in **game database**. It recognizes certain CD-ROMs and floppy disks, and knows what they need from the machine: a particular model, more memory, a faster CPU, a certain controller, the MIDI card, a hard disk, or a floppy disk to go with the CD.

Most FM Towns software runs on the default machine, so most games aren't in the database, and they don't need to be.

## How It Works

Geartowns recognizes a CD-ROM by a sample of its first data track. For some discs it can also match the volume label and the creation date. Renaming the image doesn't change that, and neither does converting it to a format that keeps the data. Floppy disks are recognized by the data in their sectors, whatever the image format.

When **Emulator → Machine → Model** is on **Auto**, the database chooses the model of a recognized game. It also supplies these settings when they are on **Auto** too:

- **CPU Speed** and **Main RAM**.
- **FPU**, the math coprocessor.
- **Speed Mode**. When the database picks a 486 or later model, Auto uses high-speed mode.

These settings use the database even when you choose the model by hand:

- **Emulator → Machine → MIDI Card**.
- **Input → FM Towns Ports**.
- **Audio → MIDI Out → Game Music**.

When the database supplies the model, **Emulator → Machine** shows *Game detected* with the name of the game. A notification also tells you what was set for the game, and what it still needs, such as a hard disk or its floppy disk. See [Machine Settings](Machine-Settings#warnings).

Any setting you change by hand for a game wins over the database. See [Per-Game Settings](Per-Game-Settings).

## Reading the Tables

The tables below summarize the database. They use the short names of the models, such as HR for the FM Towns II HR. See [Supported Models](Supported-Models).

An empty cell means that the database asks for nothing there, so the model's default applies. The final amount of RAM is always one the model has.

When the model in the table has no firmware, Auto uses another model and warns you. A game that needs a 486 gets the HR instead, if the HR firmware is found. See [Firmware](Firmware).

The **Prefers 16-bit PCM sound** note means that Auto picks the first model with 16-bit PCM that has its firmware, usually the ME. If there is none, it uses the model in the table.

<!-- BEGIN GENERATED: do not edit by hand, run gen_game_database.py -->

The database recognizes **268** distinct CD-ROM titles and **21** distinct floppy disks. Several images with the same title and settings share one row.

## Machine Settings

These CD-ROMs get these settings when the settings of **Emulator → Machine** are on **Auto**. An empty cell means the model's own default.

| Title | Model | Main RAM | CPU Speed | Notes |
|---|---|---|---|---|
| 4D Driving (FM Towns Marty Rerelease) | Marty |  |  |  |
| Abel - Shin Mokushiroku Taisen | Model 1/2 | 4 MB |  |  |
| Alltynex | MX | 4 MB | 66 MHz | Needs a 486 CPU |
| Alltynex (T-En v1.1) | MX |  | 66 MHz | Needs a 486 CPU |
| Alone in the Dark 2 | Model 1/2 | 4 MB |  |  |
| Appare CD Vol. 1 - Hiryuu no Maki | Model 1/2 | 4 MB |  |  |
| Auto Demo '93 Fuyu | Marty |  |  |  |
| Cubic Sketch V1.1 L10 | Model 1/2 | 4 MB |  |  |
| Cyberia | Model 1/2 | 4 MB |  |  |
| DAPS for Windows | Model 1/2 | 4 MB |  |  |
| ElFish | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| FM Towns II Demonstration CD-ROM '93 Winter (Rev A) | Model 1/2 | 4 MB |  |  |
| FM Towns II Demonstration CD-ROM '94 Spring | Model 1/2 | 4 MB |  |  |
| FM Towns II Demonstration CD-ROM '94 Summer | Model 1/2 | 4 MB |  |  |
| FM Towns Marty Tentou Auto Demo '93 Natsu | Marty |  |  |  |
| Fouge Vol. 2 - Masuo per Masuo - Ikeda Masuo Hanga-shuu (Rerelease) | Model 1/2 | 6 MB |  |  |
| Fujitsu Journal Special Edition By CD-ROM | Model 1/2 | 4 MB |  |  |
| Gadget - Invention, Travel, & Adventure | HR | 8 MB | 20 MHz | Needs a 486 CPU |
| Game Nihonshi - Kakumeiji Oda Nobunaga | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| Game Nihonshi - Tenkabito Hideyoshi to Ieyasu | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| Golf Links 386 Pro | Model 1/2 | 4 MB |  |  |
| Half Moon ni Kawaru made - Ramiyaryou no Nijiiro Tamatebako | Model 1/2 | 4 MB |  |  |
| High C Compiler Multimedia Kaihatsu Kit V1.7 L13 | Model 1/2 | 4 MB |  |  |
| Horde, The | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| Kanade V1.1 L10 (Rev A) | Model 1/2 | 4 MB |  |  |
| Kanade V1.1 L20 | Model 1/2 | 6 MB |  |  |
| Kero Kero Keroppi to Origami no Tabibito | Model 1/2 | 4 MB |  |  |
| Kikai Jikake no Marian - Electric Device Marian | 1F/2F | 8 MB |  |  |
| LiveAnimation V1.1 L10 | Model 1/2 | 4 MB |  |  |
| LiveMovie V1.1 L10 | Model 1/2 | 4 MB |  |  |
| Lunatic Dawn II | Model 1/2 | 4 MB |  |  |
| Mahou Daisakusen | Model 1/2 | 4 MB | 33 MHz | Prefers 16-bit PCM sound |
| Menzoberranzan - Yami no Monshou | Model 1/2 | 4 MB |  |  |
| Microsoft Windows Version 3.1 L10 Operating System (Setup CD-ROM) | Model 1/2 | 4 MB |  |  |
| Microsoft Windows Version 3.1 L11 Operating System (Setup CD-ROM) | Model 1/2 | 4 MB |  |  |
| Microsoft Windows Version 3.1 L12 Operating System (Setup CD-ROM) | Model 1/2 | 4 MB |  |  |
| Might and Magic - Dark Side of Xeen | Model 1/2 | 4 MB |  |  |
| Ms. Detective File 1 - Iwami Ginzan Satsujin Jiken (FM Towns Marty) | Marty |  |  |  |
| Mujintou Monogatari | Model 1/2 | 4 MB |  |  |
| OASYS-Win V2.0 | Model 1/2 | 4 MB |  |  |
| Para Para Paradise (Disc A) (Akane Kouda) | MA | 8 MB | 33 MHz | Needs a 486 CPU, Needs an FPU |
| Para Para Paradise (Disc B) (Kyouko Hisakawa) | MA | 8 MB | 33 MHz | Needs a 486 CPU, Needs an FPU |
| Para Para Paradise (Disc C) (Makoto Siina) | MA | 8 MB | 33 MHz | Needs a 486 CPU, Needs an FPU |
| Pegasus V1.1 L10 (Rev A) | Model 1/2 | 4 MB |  |  |
| Pegasus V1.1 L10 (Rev C) | Model 1/2 | 4 MB |  |  |
| Princess Danger | Model 1/2 | 4 MB |  |  |
| Psychic Detective Series Vol. 3 - Aya (DCCS) | Model 1/2 | 4 MB |  |  |
| Psychic Detective Series Vol. 4 - Orgel (DCCS) | Model 1/2 | 4 MB |  |  |
| Psychic Detective Series Vol. 5 - Nightmare (DCCS) | Model 1/2 | 4 MB |  |  |
| RAC Rally | Model 1/2 |  | 33 MHz |  |
| Ravenloft - Aku no Keshin | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| Reijou Monogatari | Model 1/2 | 4 MB |  |  |
| Return to Zork | Model 1/2 | 6 MB |  |  |
| Samurai Spirits | MA | 4 MB | 33 MHz | Needs a 486 CPU |
| SimCity 2000 | Model 1/2 | 4 MB |  |  |
| Strike Commander | 1F/2F | 8 MB |  |  |
| Strike Commander Plus | Model 1/2 | 6 MB |  |  |
| Super Street Fighter II - The New Challengers | Model 1/2 | 4 MB | 66 MHz |  |
| Super Street Fighter II - The New Challengers (Demo) | Model 1/2 | 4 MB | 66 MHz |  |
| TEATA - Vision | Model 1/2 | 4 MB |  |  |
| Teo - Mou Hitotsu no Chikyuu (Version 1.0) | MX | 8 MB | 66 MHz | Needs a 486 CPU |
| Teo - Mou Hitotsu no Chikyuu (Version 2.0) | MX | 8 MB | 66 MHz | Needs a 486 CPU |
| Theme Park | HR | 4 MB | 20 MHz | Needs a 486 CPU |
| To Your Health! Vol. 1 - Tsubo Relaxation | Model 1/2 | 4 MB |  |  |
| To Your Health! Vol. 2 - Wellness Yoga | Model 1/2 | 4 MB |  |  |
| Toshiyuki Yoshino - Lullaby of BirdLand | Model 1/2 | 4 MB |  |  |
| Towns Graph V2.1 L10 | Model 1/2 | 4 MB |  |  |
| Towns Paint II V1.1 L10 | Model 1/2 | 4 MB |  |  |
| Towns System Software V2.1 L50 (Rev A) | Model 1/2 | 4 MB |  |  |
| Towns System Software V2.1 L51 | Model 1/2 | 4 MB |  |  |
| TownsFullcolor V2.1 L10 | Model 1/2 | 4 MB |  |  |
| TownsMagazine for School Vol. 3 | Model 1/2 | 4 MB |  |  |
| TownsMagazine for School Vol. 5 | Model 1/2 | 4 MB |  |  |
| TownsMagazine Vol. 3 (No. 1) | Model 1/2 | 4 MB |  |  |
| TownsMagazine Vol. 3 (No. 2) | Model 1/2 | 4 MB |  |  |
| Uwaki na Anata - Switch o Irete | Model 1/2 | 4 MB |  |  |
| Viper GTS | HR |  | 20 MHz | Needs a 486 CPU |
| Welcome to FM Towns 1 (Green Disc) | Model 1/2 | 4 MB |  |  |
| Welcome to FM Towns 1 (Red Disc) | Model 1/2 | 4 MB |  |  |
| Wing Commander - Armada | Model 1/2 | 6 MB |  |  |
| Wing Commander II - Vengeance of the Kilrathi - Special Operations 1 & Special Operations 2 | Model 1/2 | 6 MB |  |  |

## Controller Ports

These CD-ROMs get these devices when **Input → FM Towns Ports** is on **Auto**. An empty cell means the usual automatic device for that port. See [Controllers and Mouse](Controllers-and-Mouse#choosing-the-devices).

| Title | Port 1 | Port 2 |
|---|---|---|
| Asuka 120% Excellent - Burning Fest. Excellent |  | Original Gamepad |
| Dennou Ehon - Kyouryuu no Sekai | Mouse |  |
| Enkaiou Ver. 3 - Chikyuu Saidai no Kessen |  | Original Gamepad |
| J. B. Harold Jikenbo 1 - Murder Club DX | Mouse |  |
| Last Survivor |  | Original Gamepad |
| Mad Stalker - FullMetalForce |  | Original Gamepad |
| Manami no Doko made Iku no 2 - Return of the Kuro Pack | Mouse |  |
| Muscle Bomber - The Body Explosion |  | Original Gamepad |
| Muscle Bomber - The Body Explosion (Demo) |  | Original Gamepad |
| Palamedes |  | Original Gamepad |
| Queen of Duelist, The |  | Original Gamepad |
| Queen of Duellist, The (Rev A) |  | Original Gamepad |
| RAC Rally | Mouse |  |
| Super Street Fighter II - The New Challengers | 6 Button Gamepad | 6 Button Gamepad |
| Super Street Fighter II - The New Challengers (Demo) | 6 Button Gamepad | 6 Button Gamepad |
| Toudou Ryuunosuke Tantei Nikki - Ougon no Rashinban - Shouyoumaru San Francisco Kouro Satsujin Jiken | Mouse |  |
| Viper GTS | Original Gamepad |  |

## MIDI Music

With **Emulator → Machine → MIDI Card** on **Auto**, the card is fitted for the titles marked *Fitted*, on models that have a slot for it. **Music** is the kind of MIDI music that **Audio → MIDI Out → Game Music** chooses on **Auto**.

| Title | MIDI Card | Music |
|---|---|---|
| Band-kun | Fitted | MT-32 |
| Euphony II & MTR V1.1 L20 | Fitted |  |
| Genocide^2 - Genocide Square |  | General MIDI |
| J. B. Harold Jikenbo 1 - Murder Club DX |  | General MIDI |
| Might and Magic III - Isles of Terra |  | MT-32 |
| Tele Harmonium - City Lights | Fitted | General MIDI |
| Yubiwa Monogatari Dainikan - Futatsu no Tou |  | MT-32 |

## Hard Disk Installation

These CD-ROMs install to a hard disk. Without a hard disk attached, Geartowns warns when the game starts. See [Hard Disks](Hard-Disks#installing-games).

| Title |
|---|
| Alone in the Dark 2 |
| Cyber Motion |
| Cyberia |
| ElFish |
| Gadget - Invention, Travel, & Adventure |
| Gakuen King - Hidehiko Gakkou o Tsukuru |
| Golf Links 386 Pro |
| Horde, The |
| Menzoberranzan - Yami no Monshou |
| Mugen Houyou |
| OASYS-Win V2.0 |
| Only You - Seikimatsu no Juliet-tachi |
| Para Para Paradise (Disc A) (Akane Kouda) |
| Para Para Paradise (Disc B) (Kyouko Hisakawa) |
| Para Para Paradise (Disc C) (Makoto Siina) |
| Pro Student G (Rerelease) |
| Rance 4.1 - Okusuri Koujou o Sukue! |
| Rance 4.2 - Angel-gumi |
| Return to Zork |
| Running Girls - Hashiri Onna II |
| Strike Commander |
| Strike Commander Plus |
| Teo - Mou Hitotsu no Chikyuu (Version 1.0) |
| Teo - Mou Hitotsu no Chikyuu (Version 2.0) |
| Theme Park |
| Toushin Toshi II - Soshite, Sorekara... |
| Ultima Underworld II - Labyrinth of Worlds |
| Wing Commander - Armada |
| Wing Commander - The Secret Missions & The Secret Missions 2 - Crusade |
| Wing Commander II - Vengeance of the Kilrathi - Special Operations 1 & Special Operations 2 |

## Floppy Disks

These CD-ROMs came with a floppy disk. When the floppy drives are empty, Geartowns shows a notice at power on, at reset and when the CD-ROM is loaded. See [Floppy Disks](Floppy-Disks#games-that-need-a-floppy-disk).

| Title | Floppy Disk |
|---|---|
| 4th Unit Series, The - Wyatt | Boots from its floppy disk |
| 4th Unit Series, The - Wyatt (Demo) | Boots from its floppy disk |
| Air Management - Oozora ni Kakeru | Needs its floppy disk |
| AIV - A Ressha de Ikou 4 | Needs its floppy disk |
| Akiko Gold | Boots from its floppy disk |
| Alice no Yakata CD II | Needs its floppy disk |
| Amaranth III | Optional floppy disk |
| AmbivalenZ - Niritsu Haihan | Needs its floppy disk |
| Angel | Needs its floppy disk |
| Aoki Ookami to Shiroki Mejika - Genchou Hishi | Needs its floppy disk |
| Asuka 120% Excellent - Burning Fest. Excellent | Boots from its floppy disk |
| Atlas II, The | Needs its floppy disk |
| Ayumi-chan Monogatari | Needs its floppy disk |
| Ballade for Maria - Maria ni Sasageru Ballade | Boots from its floppy disk |
| Band-kun | Needs its floppy disk |
| Bible Master - Crash of the BlleotRutz | Boots from its floppy disk |
| Bible Master 2 - The Chaos of Aglia | Boots from its floppy disk |
| California X Party - Joshi Daisei Himitsu Club | Boots from its floppy disk |
| Chiemi + Naomi | Needs its floppy disk |
| CRI StacCard | Boots from its floppy disk |
| Crystal Rinal - Ouma no Meikyuu | Optional floppy disk |
| Custom Mate + Denwa no Bell ga... | Boots from its floppy disk |
| Custom Mate 2 + Itsuka Dokoka de | Boots from its floppy disk |
| Cyber Motion | Needs its floppy disk |
| CyberCity - The Golden Age of Cybernetics | Boots from its floppy disk |
| Daikoukai Jidai | Needs its floppy disk |
| Daikoukai Jidai II | Needs its floppy disk |
| Daisenryaku III '90 (Ninety) | Boots from its floppy disk |
| Dalk | Needs its floppy disk |
| Dengeki Nurse 2 - More Sexy | Boots from its floppy disk |
| Diamond Players | Needs its floppy disk |
| Doki Doki Vacation - Kirameku Kisetsu no Naka de | Boots from its floppy disk |
| Dynamic English 2 - Basic (Disc 1) | Boots from its floppy disk |
| Dynamic English 3 - Upper Basic (Disc 1) (Version 1.0) | Boots from its floppy disk |
| Eight Lakes G.C. (Course Disc) | Needs its floppy disk. Copy protected |
| Emerald Dragon | Boots from its floppy disk |
| Emit Vol. 1 - Toki no Maigo (En,Ja) | Needs its floppy disk |
| Emit Vol. 2 - Inochigake no Tabi (En,Ja) | Needs its floppy disk |
| Emit Vol. 3 - Watashi ni Sayonara o (En,Ja) | Needs its floppy disk |
| Empereur, L' | Needs its floppy disk |
| Engage Errands II - Kouki o Ninau Mono | Optional floppy disk |
| Europa Sensen | Needs its floppy disk |
| F29 Retaliator | Optional floppy disk |
| FM Towns Demonstration CD-ROM '90. Fuyu - The Galaxy of FM Towns | Needs its floppy disk |
| Fujitsu Air Warrior V1.1 | Needs its floppy disk |
| Fujitsu Air Warrior V1.2 | Needs its floppy disk |
| Fujitsu Air Warrior V1.2 L11 (En,Ja) | Needs its floppy disk |
| Fujitsu Air Warrior V2 - Version 2.1 Level 10 (En,Ja) | Needs its floppy disk |
| Fujitsu Habitat V1.1 L10 | Needs its floppy disk |
| Fujitsu Habitat V2.1 L10 | Needs its floppy disk |
| Fujitsu Habitat V2.1 L13A | Needs its floppy disk |
| G5 | Needs its floppy disk |
| G5 (Rev A) | Needs its floppy disk |
| Game Nihonshi - Kakumeiji Oda Nobunaga | Needs its floppy disk |
| Game Nihonshi - Tenkabito Hideyoshi to Ieyasu | Needs its floppy disk |
| Ginga Eiyuu Densetsu III SP | Needs its floppy disk |
| Gou II - Towns Special | Needs its floppy disk |
| Gulf War - Soukouden | Needs its floppy disk |
| Half Moon ni Kawaru made - Ramiyaryou no Nijiiro Tamatebako | Boots from its floppy disk |
| Hanafuda de Pon! | Optional floppy disk |
| Harukanaru Augusta (Course Disc) | Needs its floppy disk. Copy protected |
| Hiouden II | Needs its floppy disk |
| Hyper Address | Needs its floppy disk |
| Hyper Address (Rev A) | Needs its floppy disk |
| Hyper Address Ver. 2.0 | Needs its floppy disk |
| Hyper Land - Doubutsu no Sekai | Needs its floppy disk |
| Hyper Note | Needs its floppy disk |
| Hyper Planet | Needs its floppy disk |
| Hyper Planet for Marty | Needs its floppy disk |
| Idol Project | Boots from its floppy disk |
| Igo Doujou | Needs its floppy disk. Copy protected |
| Inindou - Datou Nobunaga | Needs its floppy disk |
| Iris-tei Serenade | Optional floppy disk |
| Ishin no Arashi | Needs its floppy disk |
| Jinmon Yuugi | Boots from its floppy disk |
| Joshikou Seifuku Monogatari | Boots from its floppy disk |
| Kid Pix Jr. | Needs its floppy disk |
| Kikou Shidan - Panzer Division II | Needs its floppy disk |
| Kouryuuki | Needs its floppy disk |
| Lands of Lore - The Throne of Chaos | Optional floppy disk |
| Leading Company - Keys of the City | Needs its floppy disk |
| Legend of Kyrandia, The | Boots from its floppy disk |
| Lettuce Cooking - Tanoshiku Tsukureru Obentou | Boots from its floppy disk |
| Lip 3 - Lipstick Adventure 3 | Needs its floppy disk |
| Lunatic Dawn II | Needs its floppy disk |
| Manami - Ai to Koukan no Hibi | Boots from its floppy disk |
| Microsoft Windows Version 3.1 L10 Operating System (Setup CD-ROM) | Boots from its floppy disk |
| Microsoft Windows Version 3.1 L11 Operating System (Setup CD-ROM) | Boots from its floppy disk |
| Microsoft Windows Version 3.1 L12 Operating System (Setup CD-ROM) | Boots from its floppy disk |
| Ms. Detective File 1 - Iwami Ginzan Satsujin Jiken (FM Towns Marty) | Boots from its floppy disk |
| Ms. Detective File 2 - Sugata-naki Irainin | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Computer Gakushuu Program) | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Computer Graphics & Music) | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Game Collection) | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Marty WorPro & Marty Hyoukeisan) | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Photo Collection) | Boots from its floppy disk |
| Multimedia Communication Virtual Town - TC-Station (Virtual Town Tsuushin Program) | Boots from its floppy disk |
| NHK Zoku Kiso Eigo - Dai-1-kan | Boots from its floppy disk |
| NHK Zoku Kiso Eigo - Dai-2-kan | Boots from its floppy disk |
| NHK Zoku Kiso Eigo - Dai-3-kan | Boots from its floppy disk |
| Nihongo Microsoft Windows V3.0 with Multimedia Extensions V1.0 L10 | Boots from its floppy disk |
| Nobunaga no Yabou - Bushou Fuuunroku | Needs its floppy disk |
| Nobunaga no Yabou - Haouden | Needs its floppy disk |
| Nobunaga no Yabou - Sengoku Gunyuuden | Needs its floppy disk |
| Nobunaga no Yabou - Tenshouki | Needs its floppy disk |
| Noushuku Angel 120% | Boots from its floppy disk |
| OASYS-Win V2.0 | Needs its floppy disk |
| Planet Harmony | Needs its floppy disk |
| Power DoLLS | Needs its floppy disk |
| Pro Student G | Needs its floppy disk |
| Psychic Detective Series Final - Solitude Gekan | Boots from its floppy disk |
| Psychic Detective Series Final - Solitude Joukan | Boots from its floppy disk |
| Psychic Detective Series Vol. 1 - Invitation (DCCS) | Boots from its floppy disk |
| Psychic Detective Series Vol. 2 - Memories (DCCS) | Boots from its floppy disk |
| Psychic Detective Series Vol. 3 - Aya (DCCS) | Boots from its floppy disk |
| Psychic Detective Series Vol. 4 - Orgel | Needs its floppy disk |
| Psychic Detective Series Vol. 4 - Orgel (DCCS) | Boots from its floppy disk |
| Psychic Detective Series Vol. 5 - Nightmare | Boots from its floppy disk |
| Psychic Detective Series Vol. 5 - Nightmare (DCCS) | Boots from its floppy disk |
| Queen of Duelist, The | Needs its floppy disk |
| Queen of Duellist Gaiden, The + Gaiden Alpha | Needs its floppy disk |
| Queen of Duellist, The (Rev A) | Needs its floppy disk |
| Rance IV - Kyoudan no Isan | Needs its floppy disk |
| Record of Lodoss War - Lodoss-tou Senki - Haiiro no Majo | Boots from its floppy disk |
| Record of Lodoss War - Lodoss-tou Senki II - Goshiki no Maryuu | Boots from its floppy disk |
| Royal Blood | Needs its floppy disk |
| Samurai Spirits | Boots from its floppy disk |
| Sangokushi II | Needs its floppy disk |
| Sangokushi III | Needs its floppy disk |
| Sangokushi IV | Needs its floppy disk |
| Scholar Movie Magazine Soukan-gou | Boots from its floppy disk |
| Schwarzschild | Boots from its floppy disk |
| Sensual Angels | Boots from its floppy disk |
| Shamhat - The Holy Circlet | Boots from its floppy disk |
| Shinjuku Labyrinth | Boots from its floppy disk |
| Shougaku Ongaku (5-6-nensei-you) (Rev A) | Needs its floppy disk |
| Sid Meier's Railroad Tycoon | Needs its floppy disk |
| Silent Service, The - Chinmoku no Kantai | Boots from its floppy disk |
| Soft de Hard na Monogatari | Needs its floppy disk |
| Soft de Hard na Monogatari 2 | Needs its floppy disk |
| Sotsugyou - Graduation '93 | Boots from its floppy disk |
| Speech Trainer V1.0 L10 | Needs its floppy disk |
| StarCruiser II for CD-ROM | Boots from its floppy disk |
| Suikoden - Tenmei no Chikai | Needs its floppy disk |
| Suzaku | Needs its floppy disk |
| Taiken Shiyou! Marty Channel | Needs its floppy disk |
| Taikou Risshiden | Needs its floppy disk |
| Tamashii no Mon - Dante Shinkyoku yori | Needs its floppy disk |
| Tanjou - Debut | Boots from its floppy disk |
| TEATA - Vision | Needs its floppy disk |
| Teitoku no Ketsudan | Needs its floppy disk |
| Teitoku no Ketsudan II | Needs its floppy disk |
| Tenka Gomen | Needs its floppy disk |
| Tenshin Ranma | Optional floppy disk |
| Teo - Mou Hitotsu no Chikyuu (Version 2.0) | Needs its floppy disk |
| Tokio - Tokyo-to Dai-24-ku | Needs its floppy disk |
| Tokyo Sexy Ave. - Tokyo Genshi Machi | Boots from its floppy disk |
| Touch the Music by Casiopea | Needs its floppy disk |
| Towns-Telop | Needs its floppy disk |
| True Heart | Boots from its floppy disk |
| Uchuu Kaitou Funny Bee | Needs its floppy disk |
| Uwaki na Anata - Switch o Irete | Boots from its floppy disk |
| Vain Dream | Boots from its floppy disk |
| Vain Dream II | Boots from its floppy disk |
| Video Koubou V1.3 L10 | Needs its floppy disk |
| Video Koubou V1.4 L10 | Needs its floppy disk |
| Viper GTS | Optional floppy disk |
| Virtuacall | Boots from its floppy disk |
| Virtuacall 2 | Boots from its floppy disk |
| Winning Post | Needs its floppy disk |
| Wizardry - Bane of the Cosmic Forge | Needs its floppy disk |
| Wizardry-V - Heart of the Maelstrom | Needs its floppy disk |
| Wrestle Angels 3 - Mezasu wa Saikyou Dantai! | Needs its floppy disk |
| Wrestle Angels Special | Needs its floppy disk |
| Yami no Ketsuzoku Special - The Predestined Homicides (Rev 2) | Needs its floppy disk |
| Yayoi Umino Presents Private Slave | Needs its floppy disk |
| Yubiwa Monogatari Dainikan - Futatsu no Tou | Needs its floppy disk |
| Yuuwaku | Boots from its floppy disk |
| Zan II - Towns Special | Needs its floppy disk |
| Zan III - Ten'un Ware ni Ari - Towns Special | Needs its floppy disk |

## Recognized Floppy Disks

These floppy disks have entries of their own. An inserted floppy's entry is used when the CD-ROM isn't recognized, or when the CD-ROM's entry is about its floppy disk. Each one sets the machine and the controller ports like a CD-ROM entry does.

| Floppy Disk | Model | Main RAM | CPU Speed | Notes | Port 1 | Port 2 |
|---|---|---|---|---|---|---|
| Abunai Tengu Densetsu (Disk A) | Model 1/2 |  |  |  |  | Original Gamepad |
| Battle Fighters 2 - Yume o Kaketa Tatakai | Model 1/2 | 4 MB |  |  |  |  |
| D.P.S - Dream Program System (Disk 1) | Model 1/2 |  |  |  |  | Original Gamepad |
| Half Moon ni Kawaru made - Ramiyaryou no Nijiiro Tamatebako (Disk A) | Model 1/2 | 4 MB |  |  |  |  |
| Haou Soudatsu Battle Fighters | Model 1/2 | 4 MB |  |  |  |  |
| Microsoft Windows Version 3.1 L10 Operating System (Setup Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Microsoft Windows Version 3.1 L10 Operating System (Setup Disk) (Model MX-MA) | Model 1/2 | 4 MB |  |  |  |  |
| Microsoft Windows Version 3.1 L11 Operating System (Setup Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Microsoft Windows Version 3.1 L12 Operating System (Setup Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Might and Magic - World of Xeen (Install Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Ms. Detective File 1 - Iwami Ginzan Satsujin Jiken (FM Towns Marty) (Disk) | Marty |  |  |  |  |  |
| Psychic Detective Series Vol. 3 - Aya (DCCS) (Key-Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Psychic Detective Series Vol. 4 - Orgel (DCCS) (Key-Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Psychic Detective Series Vol. 5 - Nightmare (DCCS) (Key-Disk) | Model 1/2 | 4 MB |  |  |  |  |
| Rance - Hikari o Motomete (Disk 1) | Model 1/2 |  |  |  |  | Original Gamepad |
| Rance 2 - Hangyaku no Shoujo-tachi (Disk A) | Model 1/2 |  |  |  |  | Original Gamepad |
| Rance 2 Hint Disk | Model 1/2 |  |  |  |  | Original Gamepad |
| Rumstorm | MA |  | 33 MHz | Needs a 486 CPU |  |  |
| Samurai Spirits (Boot Disk) | MA | 4 MB | 33 MHz | Needs a 486 CPU |  |  |
| Shamhat - The Holy Circlet (User Disk) (FM Towns Marty) | Marty |  |  |  |  |  |
| Uwaki na Anata - Switch o Irete (Boot Disk) | Model 1/2 | 4 MB |  |  |  |  |

<!-- END GENERATED -->
