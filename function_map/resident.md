# Resident functions

Status: draft, 2026-12

[Overview and how to read this list](README.md). Addresses are run addresses in V1.7.8. "?" after a name: the purpose is
inferred from what the code does. Everything here is [AP30, code].

Section 0 is always in memory: drivers, file systems, drawing, text, keys, power and the task system.

## ADC

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03061288` | 84 | `Adc_Stop` ? |  |
| `0x030612DC` | 108 | `Adc_Wake` ? |  |
| `0x03061348` | 36 | `Adc_PowerOn` ? | No callers: reference voltage, clock gates, ADC power on |
| `0x0306136C` | 54 | `Adc_ResetState` ? | USB overlay: resets the ADC state machine and starts a conversion |
| `0x030613BC` | 132 | `Adc_Tick` ? | Starts next SARADC conversion |
| `0x030614C0` | 22 | `Adc_TestAndClearReady` | Bit ch of flags @0x030040e4+8 |

## Backlight

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054654` | 12 | `Backlight_IsOff` | 1 while the backlight is off (screen off) |
| `0x03065B78` | 14 | `Backlight_SetLevel` | Pwm_SetDuty(0, g_backlight_duty_table[level], 15000) |
| `0x03065B86` | 44 | `Backlight_On` |  |
| `0x03065BB2` | 18 | `Backlight_Off` |  |
| `0x03065BC4` | 18 | `Backlight_ResetIdle` | 67 callers (any key/UI activity) |
| `0x03065BD6` | 6 | `Backlight_Hold` |  |
| `0x03065BDC` | 6 | `Backlight_ClearMsg1d` ? |  |
| `0x03065BE2` | 6 | `Backlight_SetMsg1d` ? |  |
| `0x03065BE8` | 118 | `Backlight_AutoOffService` | From Os_SystemService: after the timeout (or msg 0x16 = power key) -> backlight off, msgs 0x17/0x15, g_key_lock_enabled = 1 |

## Battery

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03065CCC` | 102 | `Battery_CheckChargeFull` ? | GPIO2_3 high for more than 20 samples (one every 5 s) = battery full |
| `0x03065E02` | 316 | `Battery_Service` | Level 0-4 from g_battery_mv_table; &lt; 3450 mV for 21 samples -> msg 0x1b (low battery); level change -> msg 0x1e; charging -> animated level |
| `0x03066902` | 66 | `Battery_AdcService` | ADC ready -> Battery_Service; low battery (msg 0x1b) -> popup / power off |

## Bluetooth module link

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030517C0` | 34 | `BtLink_SendFrame` ? | Console_PutByte (UART1 = Bluetooth link) x length at 0x03004104 |
| `0x030517E2` | 50 | `BtLink_SendFixedFrame` ? | No callers; frame 55 01 02 01 00 02 AA 00 |
| `0x0305382A` | 38 | `BtLink_UartInit` | Uart_Setup(3 = UART1A, 115200, 8, 0) + Uart_SetIer(1, ...); called only from overlay 112 (BT Music) |
| `0x03066946` | 34 | `BtLink_QueueCmd2` ? | Frame 'C' a '0' b, msg 0x1b2 |
| `0x03066968` | 34 | `BtLink_QueueCmd` ? | Frame 'C' a '0' '0', msg 0x1b2 (BT Music overlay 112) |
| `0x0306698A` | 8 | `BtLink_SendRaw` ? | (buf, len) |
| `0x03066992` | 490 | `BtLink_Service` | From Os_SystemService: sends queued frames (msg 0x1b2), periodic poll every 5 s |

## Charging

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03062A22` | 2 | `Charge_Stub0` ? | Empty |
| `0x03062A24` | 2 | `Charge_Stub1` ? | Empty |
| `0x03065C80` | 76 | `Charge_Start` ? | GPIO1_0 high (unless 0x03022846 set), resets the full-detect counters |
| `0x03065D32` | 52 | `Charge_Stop` ? | No callers: GPIO1_0 low |

## Chinese Checkers

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054F00` | 84 | `ChineseCheckers_Service` | Chinese Checkers (task 30, overlay 97: its entry-window callbacks live in section 0); resident helper of game overlay 97 [?]: board state 0x03023be0.., calls 0x030818a4 |
| `0x03054F54` | 478 | `ChineseCheckers_Key` | Chinese Checkers (task 30, overlay 97: its entry-window callbacks live in section 0); key handler of the same game: 17-wide board at 0x03023bf4, msg 0x189 |
| `0x03055132` | 212 | `ChineseCheckers_Paint` | Chinese Checkers (task 30, overlay 97: its entry-window callbacks live in section 0); msgs 0x186/0x189 -> redraw (calls section 97 0x03081d3e/0x03081db0) |
| `0x03055206` | 34 | `ChineseCheckers_Init` | Chinese Checkers (task 30, overlay 97: its entry-window callbacks live in section 0); section 97 init, msg 0x186, Backlight_Hold |
| `0x03055228` | 20 | `ChineseCheckers_Deinit` | Chinese Checkers (task 30, overlay 97: its entry-window callbacks live in section 0); Backlight_ResetIdle |

## Clock manager

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03067818` | 118 | `ClockMgr_BeforeChange` |  |
| `0x0306788E` | 66 | `ClockMgr_SetAfterProcess` ? | After a clock change: tell core B (A2B cmd 4), resume DMA ch0-4, DeferredIsr_Unblock |
| `0x030678D0` | 702 | `ClockMgr_ApplyConfig` ? | PLL / dividers / core-B clock; re-applies SysTick_SetPeriodMs |
| `0x03067B90` | 328 | `ClockMgr_Recompute` | Highest requirement among active modules -> clock config |
| `0x03067E12` | 10 | `ClockMgr_ResetDeferral` ? |  |

## Clocks and resets

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03051FD4` | 60 | `Cru_CpuPllOutDividers` ? | CPU PLL helper of the clock manager: picks the two output dividers |
| `0x03052010` | 128 | `Cru_CpuPllRefDivider` ? | CPU PLL helper of the clock manager: picks the reference divider of the 24 MHz crystal |
| `0x03052090` | 40 | `Cru_ApllToSlowMode` ? | Before reboot: CRU_MODE_CON slow, CLKSEL0/1 defaults, APLL power-down |
| `0x030520B8` | 478 | `Cru_SetApll` ? | (hz, cfg\*): program APLL + system dividers; hz &lt;= 24 MHz -> run from the crystal |
| `0x03052296` | 6 | `Cru_GetPllHz` ? | Returns g_pll_hz |
| `0x0305229C` | 102 | `Cru_SetClkSel0Div` ? | No callers: CLKSEL0 divider from PLL or 480 MHz (USB PHY clock) |
| `0x03052442` | 8 | `Cru_StoreSysclkA` ? | Copies g_sysclk_hz into 0x030065f0 (ClockMgr_ApplyConfig) |
| `0x0305244A` | 8 | `Cru_StoreSysclkB` ? | Copies g_sysclk_hz into 0x030065f4 |
| `0x03052452` | 8 | `Cru_StoreSysclkC` ? | Copies g_sysclk_hz into 0x030065f8 |
| `0x03052466` | 6 | `Cru_GetSysclkHz` ? | Returns g_sysclk_hz |
| `0x0305246C` | 6 | `Cru_GetStclkHz` ? | SysTick reference clock (used by SysTick_SetPeriodMs) |
| `0x03052490` | 174 | `Cru_SetClockRate` ? |  |
| `0x0305253E` | 18 | `Cru_GetClockRate` | Cached rates at 0x03006630 / 0x03006634 |
| `0x03052550` | 38 | `Cru_SetI2sMclkSrc` ? | CLKSEL3 bit12: 1 = 12 MHz, 0 = fractional/PLL source |
| `0x0305257C` | 188 | `Cru_SetI2sClk` ? | CLKSEL4: I2S clock source/divider |
| `0x0305268E` | 32 | `Cru_SetClkSel6Div24M` ? | CLKSEL6 divider from 24 MHz (called from the LCD/boot overlay 1 init) |
| `0x0305287C` | 530 | `Cru_SetUartClk` ? | CLKSEL9...: UART clock source (24 MHz or PLL) and divider |
| `0x03052A98` | 6 | `Cru_GetApbClkHz` ? | Returns 0x030065ec; I2C speed setup |
| `0x03052A9E` | 6 | `Cru_GetApbClkHz2` ? | Identical copy; PWM duty setup |
| `0x03052AB0` | 112 | `Cru_ClockGate` |  |
| `0x03052B56` | 34 | `Cru_SetModeConBit5` ? | CRU_MODE_CON bit5 (1 -> clear, 2 -> set); used by I2s_Setup |

## Console

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030535A0` | 36 | `Console_PutByte` | Uart_Write(1, &c, 1) with a busy flag |
| `0x030535C6` | 2 | `Console_NullPutc` | `bx lr`: the putc that Printf uses -> printf output discarded |
| `0x030535C8` | 208 | `Console_PutcTimestamped` | Adds a "[time]" prefix after newlines; NO callers in this build (debug-build leftover) |

## CS43198 DAC

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03051BE0` | 88 | `Dac_SetClocking` ? |  |
| `0x03051C38` | 52 | `Dac_ClearBits` ? |  |
| `0x03051C6C` | 30 | `Dac_LoadRegTable` | 73 (reg, value) pairs at 0x0306e544 |
| `0x03051F8E` | 28 | `Dac_Open` | Clears the DAC state, writes the first register, then runs the power-on register sequence |
| `0x030621FC` | 116 | `Dac_WriteReg` | I2C frame: reg>>16, reg>>8, reg, 0x01, val |
| `0x03062270` | 102 | `Dac_ReadReg` |  |
| `0x030622D6` | 2 | `Dac_Stub0` ? | Empty |
| `0x030622E0` | 2 | `Dac_Stub1` ? | Empty |
| `0x030622E2` | 2 | `Dac_Stub2` ? | Empty |
| `0x030622E4` | 244 | `Dac_SetSampleRate` |  |
| `0x030623DA` | 50 | `Dac_SetFilterMode` ? | DAC reg 0x090000 |
| `0x03062418` | 22 | `Dac_SetOption` ? | DAC reg 0x080000 from settings block byte 0x03022b7b |

## Dbg

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030536A0` | 92 | `Dbg_HexDump8` ? | No callers: Printf hex/char dump, 16 bytes per line (output goes nowhere in this build) |
| `0x030536FC` | 120 | `Dbg_HexDump16` ? | No callers: same, 8 u16 per line |
| `0x03053774` | 106 | `Dbg_HexDump32` ? | No callers: same, 4 u32 per line |

## Decoder front end

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03051A46` | 2 | `Decoder_Stub0` ? |  |
| `0x03051A4C` | 2 | `Decoder_Stub1` ? |  |
| `0x03051BDE` | 2 | `Decoder_Stub2` ? | Empty |

## Deferred interrupts

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030670F4` | 8 | `DeferredIsr_ClearRequestCount` ? | 0x03022efe = 0 |
| `0x030671C4` | 100 | `DeferredIsr_Block` | Paired with DeferredIsr_Unblock. |
| `0x03067228` | 100 | `DeferredIsr_Unblock` |  |
| `0x0306728C` | 38 | `DeferredIsr_Raise` | PendSV-based deferred interrupt: pend PendSV (Int_SetPending(14)) unless deferred interrupts are blocked, then mark pending (0x03022efd) |

## Directories

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305A6B4` | 234 | `Dir_CountFolders` ? | Counts the subdirectories; skips the folder "RECORD" |
| `0x0305A79E` | 412 | `Dir_CountFoldersExFat` ? | The same for exFAT |
| `0x0305A93A` | 498 | `Dir_Enter` ? | Changes into a directory |
| `0x0305AB60` | 358 | `Dir_NextSubdir` ? | Depth-first traversal using the g_dir_level stack (max 8 levels) |
| `0x0305ACC6` | 226 | `Dir_ToCurrent` ? | Goes to the current directory |
| `0x0305AE16` | 174 | `Dir_GotoGlobalFileIndex` ? | Walks folders to the Nth matching file |
| `0x0305B032` | 232 | `Dir_Init` ? |  |
| `0x0305B11A` | 16 | `Dir_GetRootCluster` ? |  |
| `0x0305BBCA` | 44 | `Dir_FindFileA` ? |  |
| `0x0305BBF6` | 44 | `Dir_FindFileB` ? |  |
| `0x0305BCA4` | 44 | `Dir_FindFileAll` ? | Filter 0x0306f00c |
| `0x0305BCD0` | 52 | `Dir_FindFileAllB` ? |  |
| `0x0305BD04` | 44 | `Dir_FindFileC` ? |  |
| `0x0305BD30` | 44 | `Dir_FindFileD` ? |  |
| `0x0305BDF6` | 392 | `Dir_CountFilesInDir` ? |  |
| `0x0305BF7E` | 776 | `Dir_BuildSubdirInfo` ? |  |
| `0x0305CF3C` | 674 | `Dir_Create` ? |  |
| `0x0305D2C8` | 176 | `Dir_FindFreeEntries` ? |  |

## Directory entries

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03058B6A` | 374 | `Fdt_GetEntry` ? |  |
| `0x03058CE0` | 234 | `Fdt_ReadEntryCached` ? |  |
| `0x0305CBF0` | 58 | `Fdt_StoreEntry` ? | Writes a directory entry back |
| `0x0305CC72` | 122 | `Fdt_StoreRootEntry` ? | Writes a directory entry into the fixed root directory (FAT12 / FAT16) |
| `0x0305CCEC` | 178 | `Fdt_StoreEntryAt` ? | Writes a directory entry at (folder, index); the root of FAT12 / FAT16 goes through Fdt_StoreRootEntry |
| `0x0305CD9E` | 414 | `Fdt_Locate` ? |  |

## Disks

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03068508` | 28 | `Disk_ShutdownAll` ? | Calls op[6] of each driver |
| `0x03068524` | 26 | `Disk_FindDriver` | Finds the disk driver by device number >> 16 |
| `0x0306853E` | 72 | `Disk_ReadSectors` | Dev 0x30000 = firmware area (FW1 at lba 0), 0x30001 = reserved/config area, other ids = FAT volumes |
| `0x03068586` | 72 | `Disk_WriteSectors` |  |
| `0x030685F2` | 42 | `Disk_GetCapacity` ? |  |
| `0x0306861C` | 34 | `Disk_IsPresent` ? |  |
| `0x03068660` | 26 | `Disk_Init` ? |  |
| `0x0306867A` | 148 | `Disk_PollAll` ? | USB MSC: polls each driver for media change |
| `0x0306870E` | 52 | `Disk_LunMaskOp` ? |  |
| `0x03068746` | 32 | `Disk_SetWriteKey` ? | Unlocks (or locks) writes to the firmware area |
| `0x03068766` | 30 | `Disk_Op20` ? |  |

## Display interface

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030545C0` | 58 | `Vop_SetMcuTimingForClock` ? | VOP_MCU_TIMING from the bus clock (hz / 8 MHz); called by Cru_SetApll |
| `0x0306DD20` | 18 | `Vop_WriteCon` | \*(0x60070000 + inst\*0x34) = val |
| `0x0306DE9C` | 26 | `Vop_SetConMode` | Updates bits 1..2 of the same register |
| `0x0306DEE8` | 18 | `Vop_WriteCmd` | \*(0x60070028 + inst\*0x34): MCU command register |

## DMA

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03056774` | 18 | `Dma1_IsChannelBusy` | DMAC1_CHENREG bit |
| `0x03056786` | 386 | `Dma1_ConfigChannel` ? | Low-level channel setup for Dma1_Start: SAR/DAR/LLP/CTL/CFG at ch\*0x58, TFR mask, callback slot |
| `0x030614F8` | 44 | `Dma1_FindFreeChannel` | First channel 0..4 not set in DMAC1_CHENREG, else -1 |
| `0x03061524` | 214 | `Dma1_Start` |  |
| `0x030615FA` | 168 | `Dma1_StartLli` ? | No callers: linked-list transfer (per-channel LLI area 0x03005ad4 + ch\*0x1b0) |
| `0x030616A2` | 62 | `Dma1_SuspendChannel` ? | ClockMgr_BeforeChange: CFG.CH_SUSP, wait up to 800 polls |
| `0x030616E0` | 40 | `Dma1_ResumeChannel` ? | Clears CFG.CH_SUSP (+0x40 bit8) if the channel is enabled |

## Drawing

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030646DE` | 262 | `Gui_DrawBitmap` | Bpp 0x10 = RGB565 |
| `0x03064B06` | 232 | `Gui_DrawKeyedBitmap` ? | Draws a 16-bit bitmap; pixels of the key colour 0x0080 show the dimmed background |
| `0x03064DC4` | 228 | `Gui_WritePixel` ? |  |
| `0x03064EA8` | 130 | `Gui_SetDrawWindow` ? |  |
| `0x03064F2A` | 56 | `Gui_FillScreen` | 296x240 with one colour |
| `0x03065432` | 64 | `Gui_DrawCharBitmap` ? | No callers: 8x16 / 6x12 1-bit glyph |
| `0x0306552A` | 4 | `Gui_ClearScreen` | Gui_FillScreen(0) |
| `0x0306552E` | 60 | `Gui_ClearRect` ? | No callers: black rectangle |

## exFAT

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03058224` | 46 | `ExFat_IsBootSector` ? | 0x55AA + 11-byte OEM name compare (0x0306ed0c) |
| `0x03058DCA` | 58 | `ExFat_GatherFileName` | Copies 15-char (0x1e-byte) chunks from the file-name entries of an entry set |
| `0x03058E04` | 86 | `ExFat_ReadEntrySet` ? |  |
| `0x03058E5A` | 58 | `ExFat_EntrySetChecksum` ? |  |
| `0x03058E94` | 140 | `ExFat_UpcaseChar` ? | Up-case table lookup |
| `0x03058FE2` | 64 | `ExFat_NameHash` ? | ExFAT NameHash over the up-cased UTF-16 name |
| `0x0305924E` | 420 | `ExFat_FindEntryByName` | exFAT: looks for a name in a folder's entry sets |
| `0x03059484` | 228 | `ExFat_GetDirChain` | exFAT: follows a path with ExFat_FindEntryByName and gives the folder's first cluster (used by Fs_OpenFile / Fs_RemoveFile) |
| `0x0305B12A` | 148 | `ExFat_BitmapFindFree` ? |  |
| `0x0305B1BE` | 120 | `ExFat_BitmapSetRun` ? | Sets or clears a run of bits in the exFAT allocation bitmap |
| `0x0305CB0E` | 192 | `ExFat_AllocCluster` | exFAT: takes a free cluster from the bitmap, marks it used and lowers the free-space count |
| `0x0305D378` | 560 | `ExFat_AddEntrySet` | exFAT: finds free directory entries for a new file's entry set and writes it |
| `0x0305D686` | 88 | `ExFat_DeleteEntrySet` ? | Checks entry type 0x85 (exFAT File entry) |
| `0x0305D74A` | 240 | `ExFat_NameExists` ? | Checks whether a name already exists in an exFAT folder; changes nothing |

## FAT file system

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03057CC8` | 20 | `Fat_LoadSector` | Disk_ReadSectors(current disk, lba, 1, buf) |
| `0x03057CDC` | 20 | `Fat_StoreSector` |  |
| `0x03057CF0` | 206 | `Fat_GetNextCluster` | Walks the chain (FAT16 2-byte / FAT32+exFAT 4-byte entries) through g_fat_sector_cache |
| `0x03057DBE` | 20 | `Fat_GetNextClusterExfatAware` |  |
| `0x03057F20` | 74 | `Fat_FormatClearRootDir` ? |  |
| `0x03057F6A` | 168 | `Fat_FormatWriteFats` ? |  |
| `0x03058012` | 324 | `Fat_ParseBpb` |  |
| `0x030581A6` | 126 | `Fat_ValidateBpb` ? |  |
| `0x03058252` | 86 | `Fat_CheckDbr` |  |
| `0x030582A8` | 488 | `Fat_Mount` |  |
| `0x0305857A` | 548 | `Fat_FormatVolume` ? |  |
| `0x030589D0` | 88 | `Fat_ClusterToFatSector` |  |
| `0x030590D8` | 374 | `Fat_ReadLongName` ? | Assembles a VFAT long file name |
| `0x03059568` | 174 | `Fat_FindByName` ? |  |
| `0x03059772` | 298 | `Fat_GetLfnForEntry` ? |  |
| `0x0305C848` | 246 | `Fat_FreeClusterChain` |  |
| `0x0305C93E` | 168 | `Fat_WriteClusterEntry` | Writes one cluster's entry in the FAT: FAT12, FAT16, FAT32 or exFAT; leaves out clusters 0 and 1 |
| `0x0305C9E6` | 120 | `Fat_AllocClusterA` ? |  |
| `0x0305CA5E` | 176 | `Fat_ExtendChain` ? |  |
| `0x0305D83A` | 106 | `Fat_WriteShortEntry` ? |  |
| `0x0305D8CC` | 88 | `Fat_ZeroCluster` ? |  |
| `0x0305E124` | 78 | `Fat_ChainLength` ? |  |

## Favourites

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03065054` | 54 | `Favorites_ContainsCurrent` ? | Current file (0x03022f48/0x03022f4c) in the 500-entry list at 0x0307bf10 [list role: favourites ?] |
| `0x0306508A` | 126 | `Favorites_RemoveEntry` ? | Remove (a, b) and compact |
| `0x03065108` | 208 | `Favorites_Remove` ? |  |
| `0x0306520A` | 42 | `Favorites_Clear` ? | Zero all 500 entries, count 0x030228cc = 0 |
| `0x03065234` | 274 | `Favorites_Add` ? |  |
| `0x0306D2D6` | 40 | `Favorites_Save` ? | Writes the 500-entry list (0x0307bf10, 0x1000 bytes) to reserved block 2 (internal) or 3 (microSD) |
| `0x0306D2FE` | 112 | `Favorites_Load` ? | Reads it back; magic 0x55aa55aa and count &lt;= 500, else re-initialised |
| `0x0306D36E` | 42 | `Favorites_GetEntry` ? | (out, index, name buf): entry (cluster, dir index) + long file name |

## File system

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054B4C` | 52 | `FileSys_FormatInternal` ? | No callers: formats the internal storage |
| `0x03054B80` | 62 | `FileSys_FormatSdCard` ? | No callers: formats the microSD card, then switches back to the internal storage |
| `0x03057DD2` | 44 | `Fs_AdjustFreeSpace` ? | Per-disk counters 0x030041c8/cc/d0 |
| `0x03057DFE` | 14 | `Fs_FlushVolume` ? |  |
| `0x030584E2` | 68 | `FileSys_ChangeDiskQuiet` ? |  |
| `0x03058526` | 84 | `FileSys_ChangeDisk` | 21 callers: select disk (2/3 internal, 4 SD) and mount it |
| `0x03058852` | 218 | `FileSys_MakeVolume` | Formats a volume |
| `0x0305892C` | 164 | `FileSys_Probe` ? |  |
| `0x03059022` | 146 | `Fs_FindEntryByName` ? |  |
| `0x030598B0` | 54 | `Fs_ResetState` | Clears FAT cache and the open-file table |
| `0x03059C18` | 394 | `Fs_OpenFile` | Returns handle or -1; name83 = 11-char 8.3 name without dot |
| `0x03059E26` | 328 | `Fs_CloseFile` |  |
| `0x03059F6E` | 1142 | `Fs_ReadBytes` |  |
| `0x0305A494` | 32 | `Fs_SizeOfFile` | Handle +0x10 |
| `0x0305A4B4` | 32 | `Fs_FilePosition` | Handle +0x20 |
| `0x0305A4F6` | 216 | `Fs_MoveTo` |  |
| `0x0305B288` | 72 | `Fs_MatchExtension` | '\*' = all; 3-char extension list |
| `0x0305C2AE` | 182 | `Fs_GetLongNameAt` ? |  |
| `0x0305C800` | 70 | `Fs_ExtensionTypeIndex` ? |  |
| `0x0305CC2A` | 72 | `Fs_ReadBytesCached` ? |  |
| `0x0305D924` | 676 | `Fs_NewFolder` ? | Makes a directory |
| `0x0305DE9E` | 166 | `Fs_NameTo83` ? |  |
| `0x0305DF48` | 4 | `Fs_NewHiddenFile` ? | Creates a file with the hidden attribute |
| `0x0305DF90` | 332 | `Fs_RemoveFile` |  |
| `0x0305E172` | 1200 | `Fs_WriteBytes` |  |
| `0x0305E6D0` | 344 | `Fs_MakeLabel` ? | Creates the volume label |
| `0x0305E85C` | 212 | `Fs_CursorStart` ? | Sets up the play-file cursor (file count, current file) and goes to that file |
| `0x0305E930` | 1174 | `Fs_CursorStep` ? | Moves the play-file cursor one file forward or back, with wrap-around |
| `0x0305EDC6` | 76 | `Fs_CursorMove` ? | Moves the play-file cursor n files forward or back |
| `0x03068830` | 22 | `FileSys_DiskToDevice` | 2/3 -> 0x30002, 4 -> 0x40000 |
| `0x03068846` | 74 | `FileSys_ProbeDisk` |  |

## Files

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030553F4` | 18 | `File_GetSize2` | Second copy of Fs_SizeOfFile (installed in the file-ops table): g_file_table[h].size (+0x10) |
| `0x03055406` | 18 | `File_Tell2` | Second copy of Fs_FilePosition (file-ops table): g_file_table[h].offset (+0x20) |
| `0x030598E6` | 794 | `File_OpenByLocation` |  |
| `0x03059C00` | 24 | `File_OpenByLocation_Wrap` ? |  |
| `0x0305A4D4` | 34 | `File_IsEof` |  |
| `0x0305A5EC` | 106 | `File_SeekFragment` ? | Fs_MoveTo through a fragment table at 0x030806a0 |
| `0x0305A656` | 86 | `File_SeekFragment2` ? |  |
| `0x0305B2D0` | 388 | `File_LongNameExFat` ? | Reads the long file name on exFAT |
| `0x0305D5FA` | 140 | `File_DeleteEntry` ? |  |
| `0x0305D6DE` | 108 | `File_UpdateDirEntry` ? | On close: size / cluster |
| `0x0305DF4C` | 68 | `File_AllocHandle` ? |  |

## Font

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030643A2` | 36 | `Font_Select` ? | Picks g_font0_base / g_font1_base into g_font_current_base |
| `0x03065346` | 22 | `Font_ReadSwap16` ? | FwArea_Read + Swap16Buffer (12 px glyphs) |
| `0x0306535C` | 22 | `Font_ReadSwap16b` ? | Same (16 px glyphs) |

## Font Legacy

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03053F70` | 34 | `FontLegacy_ReadGlyphA` ? | 24-byte glyph at font base + 0x41ee |
| `0x03053F98` | 28 | `FontLegacy_ReadWidth` ? | 1 byte at font base + 0x69ae + idx |
| `0x03053FB8` | 24 | `FontLegacy_LookupIndex` ? | U16 at font base + idx\*2 |
| `0x03053FD4` | 32 | `FontLegacy_ReadGlyphB` ? | 24-byte glyph at font base + 0xc0586 |
| `0x03053FFC` | 34 | `FontLegacy_ReadGlyphC` ? | 24-byte glyph at font base + 0x6b56 |
| `0x03054024` | 28 | `FontLegacy_LookupIndex2` ? | U16 at font base + 0x179fb6 + idx\*2 |
| `0x03054054` | 36 | `FontLegacy_GetGlyph12` ? | No callers |
| `0x03054078` | 62 | `FontLegacy_GetGlyphCluster` ? | No callers |
| `0x03054124` | 378 | `FontLegacy_GetGlyph` ? | No callers: Unicode -> glyph (maps a few punctuation code points, Thai U+0E01-0E5B via the cluster code) |
| `0x030542A8` | 268 | `FontLegacy_ThaiMarkVariant` ? | TIS-620 combining marks 0xd1/0xd4-0xda/0xe7-0xee: picks a raised/shifted variant (table 0x0306ead0) |
| `0x030543F0` | 342 | `FontLegacy_ThaiCluster` ? | Composes a Thai base + marks into one cell |
| `0x03054546` | 24 | `FontLegacy_ThaiClusterMeasure` ? | No callers: FontLegacy_ThaiCluster without drawing |
| `0x0305455E` | 76 | `FontLegacy_ReadThaiGlyph` ? | Reads (and optionally ORs) a 24-byte Thai glyph |
| `0x030653DE` | 84 | `FontLegacy_ReadGlyph2` ? | No callers: old 0x24/0x1c-byte glyph layout |

## Fp

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03056104` | 20 | `Fp_OrderedPair` ? | Maps two sign-magnitude words to two's-complement order (float compare helper) |
| `0x03056118` | 20 | `Fp_OrderedPair2` ? | Identical copy |
| `0x030561DE` | 164 | `Fp_PackDouble` ? | Normalise + round + pack a double (dadd/dmul/i2d helper) |

## Frame buffer

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03065472` | 184 | `Fb_StoreBackPixel` ? | Writes one pixel of the 100 x 100 back buffer: the given colour, or the screen pixel dimmed to 80 % |
| `0x0306566E` | 18 | `Fb_SelectLayer` ? | Only layer 0 accepted |
| `0x03065680` | 36 | `Fb_CopyLayer` ? | Copies the 190 + 50 row frame-buffer halves (arguments lost in the decompile) |
| `0x030656A4` | 18 | `Fb_SetDirtyRows` ? | (y0, y1 &lt;= 240): rows to flush |
| `0x030656B6` | 64 | `Fb_NextLayer` ? | No callers |
| `0x0306571E` | 190 | `Fb_SetTransition` ? | (layer, mode 1-?) transition parameters |
| `0x030657E2` | 6 | `Fb_GetLayer` ? |  |

## Fw Area

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030546AC` | 78 | `FwArea_ReadHeaderInfo` ? | No callers: reads sector 0 of the firmware area (outputs lost in the decompile) |
| `0x0305471A` | 12 | `FwArea_Read` | Disk_ReadBytes(0x30000, ...) |
| `0x0306503E` | 22 | `FwArea_ReadSwap16` | FwArea_Read + Swap16Buffer (used for image pixels) |
| `0x0306831C` | 78 | `FwArea_ReadHeaderInfo2` ? | Second copy of FwArea_ReadHeaderInfo (overlay 1 and Settings) |

## GPIO

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03056C2C` | 32 | `Gpio_SetDirection` ? |  |
| `0x03056C66` | 32 | `Gpio_SetLevel` ? | LCD reset pulse on (2,15) |
| `0x03056C86` | 26 | `Gpio_GetLevel` ? |  |
| `0x03062176` | 72 | `Gpio_IRQDispatch` | IRQ36 = GPIO2 (stub 0x03050f4c) |
| `0x03062654` | 48 | `Gpio_SetPull` ? |  |

## I2C

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305019A` | 80 | `I2c_IRQHandlerCommon` | IRQ29/30/31 = I2C2/I2C1/I2C0 via stubs at 0x030505ca.. |
| `0x030501EA` | 106 | `I2c_XferWriteAlt` ? | No callers: builds TX FIFO words from (reg, reg-hi, buf, len) like I2c_XferWrite |
| `0x03050254` | 196 | `I2c_XferWrite` ? | Low-level write transfer (register address width by mode), polls for completion |
| `0x03050318` | 290 | `I2c_XferRead` ? | Low-level read transfer, timeout 1,000,000 polls |
| `0x0305043A` | 82 | `I2c_SetSpeedA` ? | SCL divider from Cru_GetApbClkHz |
| `0x03050490` | 92 | `I2c_SetSpeedB` ? | SCL divider from Cru_GetApbClkHz (second variant) |
| `0x030504EC` | 68 | `I2c_WriteBytes` ? |  |
| `0x030505B6` | 20 | `I2c_IRQIndexed` ? | No callers: generic form of the three stubs below (flag[i2c] = 1, I2c_IRQHandlerCommon(i2c)) |

## I2S

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030507AA` | 324 | `I2s_ClockForRate` ? | Sets the ACODEC PLL family for the rate, returns the I2S CKR divider value |
| `0x0305094E` | 126 | `I2s_StartDma` ? | Instance 0 = I2S0 0x40020000, 1 = I2S1; mode 4/2/6 set DMACR TX/RX enable bits, then XFER start |
| `0x03050A00` | 52 | `I2s_StopXfer` ? |  |
| `0x03050AA4` | 106 | `I2s_Config` ? | XFER=0, CLR, TXCR/RXCR word length, CKR (from I2s_ClockForRate when master), INTCR = 0x01f00100 |
| `0x03050B0E` | 196 | `I2s_SetIomux` ? | No callers; group 0 I2S0 (GPIO0_11-13,15), 2 I2S1A (GPIO1_0-3), 3 I2S1B (GPIO0_0-4) |
| `0x03050BD2` | 156 | `I2s_ReleaseIomux` ? | No callers; same groups back to GPIO |
| `0x03056960` | 450 | `I2s_Setup` | (port, pin group 0 I2S0 / 1 I2S0 internal / 2 I2S1A / 3 I2S1B, master, rate, fmt, width 0xf=16 0x17=24, ...) |
| `0x03056B22` | 266 | `I2s_Shutdown` ? | No callers: reset + gate the I2S0 / I2S1 clocks |

## Id3v2

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03069912` | 104 | `Id3v2_TagSize` ? | Synchsafe size from the 10-byte header (+10 with footer) |
| `0x0306997A` | 2196 | `Id3v2_ClassifyFrame` ? | Frame id -> field code (switch on the first letter) |
| `0x0306A26C` | 154 | `Id3v2_FrameTextToWStr` ? | Encoding byte + text -> UTF-16 |
| `0x0306A306` | 36 | `Id3v2_FrameTextToWStr2` ? | No callers: copy + Id3v2_FrameTextToWStr |
| `0x0306A4A4` | 1094 | `Id3v2_Parse` ? | ID3v2.2/2.3/2.4 tag at the file start (also inside WAV "id3 " chunks) |

## Internal storage (SD NAND)

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054AC4` | 46 | `IntFlash_SetPins` ? | No callers: GPIO1_11 EMMC_RSTN, GPIO0_0-2 EMMC_PWREN/CLK/CMD |
| `0x0305EECE` | 32 | `IntFlash_ReadSpare` ? | Reads the small reserved area; never called |
| `0x0305EEF4` | 32 | `IntFlash_WriteReservedArea` ? |  |
| `0x0305EF14` | 98 | `IntFlash_ReadReservedSector` ? |  |
| `0x0305F4C2` | 106 | `IntFlash_AreaStart` ? | Start of an area of the internal storage |
| `0x0305F52C` | 6 | `IntFlash_SetWriteKey` | The storage driver's part of Disk_SetWriteKey |
| `0x0305F538` | 32 | `IntFlash_IsWriteProtected` | 1 if the firmware area is locked and the sector lies in it |
| `0x0305F570` | 122 | `IntFlash_ReadPart` ? |  |
| `0x0305F5EA` | 58 | `IntFlash_Shutdown` | Disk driver operation 6: power down, soft reset (CRU_SOFTRST1 bit1) |
| `0x0305FB9E` | 30 | `IntFlash_PowerCycle` | EMMC_PWREN 0 (10 us) -> 1 (500 us) |
| `0x0306029A` | 54 | `IntFlash_SelectPartition` | Selects a partition of an MMC chip; not used on the AP30's SD NAND |
| `0x030602D0` | 552 | `IntFlash_StartAsMmc` | Start sequence for an MMC chip. The AP30's internal chip answers as an SD card instead |
| `0x030604F8` | 618 | `IntFlash_ConfigureAsMmc` ? | Bus width and speed for an MMC chip |
| `0x030611B8` | 142 | `IntFlash_WritePart` ? |  |

## Interrupts

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030578D4` | 78 | `Int_SetPending` | 2 NMI, 14 PendSV, 15 SysTick (SCB_ICSR); >=16 NVIC_ISPR |
| `0x03057922` | 64 | `Int_ClearPending` | NVIC_ICPR; 0xe -> ICSR.PENDSVCLR, 0xf -> ICSR.PENDSTCLR |
| `0x03057982` | 100 | `Int_SaveAndDisable` | Returns the old enable bit (0 = was disabled), then Nvic_IrqOff(vector) |
| `0x030579E6` | 8 | `Int_Restore` ? | No callers (DeferredIsr_Unblock inlines it): if saved != 0 -> Nvic_IrqOn |

## Key Lock Popup

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03056638` | 28 | `KeyLockPopup_Init` ? | (u8 state): remembers state + tick, msg 0xdf |
| `0x03056654` | 2 | `KeyLockPopup_Deinit` ? | Empty |
| `0x03056656` | 42 | `KeyLockPopup_Service` ? | Closes itself after 3 s (window stack 0x03005618), msgs 0xe1 + 0x23 |
| `0x03056680` | 58 | `KeyLockPopup_Key` ? | 0x41000000 -> locked, 0x42000000 -> unlocked |
| `0x030566BA` | 58 | `KeyLockPopup_Paint` ? | Image_Show(0xcc + state) |

## Keys

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03062CA8` | 28 | `Key_ClearState` ? | Resets the key scan state |
| `0x03062CCC` | 162 | `Key_ReadRaw` | SARADC ch1 ladder -> key code ; GPIO2_5 = power (code 1); returns -1 if no new sample |
| `0x03062D6E` | 396 | `Key_Debounce` | Per tick: debounce 2 ticks -> key/0x10000000 (press); 40 ticks -> /0x20000000 (long); every 12 -> /0x30000000 (repeat); release -> /0x40000000 (short) / /0x50000000 (long); power held >200 ticks -> msg 0x1a |
| `0x03062F2C` | 20 | `Key_TickCallback` | Registered in the static timer struct at 0x030056a0 (period field 1) |
| `0x03062F40` | 16 | `Key_TickCallback2` ? | Alternate tick (also polls the encoder); referenced from overlays 1 and 9 |
| `0x03062FA6` | 494 | `Key_GetEvent` | What the UI calls (~60 callers): wheel first, then Key_Debounce's event word; key-lock filtering; power short -> msg 0x16 (or 0x18 when locked) |

## Low Battery Popup

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305F010` | 24 | `LowBatteryPopup_Init` ? | Tick + msg 0xe2 |
| `0x0305F028` | 2 | `LowBatteryPopup_Deinit` ? | Empty |
| `0x0305F02A` | 30 | `LowBatteryPopup_Service` ? | After 3 s -> msg 0x1a (power off) |
| `0x0305F048` | 4 | `LowBatteryPopup_Key` ? | Returns 0 (keys ignored) |
| `0x0305F04C` | 60 | `LowBatteryPopup_Paint` ? |  |

## Mbcs

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03055816` | 102 | `Mbcs_ToUnicodeByLanguage` ? | Gbk0 table chosen by language (0x030055d3[lang]); falls back to Big5_ToUnicode |
| `0x03063848` | 376 | `Mbcs_ToWStr` ? | (src, dst16, max, ?): code-page bytes -> UTF-16 by language (GBK/Big5/... tables) |
| `0x030639C2` | 4 | `Mbcs_ToWStr2` ? | Thunk to Mbcs_ToWStr |
| `0x030691BC` | 280 | `Mbcs_DecodeCharByLanguage` ? | Picks the code-page converter + char-length test for settings block (SJIS / CP949 / Big5 / GBK / SBCS) |

## Mp4

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0306C9EE` | 94 | `Mp4_FindAtom` ? | (hdr buf, fourcc, parent size, h): walk sibling atoms |
| `0x0306CA4C` | 300 | `Mp4_LocateMetaM4a` ? | Moov/... path used for .M4A (returns 1 when found) |
| `0x0306CB78` | 322 | `Mp4_LocateMeta` ? | Moov/... path for MP4/3GP (returns 2 when found) |
| `0x0306CEA8` | 1014 | `Mp4_ParseTags` ? |  |

## Mp4 Id3

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0306B70C` | 354 | `Mp4Id3_ReadTextFrame` ? | ID3v2 text frame inside an MP4 "ID32"-style box (v3 plain / v4 synchsafe sizes) |
| `0x0306B86E` | 1676 | `Mp4Id3_Parse4cc` ? |  |
| `0x0306C010` | 322 | `Mp4Id3_ReadTextFrame2` ? | Same for another field |
| `0x0306C348` | 1190 | `Mp4Id3_Parse3cc` ? | ID3v2.2 frames (3-letter ids BUF, COM, CRA, ...) |
| `0x0306C8E4` | 266 | `Mp4Id3_ReadGenre` ? | TCON / numeric genre -> name ("Blues", ... ID3v1 genre table) |

## Msg Box

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305F094` | 78 | `MsgBox_Init` ? | (u16 text1, text2, ?, ?, ?): saves the screen region, msg 0xdc |
| `0x0305F0E2` | 38 | `MsgBox_Deinit` ? |  |
| `0x0305F108` | 44 | `MsgBox_Service` ? | After 1 s close (window stack 0x03005650), msg 0xdd; runs the callback at 0x03022680 once |
| `0x0305F134` | 4 | `MsgBox_Key` ? | Returns 0 |
| `0x0305F138` | 134 | `MsgBox_Paint` ? | Box and two strings |

## Msg1

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03062F50` | 6 | `Msg1_Clear` ? |  |
| `0x03062F56` | 32 | `Msg1_StartTimer` ? |  |
| `0x03062F76` | 48 | `Msg1_TimeoutService` ? |  |

## Panel

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03053CA4` | 26 | `Lcd_SetCsWrIomux` ? | No callers: GPIO0_15 -> LCD_CSN, GPIO0_24 -> LCD_WRN |
| `0x030643DE` | 54 | `Lcd_SetOrientation` | 0 = 296x240 landscape, 1 = 240x296; resets the clip rect |
| `0x03065376` | 20 | `Lcd_Sleep` | Calls g_lcd_ops[6] |
| `0x0306538A` | 20 | `Lcd_LeaveSleep` | Calls g_lcd_ops[7] |
| `0x03065570` | 8 | `Lcd_FlushResume` ? | 0x03022e58 = 0 (Lcd flush allowed) |
| `0x03065578` | 8 | `Lcd_FlushSuspend` ? | 0x03022e58 = 1 (thumbnail task draws off-screen) |
| `0x03065580` | 10 | `Lcd_SetRotationPending` ? | From Lcd_SetOrientation |
| `0x0306558A` | 176 | `Lcd_FlushStrip` ? | Calls g_lcd_ops[5] (BlitDma) with strips of g_lcd_strip_buffer |
| `0x030657E8` | 674 | `Lcd_SlideTransition` ? |  |
| `0x03065B0E` | 30 | `Lcd_SlideTransition2` ? | No callers: Lcd_SlideTransition |

## Pictures from the image store

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030647E4` | 264 | `Image_BlitFromRes` | Reads pixels in 1 KiB chunks (FwArea_ReadSwap16) and draws them |
| `0x030648EC` | 62 | `Image_DrawOffset` | Draws at entry.x+dx, entry.y+dy |
| `0x0306492A` | 6 | `Image_Show` | Image_DrawOffset(idx, 0, 0) |
| `0x03064930` | 116 | `Image_DrawDigits` ? | (base image, digit string, x, y): one image per character |
| `0x030649A4` | 86 | `Image_DrawRows` ? | (idx, x, y, first row, rows): draws a horizontal band of an image at its row offset |
| `0x030649FA` | 84 | `Image_DrawRowsAt` ? | No callers: same band drawn at y |
| `0x03064A4E` | 156 | `Image_DrawSubRect` ? | No callers |
| `0x03064BEE` | 306 | `Image_BlitAlpha` ? | Reads image pixels in 1 KiB chunks and blends them |
| `0x03064D20` | 50 | `Image_DrawAt` | Ignores the image's own x/y |
| `0x03064D52` | 54 | `Image_DrawAlpha0` ? | No callers: Image_BlitAlpha(..., 0) |
| `0x03064D88` | 54 | `Image_DrawAlphaFF` ? | No callers: Image_BlitAlpha(..., 0xff) |
| `0x0306539E` | 42 | `Image_ReadPixels` ? | (idx, buf, len) |
| `0x030653C8` | 22 | `Image_GetInfoWords` ? |  |

## Pin and system control

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03052BFC` | 48 | `Grf_SetIomux` ? | (2,15,0) before driving the LCD reset pin as GPIO |
| `0x03052C6A` | 18 | `Grf_PvtmEnable` ? | GRF_PVTM_CON0 bit1 |
| `0x03052C7C` | 20 | `Grf_PvtmStart` ? | GRF_PVTM_CON0 bit0 |
| `0x03052CC6` | 10 | `Grf_PvtmDone` ? | GRF_PVTM_STATUS0 bit0 |
| `0x03052CD6` | 64 | `Grf_I2c0Route` ? | GRF_IOMUX_CON: I2C0 A/B/C |
| `0x03052D16` | 64 | `Grf_I2c1Route` ? | GRF_IOMUX_CON: I2C1 A/B/C |
| `0x03052D56` | 64 | `Grf_I2c2Route` ? | GRF_IOMUX_CON: I2C2 A/B/C |
| `0x03052D96` | 20 | `Grf_Spi0Route` ? | GRF_IOMUX_CON bit6: 0 = SPI0A (GPIO0_16-19), 1 = SPI0B (GPIO2_8-11) |
| `0x03052DAA` | 20 | `Grf_Spi1Route` ? | GRF_IOMUX_CON bit7: 0 = SPI1A (GPIO1_5-8), 1 = SPI1B (GPIO2_14-17) |
| `0x03052DBE` | 28 | `Grf_Uart0Route` ? |  |
| `0x03052DDA` | 28 | `Grf_Uart1Route` ? |  |
| `0x03052DF6` | 38 | `Grf_Uart2Route` ? |  |
| `0x03052E1C` | 28 | `Grf_I2s0Route` ? | GRF_IOMUX_CON bit12 |
| `0x03052E38` | 28 | `Grf_I2s1Route` ? | GRF_IOMUX_CON bit13: 0 = I2S1A (GPIO1_0-3), 2 = I2S1B (GPIO0_0-4, shares internal storage pins) |
| `0x03052E54` | 62 | `Grf_UsbPhyMode` ? | GRF_UOC_CON1/2 + GRF_USBPHY_CON6 |
| `0x03052E92` | 22 | `Grf_UsbPhyInit` ? | GRF_USBPHY_CON0-3 tuning values |
| `0x03052EA8` | 18 | `Grf_SetInterCon0Bits` ? | GRF_INTER_CON0 masked write (from Cru_SetApll) |
| `0x03052EBA` | 20 | `Grf_SetInterCon0` ? | GRF_INTER_CON0 = 0x1000000 / 0x1000100` |
| `0x03052EE2` | 20 | `Grf_InterCon0Bit0` ? | GRF_INTER_CON0 bit0 (from Board_InitPins) |
| `0x03052EF6` | 14 | `Grf_SetVrefField4` ? | GRF_VREF_CON bits 6:4 (from the LCD/boot overlay 1 init) |
| `0x03052F04` | 14 | `Grf_SetVrefField1` ? | GRF_VREF_CON bits 3:1 |
| `0x03052F12` | 10 | `Grf_SetVrefBit0` ? | GRF_VREF_CON bit0 (SAR-ADC reference on/off around conversions) |

## Power Off Timer A

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0306645A` | 72 | `PowerOffTimerA_Restart` | Idle power-off timer (struct 0x03005774), period from settings block+0x1b: off / 60 / 300 / 600 s; 45 callers |
| `0x030664A2` | 24 | `PowerOffTimerA_Hold` | Nested hold (counter 0x03022ea9) suspends it, e.g. while playing; 42 callers |
| `0x03066706` | 6 | `PowerOffTimerA_Expire` ? |  |
| `0x03066718` | 8 | `PowerOffTimerA_ResetCount` ? | From Key_GetEvent: restart counting |

## Power Off Timer B

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0306670C` | 12 | `PowerOffTimerB_Expire` ? |  |
| `0x03066720` | 8 | `PowerOffTimerB_ResetCount` ? | From Key_GetEvent |
| `0x03066728` | 68 | `PowerOffTimerB_Start` ? | Second power-off timer (struct 0x03005788), period from settings block+0x1a: off / 10 / 15 / 30 / 60 / 120 min (sleep timer ?) |
| `0x0306676C` | 20 | `PowerOffTimerB_Stop` |  |

## Printf

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0306E06C` | 22 | `Printf` | Printf_Format(fmt, va, buf 0x030055f8, putc=Console_NullPutc): output is DISCARDED in this build |
| `0x0306E0B4` | 988 | `Printf_Format` |  |
| `0x0306E4BC` | 38 | `Printf_PadRight` ? | Trailing spaces for left-justified fields |
| `0x0306E4E2` | 48 | `Printf_PadLeft` ? | Leading '0' or ' ' padding |

## Pwm

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030626F0` | 104 | `Pwm_On` | Ch &lt; 4: PWMB0 (pclk gate 0x90, reset 0x17), else PWMB1; GPIO2_4 -> PWM0 |
| `0x03062758` | 100 | `Pwm_Off` | Gates the block when no channel of it is still running |
| `0x030627BC` | 134 | `Pwm_SetDuty` | (ch, percent 1-99, hz); 0 / 100 return without change |

## Real-time clock

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03062ADC` | 70 | `Rtc_ReadRegsDebug` ? |  |
| `0x03062B22` | 46 | `Rtc_StoreRegs` ? |  |
| `0x03062B50` | 100 | `Rtc_Store` |  |
| `0x03062BB6` | 242 | `Rtc_Fetch` |  |

## Scroll Text

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03064150` | 156 | `ScrollText_Service` ? | Marquee scrolling of a long title (state 0x03022e18.., interval 0x03022e44) |
| `0x030641EC` | 154 | `ScrollText_Step` ? | Advance/redraw one scroll step |
| `0x03064286` | 152 | `ScrollText_Init` ? | (rect, ..., str, ...): measures and starts a scrolling text |

## SD cards

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03053C88` | 12 | `SdCard_PollChange` ? | SdCard_PollCardChange(0) |
| `0x03057CA4` | 32 | `SdCard_IsInserted` | GPIO0_11 low = card present (also cached at 0x0302287a) |
| `0x0305F1D0` | 134 | `SdCard_ReadBlocks` ? | CMD17 (0x2351) / CMD18 (0x2352), 512-byte blocks |
| `0x0305F256` | 24 | `SdCard_IsCardPresent` |  |
| `0x0305F26E` | 20 | `SdCard_GetCard` |  |
| `0x0305F2C4` | 24 | `SdCard_GetCapacity` | Sectors |
| `0x0305F328` | 72 | `SdCard_IoCtl` ? |  |
| `0x0305F3B6` | 32 | `SdCard_Reidentify` ? |  |
| `0x0305F450` | 24 | `SdCard_PollCardChange` ? |  |
| `0x0305F468` | 64 | `SdCard_PollSdCard` ? |  |
| `0x0305FFAA` | 478 | `SdCard_BringUp` | Resets the card state, runs the SD or MMC start sequence, sets bus width and clock |
| `0x03060788` | 40 | `SdCard_FindCardByRca` ? |  |
| `0x030607B0` | 870 | `SdCard_StartCard` | Start sequence for an SD card; also used for the internal SD NAND |
| `0x03060B16` | 780 | `SdCard_ConfigureCard` ? | Reads the card's configuration, sets bus width and high speed |
| `0x03061094` | 128 | `SdCard_WriteBlocks` ? | CMD24 (0x2758) / CMD25 (0x2759) |
| `0x03066646` | 192 | `SdCard_InsertService` | MicroSD insert/remove handling (FileSys_ChangeDisk, messages, task switch) |

## SD/MMC host

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305F684` | 236 | `SdHost_IrqService` | Per-controller state at 0x030238e4 + ctrl\*0x24; drains/fills FIFO, signals events |
| `0x0305F778` | 252 | `SdHost_SetBusClock` ? | Source rate, CLKSEL7 divider, update-clock command |
| `0x0305F874` | 34 | `SdHost_Power` | PWREN + clock gate |
| `0x0305F896` | 18 | `SdHost_MaxWidth` ? | Gives the host's largest bus width in its second argument |
| `0x0305F8A8` | 64 | `SdHost_CardChange` ? | Card-detect state change flag (mode 2 = read and clear) |
| `0x0305FBBC` | 64 | `SdHost_UpdateClockCmd` ? |  |
| `0x0305FBFC` | 172 | `SdHost_PioTransfer` ? | FIFO data transfer by CPU |
| `0x0305FD64` | 8 | `SdHost_IrqHook` ? | Empty, called by SdHost_IrqService |
| `0x0305FD6C` | 104 | `SdHost_AwaitEvent` |  |
| `0x0305FE60` | 52 | `SdHost_WaitDmaDone` ? |  |
| `0x0305FE94` | 62 | `SdHost_GetSourceClockKhz` ? |  |
| `0x0305FED2` | 50 | `SdHost_SetClockDivider` | CRU_CLKSEL7_CON (low byte SDMMC, high byte EMMC) |
| `0x0305FF04` | 50 | `SdHost_ClockGate` | CRU_CLKGATE1_CON bit8 (SDMMC) / bit9 (EMMC) |
| `0x03060FC4` | 14 | `SdHost_GetEventPtr` ? |  |
| `0x03060FD2` | 26 | `SdHost_RegisterIrq` |  |
| `0x03060FEC` | 20 | `SdHost_DisableIrq` |  |
| `0x03061000` | 4 | `SdHost_Stub1` ? | Returns 1 |
| `0x03061004` | 112 | `SdHost_SetPinsAndClock` | Clock gates, soft reset, CLKSEL7, GRF_GPIO1A/1B_IOMUX (SDMMC pins) or internal storage pins |
| `0x03068818` | 18 | `SdHost_MarkClockChanged` ? |  |

## Service List

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03057B96` | 62 | `ServiceList_Add` | (list, node, arg): append, node->arg = arg, node->init(+8)(arg); 0 if already listed |
| `0x03057BD4` | 100 | `ServiceList_Remove` | (list, node): unlink, node->deinit(+0x10) |
| `0x03057C38` | 68 | `ServiceList_RemoveAll` | (list): deinit every node from the tail |
| `0x03057C7C` | 20 | `ServiceList_Contains` | (first, node): 1 if node is in the chain (49 callers) |

## Settings store

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030546FA` | 32 | `SettingsStore_GetAreaSectors` ? | Reserved-area block size \* 5 |
| `0x0306D48E` | 114 | `SettingsStore_Read` ? | (block, buf, bytes) with DeferredIsr_Block around Disk_ReadSectors |
| `0x0306D500` | 96 | `SettingsStore_Write` ? | (block, buf, bytes) with DeferredIsr_Block around Disk_WriteSectors |
| `0x0306D5CA` | 24 | `SettingsStore_ReadBlock0` ? | Reads block 0 into a 2 KiB stack buffer and drops it (Home_Service) |

## SPI

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03051092` | 218 | `Spi_SetIomux` ? | No callers; group 0 SPI0A, 1 SPI0B, 2 SPI1A, 3 SPI1B |
| `0x0305116C` | 282 | `Spi_ReleaseIomux` ? | No callers; back to GPIO, gates the SPI clocks |
| `0x030513EA` | 160 | `Spi_ClockInit` ? | No callers; reset SPI0/1, CLKSEL8 = 24 MHz |

## Stub

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03055782` | 2 | `Stub_03055782` ? | Empty |
| `0x030558D4` | 18 | `Stub_030558d4` ? | No callers: 0x03065234(1, b, a) then 0x0306d2d6() |
| `0x030625A2` | 2 | `Stub_030625a2` ? |  |
| `0x03066642` | 2 | `Stub_03066642` ? | Empty |
| `0x03066644` | 2 | `Stub_03066644` ? | Empty |

## Sys Tick

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03056DC4` | 22 | `SysTick_SetClockSource` | SYST_CSR bit2 |
| `0x03056DE6` | 14 | `SysTick_On` | SYST_CSR /= 3 (enable + interrupt) |
| `0x03056DF4` | 14 | `SysTick_Off` | SYST_CSR &= ~1 |
| `0x030621C8` | 52 | `SysTick_SetPeriodMs` | SYST_RVR = ms \* clk / 1000 - 1 (re-applied by the power manager after clock changes) |
| `0x03067350` | 10 | `SysTick_TickHook` | g_sys_tick++ (hook pointer at 0x030057b8) |

## Tag

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030692E6` | 596 | `Tag_LooksLikeUtf8` ? | UTF-8 validity heuristic over a tag string |
| `0x0306953A` | 274 | `Tag_TextToWStr` ? | (dst16, src, len, enc): tag text -> UTF-16 (UTF-8 or the language's code page) |
| `0x0306966A` | 218 | `Tag_TextToUnicode` ? | Converts tag text to UTF-16 |
| `0x0306A32A` | 54 | `Tag_ReadAt` ? | Fs_MoveTo + Fs_ReadBytes |
| `0x0306A8EC` | 38 | `Tag_ParseMpeg` ? | No callers: Id3v2_Parse + Id3v1_Parse |
| `0x0306CD04` | 406 | `Tag_ReadFileInfo` | Chooses the tag reader by file type: MP1 / MP2 / MP3 / AAC -> ID3, WMA -> ASF, WAV, APE, FLAC, OGG, M4A / MP4 / 3GP; none for DFF / DSF. Result: track number, year, title (+0x60), artist (+0x15e), album (+0x25c), genre (+0x35a), UTF-16 |

## Tasks and overlays

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054604` | 4 | `Os_HookReturn0` ? | Returns 0 |
| `0x03054608` | 24 | `Os_HookLcdFlush` ? | Lcd_FlushStrip unless msg 0x115 |
| `0x03054620` | 52 | `Os_HookBacklightWake` ? | After msg 0x2a for 4 passes -> Backlight_On |
| `0x03057C90` | 20 | `Os_RunServiceList` ? | Calls entry+0xc of each node of a linked list; always returns 1 |
| `0x030631D4` | 2 | `Os_AssertHang` | Infinite loop (assert failure) |
| `0x03066B7C` | 842 | `Os_SystemService` ? | Per-loop housekeeping (calendar/clock with a days-per-month table, ...) |
| `0x03067F54` | 56 | `Os_PaintWindows` ? | No callers: paint (+0x10) of each window, then the LCD-flush and backlight hooks |
| `0x03067F8C` | 206 | `Os_MainLoop` | Never returns: load task, call its init, run its window list until it switches |

## Text

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030639C6` | 510 | `Text_DrawChar` |  |
| `0x03063BC6` | 146 | `Text_CharWidth` | Advance from the glyph's last byte (0x80/adv); Hangul jamo full width; Thai marks 0 |
| `0x03063C6C` | 80 | `Text_FitChars` ? | (rect, str): number of characters that fit the rect width (stops at CR/LF) |
| `0x03063CBC` | 44 | `Text_WidthN` ? | No callers: width of n characters |
| `0x03063CE8` | 106 | `Text_DrawN` ? | Draws n characters (Thai: combines marks) |
| `0x03063D52` | 42 | `Text_StringWidth` | Width of a 0-terminated UTF-16 string incl. character gaps |
| `0x03063D7C` | 188 | `Text_DrawAligned` ? | Draws at (x, y) honouring alignment and '\n' |
| `0x03063E38` | 50 | `Text_DrawAt` | (x, y, str): 97 callers; Hebrew strings are reordered first |
| `0x03063E6A` | 268 | `Text_DrawInRectVCenter` ? | No callers: like Text_DrawInRect with optional vertical centring |
| `0x03063F76` | 456 | `Text_DrawInRect` | (clip, rect, str, align 0 left / 1 right / 2 centre) |
| `0x0306435E` | 68 | `Text_DrawStrIdInRect` ? | No callers: 64-char variant of Text_DrawStrId |
| `0x030643C6` | 24 | `Text_SetMode` | Sets 0x03022e0c (0 and 2 swapped), returns the old mode (93 callers) |
| `0x030644A0` | 76 | `Text_DrawStrId` | (x, y, w, h, align, string id): StrTbl_ReadText + Text_DrawInRect |

## UART

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03051818` | 112 | `Uart_IRQHandlerCommon` | IRQ21..26 = UART5..UART0 via 2-instruction stubs at 0x03051888.. |
| `0x030518A0` | 116 | `Uart_SetFormat` ? |  |
| `0x03051914` | 96 | `Uart_TxByDma` ? | No callers; Dma1_Start to UART THR (uart = cfg / 3) |
| `0x03051978` | 88 | `Uart_RxByDma` ? | No callers; Dma1_Start from UART RBR |
| `0x03056E94` | 114 | `Uart_SetLcr` ? | Data bits 5-8, parity, stop bits into UART LCR |
| `0x03056F26` | 14 | `Uart_SetIer` |  |
| `0x03056F44` | 104 | `Uart_ReadFifo` ? | From Uart_IRQHandlerCommon: drain RX FIFO into a buffer (timeout by sysclk) |
| `0x03056FAC` | 42 | `Uart_Write` | Non-blocking: stops when the TX FIFO is full; port n = g_periph_base_table[6+n] |
| `0x03056FD6` | 268 | `Uart_WriteBlocking` ? | No callers: polls USR.TFNF, 5 ms back-off |
| `0x030570E2` | 704 | `Uart_Setup` | Cfg = uart\*3 + pin variant: 0 UART0A, 1 UART0B (USB D-/D+), 3 UART1A, 4 UART1B, 6/7/8 UART2A/B/C, 9 UART3, 12 UART4, 15 UART5 |

## Unused ALC5633 codec driver

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030531BC` | 74 | `OldCodec_WriteRegister` ? | Writes a 16-bit register of an ALC5633 codec over I2C (address 0x38). The AP30 has no such chip: left-over code |
| `0x03053228` | 224 | `OldCodec_Setup` ? | Left-over driver, no callers: sets up the codec power, clock and PLL registers |
| `0x0305330A` | 92 | `OldCodec_MuteAndPowerDown` ? | Left-over driver, no callers: mutes both outputs, then switches the power registers off |

## Usb

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03053C94` | 10 | `Usb_VbusPresent` | GRF VBUS status bit1 |
| `0x030664BA` | 390 | `Usb_VbusService` |  |
| `0x030674C0` | 132 | `Usb_EpIrqDispatch` ? | USB_DAINT & DAINTMSK: EP0 / EP1 handlers |
| `0x03068A74` | 286 | `Usb_CoreSoftReset` ? | DCTL soft-disconnect, wait GRSTCTL.AHBIDL, core soft reset, re-enable USB IRQ |

## Usb Irq

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03067134` | 36 | `UsbIrq_DisableNested` | NVIC_ICER0 bit5 (IRQ5 = USB OTG), counter 0x03022eff |
| `0x03067158` | 54 | `UsbIrq_DisableReset` ? | Resets the USB-IRQ nesting counter, then disables |
| `0x0306718E` | 54 | `UsbIrq_EnableNested` | NVIC_ISER0 bit5 when the counter returns to 0 |

## USB host detection

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03067604` | 136 | `HostProbe_Begin` |  |
| `0x0306768C` | 110 | `HostProbe_End` |  |
| `0x030676FA` | 74 | `HostProbe_Poll` |  |

## Utf8

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054BD2` | 592 | `Utf8_Validate` ? | Checks up to n characters of UTF-8 (lyrics) |
| `0x03054E22` | 220 | `Utf8_DecodeChar` ? | Lead-byte length + code point (lyrics) |
| `0x03055478` | 220 | `Utf8_DecodeChar2` ? | Duplicate of Utf8_DecodeChar (caller 0x0306953a) |
| `0x03069192` | 42 | `Utf8_LeadLen` ? | Sequence length from a UTF-8 lead byte (1-6) |

## Watchdog

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03062858` | 10 | `Wdt_Kick` | WDT_CRR = 0x76; 60 callers |
| `0x0306286A` | 58 | `Wdt_Init` ? |  |
| `0x030628B2` | 24 | `Wdt_Stop` | WDT_CR.EN = 0, gate pclk |
| `0x03062902` | 12 | `Wdt_SetIsr` ? |  |
| `0x0306291C` | 78 | `Wdt_Start` | From Main_Init: WDT_CR = 0x16 (interrupt first, then reset), TORR = 13, ISR = the watchdog handler, enable |

## Wav

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305546C` | 8 | `Wav_DmaDoneCb` ? |  |
| `0x0306A924` | 478 | `Wav_ParseListInfo` ? | RIFF LIST/INFO: INAM, ITRK, IART, IPRD, ... |
| `0x0306AB02` | 330 | `Wav_ParseTags` ? | RIFF WAVE chunks: "id3 " (ID3v2) or LIST/INFO |

## Window

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03057AEC` | 24 | `Window_Push` | (parent, win, arg): parent->child = win, win->parent = parent, win->init(+0x14)(arg) |
| `0x03057B04` | 58 | `Window_CloseStack` | (root): deinit (+0x18) from the top window down to root, detach all |
| `0x03057B3E` | 18 | `Window_GetTop` | (root): last window in the child chain |
| `0x03057B50` | 40 | `Window_ServiceStack` ? |  |
| `0x03057B78` | 30 | `Window_KeyTop` ? | No callers: top->key (+0xc) |

## WStr

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03054916` | 54 | `WStr_ToDbcs` ? | (dst, src16, max): low byte, plus high byte when non-zero (used for 8.3 names) |
| `0x030574A4` | 56 | `WStr_HasHebrew` ? | Any Hebrew letter/point in a UTF-16 string (RTL detection) |
| `0x03057584` | 132 | `WStr_ReverseHebrew` ? | Copies a UTF-16 string, reordering Hebrew runs for display [?] |
| `0x03069168` | 42 | `WStr_CopyPrintable` ? | (dst, src, bytes): copies until a control character (WMA fields) |
| `0x0306B5C6` | 256 | `WStr_DecodeUtf8InPlace` ? | UTF-8 bytes held one per u16 -> UTF-16, in place |

## Yes No Dialog

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0305644C` | 40 | `YesNoDialog_Init` ? | (u16 default, u16 text1, u16 text2): msg 0xd7 |
| `0x03056478` | 4 | `YesNoDialog_Service` ? | Returns 0 |
| `0x0305647C` | 206 | `YesNoDialog_Key` ? | OK (0x40000080) -> msg 0xd9 yes / 0xda no; left/right/wheel toggle (msg 0xd8); back -> 0xda + 0xdb; lock events 0x41/0x42000000 open the key-lock popup |
| `0x0305654A` | 206 | `YesNoDialog_Paint` ? | Box, two text lines, the Yes / No picture and its labels (strings 0x32 / 0x33) |

## Other functions

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x03050906` | 16 | `I2s1_SelectPinGroup` | 2 -> I2S1A, else I2S1B; Main_Init uses 2 |
| `0x030515F6` | 298 | `Timer_Run` ? | TIMER instance (0/1): clocks on, soft-reset pulse, 24 MHz source, 64-bit load from the period args |
| `0x03051794` | 26 | `Timer_ClearIrq` | INTSTATUS = 1 |
| `0x03051B0E` | 170 | `Acodec_SetPll` ? | (rate index, 7, family: 0 = 8k/16k/32k/64k..., 1 = 11.025k/22.05k/44.1k/88.2k..., 2 = 12k/24k/48k/96k...) |
| `0x03053468` | 44 | `Pvtm_Begin` ? |  |
| `0x03053494` | 20 | `Pvtm_Read` ? |  |
| `0x030534AC` | 194 | `Encoder_Poll` | Volume wheel = quadrature encoder on GPIO2_0 (A) + GPIO2_9 (B); counts clicks per direction |
| `0x0305369A` | 2 | `DbgPrintf` | Debug print. Compiled out in this release: it only returns |
| `0x03053874` | 1042 | `Board_InitPins` | Sets mux/direction/level of almost every pin; called from Main_Init and boot overlay 1 |
| `0x03053CBE` | 56 | `MemZero32Blocks` | Zeroes nblocks\*32 bytes |
| `0x03053CF6` | 48 | `Table100x100Lookup` ? | U16 table at 0x03074cea, row 45-144 x column 111-210 (caller 0x03064b06; meaning [?]) |
| `0x03053D2C` | 50 | `Ui_WakeFromScreenOff` | Restarts the backlight idle timer; if the screen is off, clears the screen-off flag and sends msg 0x2a |
| `0x03053D68` | 24 | `Countdown_0300417c_Tick` ? |  |
| `0x03054776` | 24 | `MemCpyBytes` |  |
| `0x030547BC` | 22 | `WStrLen` |  |
| `0x030547E8` | 122 | `WStrNCmp` ? | UTF-16 compare; n = 0 compares lengths first |
| `0x03054862` | 122 | `StrNCmp` ? | No callers: byte version of WStrNCmp |
| `0x03054B0C` | 58 | `Ui_ShowPowerOnLogo` | Landscape, draw image 0 (the start picture, 296x240), flush, Backlight_On, wait 10 x 80 ms |
| `0x03055268` | 42 | `AudioMbox1_IrqOn` ? | Vector 0x1a -> section 33 handler 0x0308d076, B2A mask 2 |
| `0x03055292` | 32 | `AudioMbox1_IrqOff` ? |  |
| `0x030552B2` | 42 | `AudioMbox2_IrqOn` ? | Vector 0x1b -> section 33 handler 0x0308d23a, B2A mask 4 |
| `0x030552DC` | 32 | `AudioMbox2_IrqOff` ? |  |
| `0x03055418` | 40 | `FileOps_InstallTable` ? | Fills the file-ops table at 0x03004434: open, read, close, write, seek, tell, size, eof |
| `0x03055460` | 8 | `Mp3_DmaDoneCb` ? |  |
| `0x03055554` | 74 | `Codepage_InitTables` | Code locations of sections 63-69 (code-page tables) -> 0x03023b28..0x03023b40 |
| `0x03055784` | 34 | `Sjis_CharLen` ? | 2 for a CP932 lead byte (0x81-0x9f, 0xe0-0xfc), else 1 |
| `0x030557A6` | 28 | `Cp949_CharLen` ? | 2 for lead 0x81-0xfd + trail 0x41-0xfe |
| `0x030557C2` | 28 | `Big5_CharLen` ? | 2 for lead 0xa1-0xf9 + trail 0x40-0xfe |
| `0x030557DE` | 56 | `Gbk_PinyinSortKey` ? | Gbk0 + 0x1c0000 table -> key\*100 + 0x349c (pinyin ordering [?]) |
| `0x03055A90` | 98 | `udiv64` ? | Software 64-bit unsigned division (64-iteration shift/subtract) |
| `0x03055AF2` | 30 | `__aeabi_llsl` |  |
| `0x03055B34` | 20 | `Rand` ? | ANSI LCG: x = x\*1103515245 + 12345, returns x >> 1 (games) |
| `0x03055BA0` | 24 | `StrNCpy` ? |  |
| `0x03055BC6` | 26 | `MemCmp` | Returns 0 when equal |
| `0x03055BE0` | 30 | `StrNCmp2` ? |  |
| `0x03055BFE` | 42 | `StrCaseCmp` ? |  |
| `0x03055C28` | 50 | `StrNCaseCmp` ? |  |
| `0x03055D46` | 24 | `Scalbnf` ? |  |
| `0x03055F90` | 46 | `Scalbn` ? |  |
| `0x0305612C` | 32 | `__aeabi_llsr` |  |
| `0x0305614C` | 12 | `ToLower` |  |
| `0x03056390` | 38 | `Neg_IfNonNegative` ? | No callers: returns -a when b >= 0 |
| `0x030563B8` | 118 | `Boot_Reset_Trampoline` | Reset vector of boot_vector_table: SHCSR=0, SysTick off, NVIC ICER, VTOR=0x03050000, AIRCR=VECTCLRACTIVE, jump \*(0x03050004) |
| `0x03056704` | 4 | `Cpu_WaitForInterrupt` | Wfi (codec front-ends wait for DMA here) |
| `0x0305674E` | 4 | `IrqGlobalEnable` | Cpsie i |
| `0x03056752` | 4 | `IrqGlobalDisable` | Cpsid i |
| `0x03057458` | 38 | `Unicode_InComplexRange` ? | True for 0x0600-06FF / 0x0A00-0A7F / 0x1980-19DF / 0x1A00-1AFF (caller section 30) [?] |
| `0x0305747E` | 38 | `Unicode_IsHebrewPoint` ? | U+05B0-05B9, U+05BB-05C3 |
| `0x03057608` | 194 | `FormatHMS_W` ? | (sign, h, m, s, u16\* out): "[-]h:mm:ss" in UTF-16 |
| `0x030576CA` | 28 | `Gbk_CharLen` ? | 2 for lead 0x81-0xfe + trail 0x40-0xfe, else 1 |
| `0x030576E6` | 46 | `Thai_IsCombining` ? | Thai vowel/tone marks (U+0E31, U+0E34-0E3A, U+0E47-0E4E) -> code, else 0 |
| `0x03057714` | 20 | `WStrLen2` ? | Second copy of WStrLen |
| `0x03057728` | 46 | `Swap16Buffer` | Byte-swaps each u16 in place (image data is stored big-endian) |
| `0x03057760` | 8 | `DelayLoop2x` ? | Busy loop n\*2 (after CRU writes) |
| `0x03057768` | 12 | `DelayLoop20x` ? | Busy loop n\*20 (USB PHY mode switch) |
| `0x03057774` | 52 | `Secs_ToHMS` |  |
| `0x0305781C` | 92 | `Nvic_IrqOn` |  |
| `0x03057878` | 92 | `Nvic_IrqOff` | NVIC_ICER / clears SHCSR fault enables / SYST_CSR.TICKINT |
| `0x03057AA8` | 68 | `SoftTimer_RunList` ? | Node {next, count, period, repeat, callback}: callback every `period` calls |
| `0x03057E28` | 36 | `Log2_PowerOfTwo` | Bit index, -1 if not a power of two |
| `0x03057E4C` | 10 | `ReadLe16` | Reads a little-endian 16-bit value |
| `0x03057E56` | 22 | `ReadLe32` | Reads a little-endian 32-bit value |
| `0x03057E6C` | 84 | `LoadU64LE` |  |
| `0x03057EC0` | 8 | `StoreU16LE` |  |
| `0x03057EC8` | 16 | `StoreU32LE` |  |
| `0x03057ED8` | 72 | `StoreU64LE` |  |
| `0x03058162` | 68 | `Mbr_Check` |  |
| `0x030587F2` | 96 | `Mbr_WriteDefault` ? | MBR template 0x030041ec, one partition at sector 0x40 (matches the user volume) |
| `0x0305967A` | 248 | `Lfn_ExtractChars` ? | 13 chars per VFAT LFN entry |
| `0x0305AEC4` | 188 | `LibList_GetEntryFolder` | For a library list: reads the list entry and its record, and returns the folder the file is in (0 if none) |
| `0x0305BD5C` | 154 | `Str_Utf16Something` ? |  |
| `0x03061250` | 26 | `Boot_ClearBss` | Zeroes 0x1e0b8 bytes from 0x03005a8c (section 0 .bss) |
| `0x030614D6` | 8 | `GetAdcValue` |  |
| `0x030617CC` | 530 | `I2C_Open` | Cfg 0 I2C0A GPIO2_10/11, 1 I2C0B GPIO2_16/17, 2 I2C0C GPIO0_6/5, 3 I2C1A GPIO2_9/8, 4 I2C1B GPIO1_9/10, 5 I2C1C GPIO2_13/12 (DAC), 6 I2C2A GPIO2_1/0, 7 I2C2B GPIO0_24/25, 8 I2C2C GPIO2_5/6 |
| `0x030619EA` | 478 | `I2C_Close` |  |
| `0x030629E2` | 10 | `Flag569a_Clear` ? | Clears 0x0300569a/0x0300569b (no readers elsewhere; leftover) |
| `0x030629EC` | 24 | `Flag569b_Tick` ? | Counts 0x0300569b down, then clears 0x0300569a (leftover) |
| `0x03062A12` | 6 | `Get_03022884` ? | Returns the word at 0x03022884 (callers pass an ignored argument) |
| `0x03062A36` | 54 | `PowerHold_Set` | GPIO2_6 POWERHOLD output: 1 = keep power on, 0 = power off |
| `0x03062A78` | 74 | `Encoder_GetKeyEvent` | Drains wheel counters -> 0x40000200 (direction A) / 0x40000400 (direction B); which one is "up" is untested |
| `0x03062CC4` | 8 | `PowerKey_Read` ? | Returns the level of GPIO2_5 |
| `0x030631D6` | 1366 | `Main_Init` |  |
| `0x0306431E` | 64 | `StrTbl_ReadText` ? | (id, buf, len): strtbl record id of the current language, field at +0xa0 (base 0x03022870, 0x14896 or 0x13ef4 per language) |
| `0x0306445E` | 66 | `StrTbl_ReadField56` ? | 0x56 bytes at record +0x56 (Settings) |
| `0x03064554` | 88 | `StatusBar_DrawBtIcon` | Msg 0x28: one of three Bluetooth icons (images 0x1bf-0x1c1) at (194, 8) from 0x03022b6d (BT on) / 0x03022b6c (connected) |
| `0x030645AC` | 192 | `StatusBar_DrawClock` | "hh:mm" on picture 0x38, when the minute changes |
| `0x03064F70` | 100 | `Display2_BlitDma` ? | No callers |
| `0x03064FD4` | 106 | `Display2_BlitDma2` ? | Same with DISPLAY2_CTRL = 0xe; no callers |
| `0x03065FAE` | 124 | `HeadphoneJack_Poll` ? | Debounces GPIO2_8 and GPIO0_13 -> msg 0x25. GPIO0_13 is the 3.5 mm plug; GPIO2_8 does not follow the 4.4 mm plug on the AP30 |
| `0x0306602C` | 66 | `I2s1_TxDmaDone` ? | DMA1 ch5 completion callback: re-arm I2S1_TXDR transfer, then DeferredIsr_Raise (PendSV audio service) |
| `0x0306606E` | 120 | `Pcm_ExpandTo32` ? | In place: 16/24-bit samples -> left-justified 32-bit slots; \*frames \*= 2 |
| `0x030660E6` | 122 | `Pcm_ExpandTo24In32` ? | In place: 16/24/32-bit samples -> sign-extended 24-in-32 (the I2S1 24-bit format) |
| `0x030668E8` | 26 | `ScreenOff_WakeService` ? | Msg 0x18 (a key while the screen is off) -> Ui_WakeFromScreenOff |
| `0x0306703E` | 48 | `Uart1_PrintHex32` | Prints a register value as 8 hex digits on UART1 (used by the fault handler) |
| `0x0306706E` | 20 | `Uart1_PutCharBlocking` | Waits for UART1_USR bit1, writes THR |
| `0x030670FC` | 40 | `IrqEnableNested` | Counter--, cpsie at 0 |
| `0x03067124` | 16 | `IrqDisableNested` | Cpsid + nesting counter 0x03022efe |
| `0x03067380` | 150 | `SysTimer_Add` |  |
| `0x03067416` | 90 | `SysTimer_Remove` |  |
| `0x030680AE` | 38 | `Task_LoadCurrent` | Returns g_task_descriptor[id] |
| `0x030688E4` | 202 | `Power_OffNow` | Switches the player off |
| `0x030689D4` | 148 | `Settings_AskFormat` ? | The "Format" entry of the settings: asks Yes / No before formatting, or shows "No Card" |
| `0x03068BA0` | 34 | `UsbPhy_Reset` ? | CRU_SOFTRST0 bits 1-2 = usbphy + usbglb reset, 10 ms; no callers |
| `0x03068BC6` | 10 | `DelayMsByUs` ? |  |
| `0x03068BD4` | 1390 | `Audio_DetectFormatByContent` ? | Reads 512 bytes through the file-ops table, skips an ID3v2 header, recognises the container by magic, returns a 3-letter type (e.g. "WAV") |
| `0x0306975E` | 436 | `Id3v1_Parse` ? | "TAG" block at end-128: title/artist/album/year/genre into the tag-info struct if still empty |
| `0x0306AC4C` | 1128 | `Ape_ParseTag` ? |  |
| `0x0306B100` | 468 | `Vorbis_ParseComments` ? | TITLE, ARTIST, ALBUM, ALBUMARTIST, GENRE, TRACKNUMBER |
| `0x0306B326` | 342 | `Ogg_ParseTags` ? | Finds the "vorbis" comment packet |
| `0x0306B47C` | 260 | `Flac_ParseTags` ? | FLAC metadata blocks -> VORBIS_COMMENT |
| `0x0306B580` | 70 | `Ext_ToFormatIndex` ? | (ext, table "MP1MP2..."): 3-letter match -> index |
| `0x0306D3A8` | 190 | `LibDb_ReadRecord` ? | (out, data block, index block, n): index table -> 0x800-byte record in the reserved area; strings at +0x500/+0x600/+0x700 |
| `0x0306D470` | 6 | `MainWindow_CallEntry0` ? | B.w 0x030815c4 = entry of the overlay in the main window with arg 0. Called by section 39/40 during the library build, when that window holds section 5, so it is LibraryBuild_DrawProgress(0) |
| `0x0306D5E2` | 90 | `Crc8_Poly1D` ? | CRC-8, poly 0x1d, init 0x0f, table at 0x0300598a; settings block crc |
| `0x0306D6A8` | 32 | `CoreB_Halt` |  |
| `0x0306DAAE` | 20 | `Pmu_CoreBPowerOff` | 1 = power down |
| `0x0306DB8C` | 16 | `Mbox_ClearFromB` | (id, mask): clears the status bits of messages from core B |
| `0x0306DCA8` | 44 | `Mbox_A2B_SendData` | (value, id, ch): core A to core B data register of channel ch |
| `0x0306DF4C` | 78 | `DbgUart_Read` ? | UART0 receive counterpart of DbgUart_Write (no callers) |
| `0x0306DFA4` | 160 | `DbgUart_Write` ? | Uart_Write(0, ...) until done (mode at 0x03021e80) |
| `0x0306E04C` | 32 | `FixMul16` ? | (a \* b) >> 16 with 32-bit pieces |
| `0x0306E08C` | 10 | `CopyWord1` ? | Dst[1] = src[1] (text clip-rect copy) |
| `0x0306E098` | 24 | `Mod3` ? | A % 3 (game section 86) |
