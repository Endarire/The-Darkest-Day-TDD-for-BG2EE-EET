# The Darkest Day Mod for BG2EE & EET

Many thanks to those who have worked on this mod before me, such as Weigo, whose update was the basis of this version.

Thankee to Claude AI for tremendous help in finding and fixing bugs!  Alleluia!

# The Darkest Day change log

## v2.7.0 alpha (maintenance 2026-12-09d, not yet released): no console needed at Mary's door and Orgoth's Tower, Eshpurta reward, Kuiriel, large portraits, Group Warp
- Fix: the door from ARPO10 to Mary Magus's tower (DOOR0153, to MM5102) now opens once Mary's quest is done (tz_TDD_Complete), so you no longer need the console to leave. The old script line was commented out.
- Fix: Orgoth's Tower (DD7001-DD7004) gives the wardstones KEYOR and KEYOR2 back to Player1 if the party has lost one, so the warded doors can no longer shut you in.
- Fix: the Captain of Eshpurta (DDCAPT01) now pays only after all the beasts around the fortress are dead (4 yuan-ti, 2 frost giants and the 6 trolls), tracked by the new global tz_dd2300_beasts. Before, one kill was enough. Old saves where some of them are gone count as done (a creature that no longer exists counts as dead). Each kind also counts as done when no hostile creature of its race (troll, yuan-ti, giant) is left in DD2300, so a beast that is charmed for good, recruited, petrified, imprisoned or replaced by another mod cannot hold the quest up; and two days after giving the job the Captain calls the hunt over anyway (new line @16 in all eight languages).
- New: Kuiriel (DDKUIRIE), the drunken fencer in the Sunlake Inn (DD0119). His dialogue was in TDD but the creature file never was. He appears once, also in saves where the inn was already visited. Name in all eight languages (@217661).
- Fix: Minsc's reply to Kuiriel checked tz_DD_kuiriel, which Kuiriel never set; it now checks DD_kuiriel, so the exchange plays.
- New: large portraits for the 51 talking creatures that had only small ones (Alustriel, Elminster, Errtu, Khelben, Orgoth, the dragons and others): 24 new pictures made from TDD's own small portraits, 169x266 on the Enhanced Editions and 110x170 elsewhere (portraits_large, lib/tdd_large_portraits.tpa). Artemis Entreri gets his large portrait (ARTYL) from the chosen portrait set (components 9060-9063 and the main component). RAZAK01 and TETHTORI still lack their small portrait files.
- Mass Teleport (TZWI626, wizard level 6) is now Group Warp: it carries the whole party to any point the caster picks in the current area (range 32767 instead of 2000). New name and description in all eight languages, also on its scroll (SCRX15). Its old description promised travel to another area, which the spell never did. If the chosen spot cannot be stood on, the engine should place the party at the nearest spot that can (about 75% sure; not yet seen in game).
- Checked against the new Cromwell and Cespenar rule: TDD adds no forge recipes and changes none of the 93 items the base game's recipes use.
- WALKTHROUGH.md: Mary's door, the wardstones, the Eshpurta reward and Kuiriel updated.
- Version string v2.7.0 in the tp2.

## v2.6.1 alpha (maintenance 2026-12-09, not yet released): bugbear bow shot, Eyes of Wrath fix, Ascension Free Action items, walkthrough fixes from online guides
- WALKTHROUGH.md, the Monster's game: the Garnet Gem brings one random monster per party member (Vampire, Mind Flayer, Umber Hulk or Bugbear), not all four; the kill XP and the region and grand totals now use the average (39,036 for six).
- WALKTHROUGH.md, the Monster's game: the eight statues never leave or stop casting; kill the Monster before taking the Bloodstone Gem to keep the room safe.
- WALKTHROUGH.md, Potencius and the mercenaries: scaring them off needs a male elf or half-elf single-class Mage as Player1, then Charisma 14.
- WALKTHROUGH.md, Betrayal in Athkatla: the two-day limit for the Riatavin gatekeeper was removed in maintenance 2026-11-30e; the text no longer says the quest breaks.
- WALKTHROUGH.md: the drow gear that turns to dust is now listed (15 items, DWDUST), no longer marked as a guess.
- WALKTHROUGH.md, Mary Magus: warning that the door to MM5102 may stay shut, with the console workaround `C:MoveToArea("mm5103")`.
- WALKTHROUGH.md, Orgoth's Tower: keep both wardstones; console workaround if one is lost; the stairs follow the map notes.
- WALKTHROUGH.md: AR0300 is named as the Athkatla Docks.
- README.md: removed the known issue about uninstalling component 5 (SPWI954), which is fixed.
- Component 44 (bugbear look): bugbear archers now have a bow shot in all eight directions (new MBUGA4.BAM and MBUGA4E.BAM, copied only when the game lacks them). Made from AI-generated video and converted to the bugbear palette; the mace still shows when they stand, walk or fight in melee.
- Fix: Eyes of Wrath (SPMINTI) struck every creature outside the party on the whole map each round. Now one random eye strikes the nearest enemy each round, when a creature comes within touching distance, as the description says (SPMINTI's contingency targets NearestEnemyOf; SPMINTID targets one creature). Forum report by apprenticepeng, 2016.
- Ascension: when Ascension is installed before TDD, TDD's Free Action items (KIBADAY, KIBAXX, SWZZZ1) get Ascension's protection from the Glabrezu's grab (opcode 206, FINGLAB) too. Found by the install-order test with the Throne of Bhaal mods.
- README.md: notes for Lichdom (install its component 100 after TDD) and Ascension.
- Version string v2.6.1 in the tp2.

## v2.6.0 alpha (maintenance 2026-12-07): Evasion choice, cloud and overhead lists
- New components 9054 and 9055, one choice (user request): TDD's area spells that deal hit point damage and could be dodged allow an Evasion check, the way Sunfire does in Icewind Dale: Enhanced Edition (opcode 324 with SPLPROT.2DA row 63_EVASIONCHECK, put first in the file that deals the damage). Only creatures with Evasion benefit: thieves and monks in IWD:EE, in the Baldur's Gate games only with a mod or tweak that gives Evasion.
- 9054 covers the area spells: Otiluke's Steaming Sphere, Sun Burst, Static Charge, Freezing Hands, Acid Hands, Winds of Pandemonium, Cloud of Pestilence, Ice Storm, Sun Beam, Wall of Thorns' Venom Plume, Otiluke's Acid Cloud and Otiluke's Freezing Sphere, and the learnable copies components 5 and 11 add of them.
- 9055 covers the same, plus the bolts and rays Ice Shard, Searing Light, Sun Scorch, Deep Freeze and Marthammor's Thunderbolts, whose descriptions give one creature as the area of effect.
- Left out on purpose: Mordenkainen's Force Missiles and anything made from Magic Missile (they track their targets), Animate Rocks (deals no damage itself), Heat Metal (heats the weapon in the victim's hand). TDD has no spell called Mordenkainen's Fireball.
- Air Pocket and Otiluke's Force Helm (components 9050 and 9053): Anti-Magic Cloud, Vampiric Mist, Heavy Fog, Cloud of Pestilence and Otiluke's Acid Cloud always count as clouds now, listed by file, so they are found in every install language (before, only their English, French, German and other names found them).
- Otiluke's Force Helm (component 9053): Otiluke's Acid Cloud is on the attacks-from-above list too.
- Explicit Cast Warnings and Swiftblade: this version adds no new spells and no haste effects, so there is nothing to add.
- Version string v2.6.0 in the tp2.

## v2.5.0 alpha (maintenance 2026-12-07): portrait choice
- New components 9060-9063, one choice: the portrait set for Artemis Entreri and Jarlaxle. 9060 Portraits Portraits Everywhere (what the main component installs), 9061 the Drizzt Saga's, 9062 Region of Terror's, 9063 The Darkest Day's own pictures. Region of Terror, the Drizzt Saga, Worgas NPC and Paladins of Faerun offer the same four choices.
- 9063 uses TDD's original ARTYS, WM489S and WM489L from its first download (TDD/dp_portraits/art_mod); they exist in classic sizes only, so the EE sizes are the same pictures scaled up.
- lib/dp_portraits.tpa updated to the shared library with the style choice; the main component's calls are unchanged.
- Version string v2.5.0 in the tp2.

## v2.4.3 alpha (maintenance 2026-12-06): PPE portraits
- Artemis Entreri and Jarlaxle now show the portraits from Portraits Portraits Everywhere (PPE, by Smeagolheart and bob_veng, updated portraits by Greener) instead of the Drizzt Saga's; PPE's set is the new standard for every mod with Drizzt and his companions.
- Same file names (ARTYS, WM489S, WM489L, from `TDD/dp_portraits/art`), resized to 54x84 and 169x266 on the EE games, 38x60 and 110x170 on the classic ones; PPE need not be installed.
- Correction to v2.4.2: Classic Adventures was listed as a mod with these characters; it has none.
- Version string v2.4.3 in the tp2.

## v2.4.2 alpha (maintenance 2026-12-06): same portraits as other mods
- Artemis Entreri and Jarlaxle now show the Drizzt Saga's portraits, like every other mod with Drizzt and his companions (Region of Terror, Worgas NPC, Paladins of Faerun, Classic Adventures). No base game has portraits for them; the Drizzt Saga's come first, then Region of Terror's, then TDD's.
- The main component saves them under TDD's own portrait names, ARTYS (Entreri, small) and WM489S/WM489L (Jarlaxle), from `TDD/dp_portraits/art` (shared `lib/dp_portraits.tpa`): 54x84 and 169x266 on BG2:EE and EET, 38x60 and 110x170 on BG2 and BGT. No creature files change, and the Drizzt Saga need not be installed.

## v2.4.1 alpha (maintenance 2026-12-06): no base-game files overwritten
- Fixed: TDD's kit tables overwrote three base-game kit tables on BG2:EE and EET, CLABFI06 (Dwarven Defender), CLABPA06 (Blackguard) and CLABTH05 (Shadowdancer), so those kits got TDD kits' abilities. All 79 TDD kit tables are now CLTZ*.2DA (for example CLTZFI06), and the kits read those.
- Fixed: on EET and BGT, TDD's MONTBODY script replaced BG2's own one (AR0309, Montaron's body). TDD now patches BG2's script with the same change (the body no longer waits for Xzar's death) and keeps BG2's BodyCreation variable, so a body that was already handed out is not created a second time.
- Fixed: TDD's own leave/rejoin dialogues for Kagain, Kivan, Montaron, Shar-Teel, Xzar and Yeslick were compiled over the game's KAGAIP, KIVANP, MONTAP, SHARTP, XZARP and YESLIP, which on EET belong to the BG1 versions of those companions. They are now TZKAGAIP, TZKIVANP, TZMONTAP, TZSHARTP, TZXZARP and TZYESLIP (PDIALOG rows, .tra files and option 3 follow; BGT keeps adding to the game's own dialogues as before).
- Fixed: on BG2 and BGT (original games), TDD's bronze dragon AI replaced BG2's brown dragon script DRAGBROW; it is now TZDRBROW, used by TDD's dragon DDRAGBRW only.
- DRUIDAD.BCS is compiled only if the game lacks it; every BG2-based game has it and TDD's copy was identical.
- Art: TDD's own versions of ASUMM1X.BAM (used by TDD's spell TZWI726) and CMISC1I.BAM (TDD's Lotus item) are now TZASUM1X and TZMSC1I, so the base-game pictures stay. SPMAGGLO.BAM and BDEATH.BAM, which no TDD file uses, are no longer installed.
- Art and graphics folders: a file with the same name as a base-game file (for example WTSEW.TIS, WTLAVA2.TIS, FLAMBLU2.BAM) is no longer copied over the game's own; TDD's copies of these are identical.
- Frost giant and cyclops animations are copied only when the game lacks them. EET already has both: the frost giant files are identical to TDD's, and 6 of the 20 cyclops files differ, so on EET the cyclops now looks as in EET.
- Result on EET (overwrite scan after a test install of components 0, 1 and 3): no base-game file is replaced whole any more. Before, the scan found 47 (40 animation files and 7 other pictures); the 3 kit tables, the 6 dialogues and the scripts above were replaced too, but changed again after copying, so the scan had counted them as patches. TDD still patches existing files where it must (area scripts, PDIALOG.2DA, KITLIST.2DA and the like).

## v2.4 alpha (maintenance 2026-12-06): scrolls of all divine spells
- New 9230 (recommended): scrolls of all divine spells, from the base game and every mod as far as they can be found, at temples and scroll sellers. TDD's own temples and scroll sellers (BARHEAL, DDTEMPL1, DDPLOTA2, MADEEL, CALITEMP, OVERGOLD, RAZAK01, DDPOTEN1, 3307WIZ, BGSELL1B, CALIMART, SANDRAIN, WARDWIZS, DUEGSAL3) get every spell level; other temples and scroll sellers get spell levels 1-5 in BG1 areas, 1-6 in SoD areas and 1-7 in BG2 areas. The amount follows the scroll stock option installed (9003, 9200-9203), or 1 of each without one.
- 9230 covers every priest spell of levels 1-7 in SPELL.IDS (TDD's own from components 5 and 11 among them), the priest spells in SFO's extended spell list (m_dw_sxd.lua) and those in Olvyn's Class Spell Tool list (M_MEEXSP.lua); spells hidden or removed in HIDESPL.2DA and kit-only spells are left out. A sellable scroll that already casts or teaches the spell is used (TDD's own TDDDVnn scrolls, for example); otherwise a new cast-only scroll is made: TDDPnnn for SPELL.IDS spell 1nnn, TDDEnxx for SFO's SPPRnxx, TDDC + the last 4 characters for a Class Spell Tool spell. A name is sold only once per class group (cleric, druid or both).
- 9230 uses the shared library es_divine (TDD/es_divine/es_divine_all.tpa and es_dscroll.itm), the same code as the component of the same number in Classic Adventures and the Interplan; installing it in several mods adds no duplicates.

## v2.3 alpha (maintenance 2026-12-01): Force Helm against attacks from above
- New 9053: Otiluke's Force Helm protects against attacks from above and falls, also those of other mods (`lib/tdd_spell_cats.tpa`): Comet, Meteor Swarm, Ice Storm, Call Lightning, Flame Strike, Sunray, Storm of Vengeance, Fire Storm, the Bigby's Hand spells and the Spell Revisions versions, OlvynSpells' Meteor Swarm, Summon Cow, Elysium's Tears, Volcanic Eruption and Slime Drop, Shards of Ice's Summon Cow, Made in Heaven's Spark Shower, Martial Adepts' Starfall and D2 Kits' Blizzard, Volcano, Armageddon, Leap and Leap Attack, found by file name or by English name. Spells that only affect the caster are left out; the spells they cast on others count.
- 9053 also gives the helm every cloud protection of 9050, since clouds come from above too; it finds clouds the same way but does not change CLEARAIR.2DA or any cloud spell. With 9050 installed as well, nothing is added twice.
- 9053 with OlvynSpells: the helm blocks fall damage (MEFALDMG and MEFALDRG, opcodes 206 and 318), so creatures falling through Create Pit, Fly, Jump, Levitate or Reverse Gravity don't hurt the wearer, and the wearer takes no fall damage.
- New `lib/tdd_spell_cats.tpa` also holds a prismatic list (Color Spray, Prismatic Spray, Prismatic Sphere, Spell Revisions' Prismatic Mantle) for later use; nothing installs it yet.
- 9050: a cloud spell on a projectile outside CLEARAIR.2DA now switches to a vanilla cloud projectile when that one works the same way (same file size, same bytes in every field that changes what the projectile does; only look and sound may differ), so the game's own cloud list covers it. On the test game no mod projectile matched, so nothing switched there.
- 9050: Cloudburst, Storm of Vengeance and Fire Storm now count as clouds (Storm of Vengeance and Fire Storm by English name only).
- New string @908084 in all 8 setup.tra (English in every language).
- The version string in `TDD.tp2` is now `v2.3 alpha (maintenance 2026-12-01)`.

## v2.0.3 alpha (maintenance 2026-12-01, bug fixes only)
- Fix: Dark Justice (ANTISW), the Anti-Paladin's sword, now lists Blackguards as users in all 8 languages; Blackguards could already equip it, but the description named only Anti-Paladins. The Russian description said "not usable by druid, cleric, mage, thief" instead of who can use it. The English text is reworded.
- Fix: the English Anti-Magic Shell description now says what the spell does: it dispels the caster's own magical effects when it forms, then the caster is immune to all spells of levels 1 to 9, helpful and harmful, and can't cast wizard or priest spells. The other languages are unchanged.
- The version string in `TDD.tp2` is now `v2.0.3 alpha (maintenance 2026-12-01, bug fixes only)`.

## v2.2 alpha (maintenance 2026-11-30b): BG1 NPC choices, Entreri and Jarlaxle doubles, walkthrough in the game
- Fix: the Polish translation showed broken letters. `setup.tra` was UTF-8 encoded twice ("SpĂłjrz" for "Spójrz"), and `tp2.tra` and `worldmap.tra` were Windows-1250 read as ISO-8859-2 (ś, ź, Ś and ą came out as control characters or "š"). All three are repaired; four unused German files are converted from Windows-1252 to UTF-8.
- The BG1 NPC component is now a choice: 1 installs all of TDD's BG1 NPCs as before; new 2 asks about Shar-Teel, Kivan, Xzar and Montaron (together), Kagain and Yeslick one by one (type 1 or 2). The choice is marked NOT RECOMMENDED with other mods that add these characters.
- Both 1 and 2 look for other mods' versions of each character (BG1 NPCs for SoA & ToB, Yeslick NPC, Kivan and Deheriana, The Return of Xzar and Montaron, Lava's Shar-Teel BG2EE, Nicolas Peters' Sharteel NPC for BG2) by their creature files, list them, and ask about that character. There is no preferred version; an unattended install keeps the defaults of 1 (install) and 2 (don't install).
- New 3: Xzar and Montaron can part ways. Dismissing or bringing back one no longer moves the other, Montaron can be asked back on his own, and turning the raised Montaron away no longer makes Xzar leave. Offered only when TDD's own Xzar and Montaron were installed.
- New 44 (installed by default, BG2:EE and EET): bugbears use the Siege of Dragonspear bugbear and bugbear captain looks instead of the hobgoblin look; the animation and sound files are copied only where the game lacks them.
- New 45: Entreri and Jarlaxle doubles. Once Region of Terror's or the Drizzt Saga's Entreri or Jarlaxle has been in the party or is in the same area, TDD's Entreri and Jarlaxle are both named as doubles, with a journal note and a line from the real one (or from the main character). Region of Terror offers the same option as its component 34; whichever is installed second offers it, so the result is the same in either order.
- New 9029 / 9030 / 9031: walkthrough journal notes (off, after starting each quest, or from the start of the campaign), one per quest plus a totals note, in English in every language.
- New 9034 / 9035 / 9036: yellow walkthrough map markers (112) on quest givers and goals, removed as each step is done. BG2:EE and EET only.
- The walkthrough notes and markers for the BG1 NPC quests appear only when that NPC was installed.
- Robilard's three quest rewards (45,000, 120,000 and 300,000 XP, to him alone) now follow the quest XP choice like the other NPC quests: a tenth by default (the main component cuts them through a new `_ROBILARD/XpContract.2da`), TDD 1.14 values with 25, the midpoint with 26 and your percentage with 27. Before, every install gave the full 1.14 amounts. Totals in the README, the walkthrough, the in-game notes and choice 25's name are updated.
- Fix: Kagain's post-dismissal dialogue (KAGAIP) was never compiled; the Kagain/Yeslick part of component 1 copied Kivan's `kivanp.d` instead of `kagaip.d`.
- Fix: each install reused WeiDU's work folder (`weidu_external/workspace/TDD/_<component>`) from earlier TDD installs, so old files there were compiled again; a leftover `KIVANP.D` stopped the Kagain/Yeslick install. The folder is now emptied first.
- Fix: Xzar's and Montaron's post-dismissal dialogues (`compat/tdd/xzarp.d`, `montap.d` and the BGT copies `axzarp.d`, `amontap.d`) had an `ActionOverride(...,SetGlobal("KickedOut","LOCALS",1)` without its closing parenthesis.
- Simplified Chinese text corrections in 26 files (Riatavin dialogues, setup.tra, tp2.tra, worldmap.tra), from pull request 6 on the TDD repository by yoshimo0417.
- Original BG2, ToB and BGT only: the 19 ToB actions and triggers that TDD adds to ACTION.IDS and TRIGGER.IDS are now skipped when the game already defines that name, whatever its parameter names. Before, only the exact text counted, so a game or mod with other wording got a second line. Action 147 uses the IESDP wording RemoveSpellRES(S:RES*), from pull request 9 on the TDD repository by DiabloIORI. No change on BG2:EE or EET, where this part never runs.
- New 46 (EET only): TDD's BG1 companions continue from their Baldur's Gate selves. Where TDD creates Kagain, Yeslick, Shar-Teel, Kivan, Xzar or Montaron (including Xzar's arrival at the Harper door and Montaron's raising), the character from your BG1 game comes instead if he or she was in the party and is alive, with TDD's dialogue, scripts, sounds and equipment and at least TDD's experience; otherwise TDD's own creature appears as before. TDD's six use the BG1 death variables (Kagain, Yeslick, SharTeel, Kivan, Xzar, Montaron) and get EET's Throne of Bhaal transition, so the Fate Spirit can bring them. Adapted from component 90 of BG1 NPCs for SoA & ToB. Install it after option 3 (3 now refuses to install after 46) and after other mods that refer to TDD's companions.
- Fix (EET): the Onset boss script DDGAME03 casts SUMMON_SKELETON_WARRIOR3, a name EET's SPELL.IDS lacks, so that choice compiled to spell 0 and did nothing. When the name is missing, the script now casts its file (SPIN935, number 2935), as BG2:EE does.
- New 9004: the statistics of summoned creatures (level, alignment, hit points, AC, THAC0, attacks, weapon, saving throws, resistances) in the descriptions of TDD's 27 summoning items and spells that have a description, read from the creature files at install, with a note on what can change in play. Install after mods that change creatures. The added stat lines are in English in every language.
- New 9010 / 9011 (BG2:EE and EET): vendor list in the journal and green map markers on TDD's 29 vendors. A marker shows only while the vendor is in the area and goes away when the vendor is gone. The full list with every item and price is in `VENDORS.md`.
- New 9040 (BG2:EE and EET): ESC skips TDD's cutscenes (120 cutscene files, plus the second version of DDPOCT1B). A skipped cutscene still does what it would have done (creatures, items, variables, area moves; walks become jumps) and then goes on as written. It works on the scripts as installed, so the XP options and option 46 are kept; install it after them.
- New 9045 / 9046 (BG2:EE and EET): purple map markers on TDD's BG1 companions who are not in the party, after you have talked to them once: where you first meet Kagain, Yeslick, Shar-Teel and Kivan (9045), plus wherever any of the six waits after leaving the party (9046, needs EEex or IEX installed first).
- New 9050: Air Pocket and Otiluke's Force Helm protect against every cloud (`lib/tdd_cloud.tpa`). Clouds are the projectiles in CLEARAIR.2DA, the list Zone of Sweet Air and Gust of Wind clear; cloud spells of earlier mods are found by CLEARAIR projectile or by cloud words in their names in all TDD languages, and their projectiles go into CLEARAIR.2DA when no other spell or item uses them.
- 9050: both spells get opcode 83 (protection from projectile) for every CLEARAIR projectile and opcode 206 only for clouds that can't be put in CLEARAIR, in each level with that level's duration; clouds of later mods on CLEARAIR projectiles are blocked too.
- 9050 with EEex: an opcode 403 calls `TDDCLOUD` in the new `lua/M_TDDCLD.lua`, which reads CLEARAIR.2DA while the game runs, so clouds that later mods add to CLEARAIR are blocked as well. Without EEex, install or reinstall 9050 after mods that add spells.
- 9050 leaves out healing mists (Mist of Eldath, Cleansing Mist), Cloudburst, Vaporization and Cloud Peak names.
- 9050 also finds clouds centred on the caster, such as a self-centred Stinking Cloud aura or Sub-Zero's Freezing Fog: the spells such a cloud casts or applies count when they have a projectile.
- 9050 counts clouds of acid rain and of hail as clouds (cloud words in all TDD languages), but not "hail of" volleys.
- New 9051 (BG2:EE and EET): the Staff of Law's Snow Storm and Thunderstorm change the weather with opcode 320 and damage enemies around the wielder through new spells POSNOWD and PORAIND (9 cold or electricity, no save) instead of a helper creature's script; Otiluke's Force Helm protects against both (`lib/tdd_staff_of_law.tpa`).
- 9051 also rewrites the Staff of Law's description lines for Snow Storm and Thunderstorm in all 8 languages (new string @908083, each language's own description with those two lines changed); the Russian text, which spoke of five lightning targets and a "Shadow" spell, now matches too.
- New 9052 (BG2:EE and EET): Wall of Force (SPMI104) gets opcode 342 (personal space 7) in each level for that level's duration, so creatures can't walk into its dome (`lib/tdd_wall_of_force.tpa`).
- New strings @908081, @908082 and @908083 in all 8 setup.tra; @908080 now says to install or reinstall 9050 after spell mods.
- Fix: uninstalling the Wizard & Priest Spells component (5) removed EET's SPWI954 and SPWI966 from override and left a `moreWizSlots` folder in the game folder holding them. The component's tracked copy into `moreWizSlots` and its tracked delete of the override files shared WeiDU backup names. The scratch copies are now untracked and the folder is deleted at the end of the install.
- New 11: TDD's Icewind Dale spells are a separate option, not recommended if you will install the Icewind Dale spells of IWDification or Sword Coast Stratagems. It holds the 16 spells that are on their shared Icewind Dale spell list: 8 TDD spells (Entropic Shield, Prayer, Cause Disease, Static Charge, Cloud of Pestilence, Ice Lance, Beltyn's Burning Blood, Suffocation) and the 8 Chronicles of the Sword Coast and Region of Terror spells TDD adds (Cat's Grace, Mordenkainen's Force Missiles, Anti-Magic Shell, Iron Body, Mind Blank, Monster Summoning IV-VI). Component 5 no longer adds them. Without 11, TDD's creatures and items still cast them from their own files.
- Component 11 reuses a spell already in the game under the name IWDification and SCS give it (CLERIC_ENTROPY_SHIELD, WIZARD_SUFFOCATE, WIZARD_ANTIMAGIC_SHELL, WIZARD_MONSTER_SUMMONING_5 / _6) instead of adding a second copy. Install it after component 5: it skips component 5's level-9 slot change when 5 is installed, so 5's own level-9 spells keep their numbers.
- New string @908060 in all 8 setup.tra.
- New: divine scrolls for TDD's new priest spells (levels 1-7), made by components 5 and 11 for the spells they add (69 with both): a copy of the game's priest scroll with the spell's name, description and icon; cleric spells not usable by druids and rangers, druid spells not by clerics and paladins. The scroll stock options (9003, 9200-9203) put them at temples and scroll sellers by spell level; 9210 and 9215 place them like TDD's other scrolls. A spell another mod added first gets no TDD scroll.
- New (BG2:EE and EET): components 5 and 11 register the spells they add (113 with both) with Olvyn's Class Spell Tool, bundled with the fix that hides its placeholder priest spells. Wizard spells go to mages, bards and sorcerers, cleric spells to clerics and paladins, druid spells to druids, rangers and shamans, with their TDD scroll. Other mods that use the tool see TDD's spells.
- New 9020 / 9021 / 9022 / 9023: icon style for TDD's 443 spell, innate and scroll icons: normal (TDD's own), remastered BG style, remastered IWD style, and 9023 the remastered glyphs without the grey plate (needs 9021 or 9022). Drawn from TDD's own icons; HD sizes when Remastered Spell Icons is installed first. `TDD/icons/icon_list.txt` lists each icon and its colour class; `TDD/icons/icon_styles_preview.png` shows the first 72.
- New strings @908070-@908076 in all 8 setup.tra. Translations other than English are new and need a native speaker's check.
- Fix: Faerie Fire (TZPR116) and Freezing Hands (TZPR121) were both added under the name CLERIC_FROST_FINGERS, so Freezing Hands was never added as a learnable spell and the scripts and creatures that should cast Freezing Hands (Kivan, Vesine, CORPMINI) cast Faerie Fire. Faerie Fire is now CLERIC_FAERIE_FIRE_TDD. English name typo "Fearie Fire" fixed.
- es_maint: summon durations under one round are given in seconds (the Staff of Abode's said "for 0 rounds"), and `esm_vendor_markers` has a new `present` switch for vendors that scripts create later.
- New strings @908020-@908021, @908030, @908040-@908046 and @908050-@908051 in all 8 setup.tra. Translations other than English are new and need a native speaker's check.
- New strings @910060-@910076 in all 8 setup.tra for option 46 and option 3's new install-order message.
- New strings @901030-@901043 and @910046-@910051 in all 8 setup.tra, plus `tdd_impostor.tra` and `tdd_xzarmonty.tra` in every language. Translations other than English are new and need a native speaker's check.
- Includes every fix of v2.0.2 alpha (below).
- Fix: the Stone of Elemental Command (QUOST, sold by component 0) cast Summon Water Elemental through the placeholder name SPPR737, which only component 5 turned into a spell, so without 5 it did nothing and with another mod's SPPR737 it cast that spell. Component 0 now gives it its own copy (TDQUOS7).
- Fix: the Forest Hammer (FORESTHM, component 0) casts SPBS3 from the kits component (4); component 0 now installs SPBS3 when the game lacks it.
- Fix: scrolls SCRX17, SCRX24 and SCRX34 (Monster Summoning IV, V, VI) taught file names nothing installs; component 11 now points them at the spells it adds. SCRX18 (Assimilation) taught SPWI730, and component 5 now points it at the priest spell CLERIC_ASSIMILATION and makes it a priest scroll.
- Fix: scrolls SCRX6, SCRX16, SCRX29 and SCRX64 (Cat's Grace, Anti-Magic Shell, Iron Body, Mordenkainen's Force Missiles) taught Check the Bodies file names (CBWI227, CBWI627, CBWI823, CBWI440); component 11 now points them at the spells it adds.
- Fix: component 5 copied about 40 scrolls again from the mod's raw files, which hold TDD 1.14 string numbers, so their names and descriptions became unrelated dialogue lines. The scrolls now keep the names, descriptions and icons component 0 gave them.
- Fix: the Raging Bull scroll (SCRX20) still taught TZWI726 because component 5 patched the Anti-Magic Shell scroll (SCRX16) in its place.
- Fix: the Iron Body scroll (SCRX29) was named and described as Rary's Mnemonic Negator, and the Emotion: Hope scroll (SCRX73) had the description "Duralerant" (wrong lines in `spellscrollscontract.2da`).
- The version string in `TDD.tp2` is now `v2.2 alpha (maintenance 2026-11-30b)`.

## v2.0.2 alpha (maintenance 2026-11-30b, bug fixes only)
- Fix: Faerie Fire (TZPR116) and Freezing Hands (TZPR121) were both added under the name CLERIC_FROST_FINGERS, so Freezing Hands was never added as a learnable spell and the scripts and creatures that should cast Freezing Hands (Kivan, Vesine, CORPMINI) cast Faerie Fire. Faerie Fire is now CLERIC_FAERIE_FIRE_TDD. English name typo "Fearie Fire" fixed.
- Fix: Kagain's post-dismissal dialogue (KAGAIP) was never compiled; the Kagain/Yeslick part of component 1 copied Kivan's `kivanp.d` instead of `kagaip.d`.
- Fix: each install reused WeiDU's work folder (`weidu_external/workspace/TDD/_<component>`) from earlier TDD installs, so old files there were compiled again; a leftover `KIVANP.D` stopped the Kagain/Yeslick install. The folder is now emptied first.
- Fix: Xzar's and Montaron's post-dismissal dialogues (`compat/tdd/xzarp.d`, `montap.d` and the BGT copies `axzarp.d`, `amontap.d`) had an `ActionOverride(...,SetGlobal("KickedOut","LOCALS",1)` without its closing parenthesis.
- Simplified Chinese text corrections in 26 files (Riatavin dialogues, setup.tra, tp2.tra, worldmap.tra), from pull request 6 on the TDD repository by yoshimo0417.
- Original BG2, ToB and BGT only: the 19 ToB actions and triggers that TDD adds to ACTION.IDS and TRIGGER.IDS are now skipped when the game already defines that name, whatever its parameter names. Before, only the exact text counted, so a game or mod with other wording got a second line. Action 147 uses the IESDP wording RemoveSpellRES(S:RES*), from pull request 9 on the TDD repository by DiabloIORI. No change on BG2:EE or EET, where this part never runs.
- Fix (EET): the Onset boss script DDGAME03 casts SUMMON_SKELETON_WARRIOR3, a name EET's SPELL.IDS lacks, so that choice compiled to spell 0 and did nothing. When the name is missing, the script now casts its file (SPIN935, number 2935), as BG2:EE does.
- Fix: uninstalling the Wizard & Priest Spells component (5) removed EET's SPWI954 and SPWI966 from override and left a `moreWizSlots` folder in the game folder holding them. The component's tracked copy into `moreWizSlots` and its tracked delete of the override files shared WeiDU backup names. The scratch copies are now untracked and the folder is deleted at the end of the install.
- Fix: the psionic cutscene in Avaunis' quest (DD3603) and Avaunis' own dialogue and script wait for PSION4 and PSIDARK1-3 to be dead, but `_avaunis/creaturescontract.2da` gave them no death variable, so `Dead()` never fired and the quest could not go on. They now get one.
- Fix: joining Shar-Teel, Yeslick or Adario (Kalvaras) left their KickedOut flag at 1, so the first dismissal showed the rejoin lines instead of the wait-here choice. Joining now resets it.
- Fix: the genie's wish to kill nearby enemies (GENOGENI) used SecondNearestEnemyOfType to TenthNearestEnemyOfType, which shift after each kill and skipped every second enemy; it now kills the nearest enemy of each kind each time. The fourth hobgoblin line killed a kobold.
- Fix: the ride cutscene in Purskal (CUTRID) waited for a variable from Espurta's cutscene that is never set there, so it could stop with the party left behind in DD1900.
- Fix: Dungettin's ogre quest used `dungettinhelp` and `pkHOhom123` in one place and `tz_dungettinhelp` and `tz_pkHOhom123` in the other, so the quest never advanced.
- Fix: after two days the Riatavin gate guard no longer came, which left no way to meet Aramir or the jailer. The guard now always comes.
- Fix: an item in Onset (ARPO06) was put into Container 7, which the area does not have; it now goes into Container 6.
- Fix: the six DEADMAN creatures in Onset were named "Little boy"; they are now "Manifest Spectre", as the author's spawn notes say.
- Fix: Elhan's offer to start Onset of the Darkest Day could come again after it had started or after TDD was done, and taking it again restarted the quest variable. The offer no longer comes while Onset is under way, and taking it moves the quest on once.
- Fix: in Purskal, Alagar's answer that pays 499 gold for the lotus was offered and gave the lotus even when the party had less gold; it now needs 499 gold.
- Fix: Thork, Orfa and the fat man in Purskal (THORK1, PKORFA, PKFATTY2) only had their first lines the first time you spoke to them, so talking to them again after a reload or a break did nothing.
- Fix: buying the Purskal map (DDPKMAP) took 45 gold and gave no map; it now gives the map and goes on to the next line.
- Fix: a zombie in DD3503 was placed outside the map; it now stands inside.
- Fix: the Riatavin captain QCAPTAIN was named "Forp"; he is now Carlon Lendras like the other two copies of him.
- Fix: the Vindicator could not use the Death Reaper (UNDSLAY), the blade the kit is meant to have. Its Generalist bit is now cleared as on TDD's other kit items, the fix ilot posted on the Spellhold Studios forum in 2012.
- Fix: Animate Golem (SPMI116) killed its target but never made the golem, and left the target's override script pointing at a missing file. Its script ANIGOLEM and the four golems ANGOL01-04 ("Flesh Golem") were in the `unused` folder; they are installed again.
- Fix: Black Mantle (SPMI112) did nothing but its visual, and Wall of Force (SPMI104) lacked its hit effect, because they cast SPPR966 and SPPR960, which TDD has as TZPR966 and TZPR960 and never copied. Both are installed now and the spells point at them.
- Fix: Eyes of Wrath (SPMINTID) cast SPPR953-959, which TDD installs as TZPR953-959, so its seven random eye effects never happened.
- Fix: the Priestly Candle of Knowledge (DDPOTNP3) in Purskal cast SPPR417A, which this TDD did not have. The spell is restored from TDD 1.14 as TZPR417A.
- Fix: Cloud of Pestilence (TZPR427) replaced each victim's AI script for good with BPPESTIL, a script that no TDD version or game has. That effect is removed. It was already in TDD 1.14.
- Fix: Heavy Fog (TZWI528) left 15 fog visuals on the targets for good (timing mode 4, delay then permanent), which is the fog that never ended. They now end like the rest of the spell (mode 3).
- Fix: the Manifest Archers (DDMANARC) could crash the game when they attacked. Their bow (DDMANSH2) used the overhand throwing animation without the bow flag; it now uses no melee animation and the bow flag, the fix Lollorian posted on the Spellhold Studios forum in 2012.
- Fix: the Shadow Elf ranger kit had no allowed alignment (TDD 1.14 had a six-value row), so it could not be chosen. It now allows lawful good, neutral good and chaotic good, like TDD's other good ranger kits.
- Fix: Baurian Arathor could fail to appear in the Temple of Talos. TDD's blocks were added at the bottom of AR0904's script, where a vanilla block that stays true can keep them from running; they now go at the top.
- Fix: Tero's casting loop in Onset waits for `tz_fail_spells_Tero`, which nothing set, so it could restart into the cutscene his dialogue starts. His dialogue now sets it first.
- Fix: the Stone of Elemental Command (QUOST, sold by component 0) cast Summon Water Elemental through the placeholder name SPPR737, which only component 5 turned into a spell, so without 5 it did nothing and with another mod's SPPR737 it cast that spell. Component 0 now gives it its own copy (TDQUOS7).
- Fix: the Forest Hammer (FORESTHM, component 0) casts SPBS3 from the kits component (4); component 0 now installs SPBS3 when the game lacks it.
- Fix: scrolls SCRX17, SCRX24 and SCRX34 (Monster Summoning IV, V, VI) taught file names nothing installs; component 5 now points them at the spells it adds. SCRX18 (Assimilation) taught SPWI730, and component 5 now points it at the priest spell CLERIC_ASSIMILATION and makes it a priest scroll.
- Fix: scrolls SCRX6, SCRX16, SCRX29 and SCRX64 (Cat's Grace, Anti-Magic Shell, Iron Body, Mordenkainen's Force Missiles) taught Check the Bodies file names (CBWI227, CBWI627, CBWI823, CBWI440); component 5 now points them at the spells it adds.
- Fix: component 5 copied about 40 scrolls again from the mod's raw files, which hold TDD 1.14 string numbers, so their names and descriptions became unrelated dialogue lines. The scrolls now keep the names, descriptions and icons component 0 gave them.
- Fix: the Raging Bull scroll (SCRX20) still taught TZWI726 because component 5 patched the Anti-Magic Shell scroll (SCRX16) in its place.
- Fix: the Iron Body scroll (SCRX29) was named and described as Rary's Mnemonic Negator, and the Emotion: Hope scroll (SCRX73) had the description "Duralerant" (wrong lines in `spellscrollscontract.2da`).
- The version string in `TDD.tp2` is now `v2.0.2 alpha (maintenance 2026-11-30b, bug fixes only)`.

## v2.1 alpha (maintenance 2026-11-30): TDD 1.14 reward choices and Roxanne's TDDz options
- New group 20 / 21 / 22 for experience from kills: TDD 1.14 values, Midpoint (average of 1.14 and the current value, 60% of 1.14 for most creatures), or Enter a percentage of 1.14. Skipping the group keeps the current values. A creature whose XP another mod changed after TDD is scaled by the same factor.
- New group 25 / 26 / 27 for experience from quests: TDD 1.14 values, Midpoint (55% of 1.14), or Enter a percentage. The 38 rewards are changed in the compiled scripts and dialogues (`_TDD114/questxp.2da`).
- New group 30 / 31 for Fleeques' stat rewards, which TDDz commented out: TDD 1.14 (+1 Strength or Wisdom, then +1 Intelligence) or Midpoint (only the first one).
- Item & Spell Balancing (6) is now a group: 6 changes all 129 listed items as before; new 7 (Midpoint) changes only the 64 that cost more than 5,500 gold in TDD 1.14, and new 8 asks for the gold amount. Skipping the group keeps TDD 1.14's items.
- New 10: the Plate of Smoldering (FLAMPLAT) and the Quiver of Mielikki (MIELIKKI) are installed and sold at the Riatavin forge (3314FRGE), as in TDD 1.14. Without 10 the forge no longer lists them (see v2.0.1).
- Quiver of Mielikki fixes in 10: its 12 create-arrow effects had an amount of 0 (now 1, so a use gives the 3 arrows the description promises), and a roll of 76 matched two chance bands and gave 4 arrows. It stays an amulet-slot item as in TDD 1.14.
- New 40 (installed by default): Riatavin donations change reputation again as in TDD 1.14 (-1 below 2, +1 above 9). Roxanne took this out in TDDz v1.3 (2020).
- New 41 (installed by default): Roxanne's "start Onset outside Suldanessalar". A messenger at the Underdark exit (AR2500) offers the trip to Candlekeep after Elhan's speech. Changed from hers: he answers again while the offer is open, and saying no leaves Elhan's own offer in Suldanessalar in place (in her version a "no" meant Onset could never start).
- New 42 (installed by default): Roxanne's drow item reset from TDDz v1.5. Going back to the Underdark (AR2100) stops the drow item decay timer until the party leaves again.
- New 43 (installed by default): the green dragon (DRAGGREN) breathes the topaz breath (TZPR962) of TDD 1.14 again instead of casting Ice Shard (TZWI427); the switch came with the TDDz v1.3 spell renaming.
- 40-43 use WeiDU's INSTALL_BY_DEFAULT, so WeiDU installs them without asking.
- Fix: Item & Spell Balancing's new choices 7 and 8 skip items that are not in the game, as 6 does since v2.0.1.
- Includes every fix of v2.0.1 alpha (below).
- New strings @910000-@910093 in all 8 setup.tra (English for now), and `tdd114_delay.tra` in every language (Roxanne's translations for Russian and Chinese, English elsewhere; her English grammar fixed).
- New folder `_TDD114` with the code and data tables; the tables were made with a maintainer script (not shipped).
- The version string in `TDD.tp2` is now `v2.1 alpha (maintenance 2026-11-30)`.

## v2.0.1 alpha (maintenance 2026-11-30, bug fixes only)
- Fix: the Swindler kit's merchant bag (SGBAG04) is a container whose store file was never installed; component 4 now installs `SGBAG04.sto` as TDD 1.14 did.
- Fix: Robilard was worth 400,000 XP when killed. `_ROBILARD/CreaturesContract.2da` wrote the value meant for his own experience into his kill XP; it is now left at TDD 1.14's 0.
- Fix: the RIATAMNE quest reward was 100 XP instead of 1,000, because `_RIATAVIN/XpContract.2da` listed the 1.14 value as 1,000 instead of 10,000.
- Fix: Item & Spell Balancing (6) stopped with "resource [SHAR20.itm] not found" when the BG1 NPCs (1) or the kits (4) were not installed, because it tried to make their items undroppable. It now skips items that are not in the game.
- Fix: the Riatavin forge (3314FRGE) listed the Plate of Smoldering and the Quiver of Mielikki, whose item files the main component never installs. They are now taken out of the store when the items are missing.
- Fix: the Staff of Law (POLAW4A) promised protection from fear but had none; it now gives immunity to panic (opcode 24) while equipped, next to its immunities to confusion, petrification and miscast magic.
- `es_maint/es_maint.tpa` replaced with the 2026-11-29 master (adds the summon-stats note, which TDD does not use).
- The version string in `TDD.tp2` is now `v2.0.1 alpha (maintenance 2026-11-30, bug fixes only)`.

## v2.0 alpha (maintenance 2026-11-28b): unique scrolls, potions and wands
- New stock group 9225 Infinite Stock / 9226 Minimum 1 / 9227 Small Number (10) / 9228 Enter a number for TDD's 77 unique scrolls, potions and wands (1 to 3 copies in the game, counting vanilla + TDD; quest items left out). Wizard scrolls go to the level-based scroll sellers; potions and wands to shops selling one of about the same price. Not installing the group keeps them where TDD puts them.
- The 9002 and 9003 groups, 9210 and 9215 now leave out those unique items and the quest items; the list is in `Lib/tdd_unique.tpa` and the README.
- Quest list widened for the stock options: SCRX41 and the 0 gp pots and golem/transmutation items (price 0), and DEADBKX (DD3603 checks for it), next to MMCHAL, SNAKSCR, MAGBOTXX and DDRAVE01-05. The 9002 group now leaves MAGBOTXX and the DDRAVE potions alone too.
- New strings @908012-@908013 in all 8 setup.tra (English for now).
- `es_maint/es_maint.tpa` replaced with the 2026-11-28 (b) master.
- Tested on BG2:EE: 0 9228 (typed 7) 9210, and 0 5 9003 9225 9210; uninstall identical both times. 68 of the 77 went to shops; the README lists the 9 that didn't and why.
- README known issues: the SPWI954 message when uninstalling component 5, and cast-only scrolls (Thunderclap) not placed by the scroll stock options.

## v2.0 alpha (maintenance 2026-11-28): stock choices, shop placement, treasure tables
- 9002 (potions and wands) is now the Infinite Stock choice of a group with 9205 Mod Default, 9206 Mod Default Minimum 1, 9207 Small Number (10) and 9208 Enter a number.
- New scroll group 9003 Infinite / 9200 / 9201 / 9202 / 9203: this mod's spell scrolls at the game's scroll sellers by spell level and in its own shops; MMCHAL and SNAKSCR are left out.
- New 9210: this mod's scrolls and potions also where scrolls of the same level and potions of about the same price are sold (not for a group with Infinite Stock); quest items MMCHAL, SNAKSCR, MAGBOTXX and DDRAVE01-05 are left out.
- New 9215: the same scrolls and potions in the random treasure tables.
- 9000, 9001 and all new options need the main component (0); 9000 moved to the end of the list.
- Component names of 9000-9215 moved into `setup.tra` (@908000-@908011) for every language, in English where no translation exists.
- `_CORE/Core.tpa`: mPIRCOR5.D and mBERNARD.D were copied to override with `COPY +` (no backup), so uninstalling left them behind; plain `COPY` now.
- `es_maint/es_maint.tpa` replaced with the 2026-11-28 master copy.
- README: maintenance components, teleport note, BG1 NPCs for SoA & ToB note, credits and license.
- Tested on BG2:EE: 0 9001 9208 (3) 9203 (4) 9210 9215 9000, and 0 9002 9200 9210; uninstall checked against the backup.

## v2.0 alpha (maintenance 2026-11-26b): documentation
- Documentation: this change log (`CHANGELOG.md`), one block per version, moved out of `README.md`; `README.md` now links to it. `README.md` was already Markdown with real section headings.
- The version string in `TDD.tp2` is now `v2.0 alpha (maintenance 2026-11-26b)`.
- No game files changed.

## v2.0 alpha (maintenance 2026-11-26): source-tag fix for multi-line descriptions
- A description that already had an ITEM SOURCE or SPELL SOURCE line after a line break could get the line a second time when the source-tag component was reinstalled (the check in es_maint/es_maint.tpa used a regular expression in which "." does not match a line break). It now looks for "ITEM SOURCE: " and "SPELL SOURCE: " anywhere in the description (the same check as Check the Bodies 3.3, tested on EET).
- The source tags and the shop options looked only at components 0 to 199 of this mod, so items and spells made by its components numbered 200 or more were not tagged. They now look at components 0 to 9999.

## v2.0 alpha (maintenance 2026-11-25b): bugbear animations
- The mod's two bugbears, `BUGBEAR.CRE` (core component) and `BUGARCH.CRE` (Riatavin component), used the hobgoblin animation (`0x8100`). On EET they now use the Siege of Dragonspear bugbear animation (`0xE267`, `BUGBEAR`, art `MBUG`), the same one SoD's own bugbears (`BDBUGB01` and others) use.
- The change is made only when the game has that animation's art and sounds (`MBUGA1.BAM`, `BUGBR01A.WAV` and the `0xE267` line in `ANIMATE.IDS`). Those files come with Siege of Dragonspear, so EET has them and plain BG2:EE does not. On plain BG2:EE and on the classic games (BG2, ToB, BGT) the bugbears keep the hobgoblin animation.
- The version string in `TDD.tp2` is now `v2.0 alpha (maintenance 2026-11-25b)`.
- Files changed: `TDD/_CORE/Core.tpa`, `TDD/_RIATAVIN/Riatavin.tpa`, `TDD/TDD.tp2`, `README.md`.
- Tested: a throwaway install on EET (rolled back) gave both creatures animation `0xE267`. Not checked in play.

## v2.0 alpha (maintenance 2026-11-25): source-tag fix
- The ITEM SOURCE / SPELL SOURCE component also tagged vanilla items and spells that this mod edits, when those files were only in the game's BIFF archives. WeiDU keeps no backup of such files, and the shared `es_maint` library took "no backup" to mean "made by this mod".
- The same mistake affected the unlimited ammo and unlimited potions and wands components: a vanilla store edited by this mod was treated as one of its own, so all its ammo, or all its potions and wands, became unlimited, not only this mod's.
- `es_maint/es_maint.tpa` now looks each such file up in `chitin.key`. A file listed there is vanilla and gets no tag.
- Tested on EET with a test mod: the edited BIFF-only files `CLCK04`, `SPWI209` and `UDSVIR04` were not tagged; new files were tagged.
- Vanilla files that the old version could tag, from a scan of this mod's code (the scan misses copies with computed file names, so the list may be incomplete):
  - Items and spells: `HALB11`, `RINGLOUP`, `ROSSRING`, `SPIN124`, `SPIN572`, `SPIN655`, `SPIN828`, `SPIN890`, `SPRA301`, `SPWI302`, `SPWI305`, `SPWI613`, `SPWI954`, `SPWISH36`, `SPWISH37`, `SPWISH40`
  - Stores: `HELMPR`, `ROGER`, `TEMPLE`, `UDDUER02`, `WMART2`

## v2.0 alpha (maintenance 2026-11): first maintenance pass
- New optional components:
  - ITEM SOURCE / SPELL SOURCE tags (install after the other components)
  - Unlimited ammunition and thrown weapons in this mod's shops
  - Unlimited potions and wands in this mod's shops
- The setup program was replaced with the current WeiDU release (Windows build of 1 March 2026).
- Tested: the mod was too large to unpack on the test machine, so the new components got WeiDU's parse check only. They were not test-installed or play-tested.
