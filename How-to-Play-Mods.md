## Modding
https://github.com/fgsfdsfgs/perfect_dark/wiki/Modding

## Mod List
Artifacts link changes with each update and I would delete the old version.  
Download expires in 90 days by GitHub. If it has expired, you will need to build it yourself.

- Carrington Institute Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/9263620852)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/9263649719)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/9/files)
- Perfect Dark Plus Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11106643120)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11106745798)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/1/files)
- GoldenEye X 5e Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/12014819013)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11093562862)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/22/files)
- Kakariko Village Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/10299802233)
/ ~Artifacts (port-net)~
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/13/files)
- All Solos in Multi Mod
  - ~Artifacts (port)~
/ ~Artifacts (port-net)~
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/14/files)
- Perfect Dark Plus + All Solos in Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11109365323)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11109548809)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/15/files)
- All in One Mod (PD Plus, All Solos in Multi, GEX Multi, etc)
  - [Artifacts (port) (Only i686)](https://github.com/jonaeru/perfect_dark/actions/runs/11658491329)
/ [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11988633998)
/ ~[Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11101713794)~
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/16/files)

## All in One Mod (PD Plus, All Solos in Multi, GEX Multi, etc) (WIP)

Last Updated: February 9, 2024

MP Select Random Weapon Mod feature was removed in v0.3.0 because it was added to the game.  
Also, the mod folder "mod_pd+_solos_gex" was renamed to "mod_allinone".

### Step-by-Step Instruction

1. Download the latest release files  
   https://github.com/jonaeru/perfect_dark/releases/tag/allinone-latest
   ![image](https://github.com/user-attachments/assets/64b3e09f-ca96-4486-b4c7-361f1de0d2c6)

2. Put Perfect Dark ROM in the "data" folder (ROM must be in .z64 format)  
   US: `Perfect Dark (U) (V1.1) [!].z64`  
   EU: `Perfect Dark (E) (M5) [!].z64`  
   JP: `Perfect Dark (J) [!].z64`

3. Rename the Perfect Dark ROM  
   US: `pd.ntsc-final.z64`  
   EU: `pd.pal-final.z64`  
   JP: `pd.jpn-final.z64`  
   ![image](https://github.com/user-attachments/assets/47a0d3ba-b2d1-4692-a05b-adb64f28d492)

3. Download the mod folders  
   Please download all_in_one_mods zip file.  
   https://drive.google.com/drive/folders/1eo_SBUDaGa4LNByWj8fbiWrr8ny471Hf

   Or you can also use the mod folders created by Atari-Dude.  
   Atari-Dude mods are updated frequently, so it is recommended to check back periodically.  
   https://drive.google.com/file/d/1wNugFKl-ITXsz7wyjVzbVJgQwDub1Nb_/view?usp=sharing

4. Unzip the zip file and place the "mods" folder as is  
   mods\mod_allinone  
   mods\mod_dark_noon  
   mods\mod_gex  
   mods\mod_kakariko  

5. Run the bat file  
   Note: The 64-bit version has just been created, and the 32-bit version is relatively more stable.  
   ![image](https://github.com/user-attachments/assets/68daf750-139c-4ff2-9465-5251805987ff)

6. No problem if the following are output to `pd.log`  
   ```
    mod dir: ./mods/mod_allinone
    gex mod dir: ./mods/mod_gex
    kakariko mod dir: ./mods/mod_kakariko
    darknoon mod dir: ./mods/mod_dark_noon
   ```