# System overlay functions

Status: draft, 2026-12

[Overview and how to read this list](README.md). Addresses are run addresses in V1.7.8. "?" after a name: the purpose is
inferred from what the code does. Everything here is [AP30, code].

These sections are loaded when needed and share memory, so the same address appears more than once. Always use the section number with the address.

## Asf

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03081EA4` | 37 | 88 | `Asf_Refill` | 512-byte sliding window at 0x03023df0 (+0x200 position, +0x204 fill), file read through the file-ops pointer 0x03004438 |
| `0x03081EFC` | 37 | 34 | `Asf_Available` ? | 1 = refill needed, 2 = near end of file, 0 = n bytes buffered |
| `0x03081F2E` | 37 | 104 | `Asf_Skip` | Advances the window by n bytes |
| `0x03081F96` | 37 | 526 | `Asf_ParseExtContent` |  |
| `0x030821A4` | 37 | 230 | `Asf_ParseContentDesc` | Content Description object: title/author/copyright/description/rating lengths + strings |
| `0x030822A4` | 37 | 328 | `Asf_ReadTags` |  |

## Backlight Popup

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030844F8` | 32 | 24 | `BacklightPopup_Init` | Backlight popup +0x14: msg 0xcf |
| `0x03084510` | 32 | 2 | `BacklightPopup_Deinit` | Backlight popup +0x18: empty |
| `0x03084512` | 32 | 4 | `BacklightPopup_Service` | Backlight popup +8: returns 0 |
| `0x03084516` | 32 | 284 | `BacklightPopup_Key` | Backlight popup +0xc: Left/Right level with live Backlight_SetLevel, A/B close, key lock |
| `0x03084632` | 32 | 2 | `BacklightPopup_Paint` | Backlight popup +0x10: empty (2 bytes) |

## BMP decoder

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x0308966E` | 20 | 296 | `BmpDec_Entry` | ImgDec table[1]: 6 output width, 7 image w//h/, 8 output w/h + x offset, 9 open (BmpDec_ReadHeader, size &lt;= 8000, row setup), 10/11 rows |
| `0x030897C8` | 20 | 36 | `BmpDec_Rgb888To565` | (r & 0xf8) &lt;&lt; 8 / (g & 0xfc) &lt;&lt; 3 / b >> 3 |
| `0x030897EE` | 20 | 24 | `BmpDec_PackRgbHigh` ? | Stack bytes -> b0 &lt;&lt; 8 / b1 &lt;&lt; 16 / b2 &lt;&lt; 24 |
| `0x03089808` | 20 | 30 | `BmpDec_PackRgb888` ? | Stack bytes -> r &lt;&lt; 16 / g &lt;&lt; 8 / b |
| `0x03089826` | 20 | 392 | `BmpDec_InitScaler` | /height/, bytes/pixel = bpp / 8 (float), row stride (4-aligned), row buffer 0x03026808, scale to the box |
| `0x030899AE` | 20 | 96 | `BmpDec_StartUnused` ? | Scaler init + seek to the first stored row (bottom-up if height > 0); no callers |
| `0x03089A0E` | 20 | 814 | `BmpDec_ConvertRow` | Reads one source row, nearest-neighbour scales (float), converts by mode: 0 1-bpp, 1 4-bpp, 2 8-bpp (palette), 3 16-bpp, 4 24-bpp, 5 32-bpp, 8 16-bpp bitfields, 9 32-bpp bitfields -> RGB565 |
| `0x03089D60` | 20 | 56 | `BmpDec_ReadPalette` | 1 &lt;&lt; bpp entries (&lt;= 256) into 0x0302e508 |
| `0x03089D98` | 20 | 44 | `BmpDec_Row1bpp` | BmpDec_ConvertRow mode 0 |
| `0x03089DC4` | 20 | 44 | `BmpDec_Row4bpp` | Mode 1 |
| `0x03089DF0` | 20 | 44 | `BmpDec_Row8bpp` | Mode 2 |
| `0x03089E1C` | 20 | 44 | `BmpDec_Row16bpp` | Mode 3 |
| `0x03089E48` | 20 | 44 | `BmpDec_Row24bpp` | Mode 4 |
| `0x03089E74` | 20 | 44 | `BmpDec_Row32bpp` | Mode 5 |
| `0x03089EA0` | 20 | 44 | `BmpDec_Row16bppBitfields` | Mode 8 |
| `0x03089ECC` | 20 | 44 | `BmpDec_Row32bppBitfields` | Mode 9 |
| `0x03089EF8` | 20 | 242 | `BmpDec_DecodeRow` | By compression (+0x1e: 0 BI_RGB, 3 BI_BITFIELDS) and bpp (+0x1c: 1/4/8/16/24/32); RLE (1/2) unsupported |
| `0x03089FEA` | 20 | 150 | `BmpDec_ReadHeader` | 0x36-byte header: "BM", width &lt; 0x10000, BI_RGB (palette for 1/4/8 bpp) or BI_BITFIELDS; RLE8/RLE4 -> 0 |
| `0x0308A080` | 20 | 100 | `BmpDec_Start` | Scaler init + seek to the first stored row (bottom-up when height > 0) |

## Charge screen

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 6 | 22 | `ChargeScreen_Init` ? | Task 12 (boot task when VBUS is present), window +0x14: Key_ClearState, msg 0xd0 (redraw) |
| `0x030815DA` | 6 | 16 | `ChargeScreen_Deinit` ? | Window +0x18: clear msg 0x22, HostProbe_End |
| `0x030815EA` | 6 | 70 | `ChargeScreen_Service` ? | Window +8: msg 0x1e -> redraw |
| `0x03081630` | 6 | 42 | `ChargeScreen_Key` ? |  |
| `0x0308165A` | 6 | 36 | `ChargeScreen_Paint` ? | Window +0x10: on msg 0xd0 draws image 4+g_battery_level (battery level, full screen) |

## Core B

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x0308C2B0` | 33 | 88 | `CoreB_OpenFileAndWait` | Gives core B the file to decode (mailbox channel 2, 0x65) and waits for its answer 0x66, 5,000,000 rounds at most |
| `0x0308C308` | 33 | 1048 | `CoreB_StartCodec` |  |
| `0x0308CFBE` | 33 | 78 | `CoreB_WaitStop` |  |
| `0x0308D024` | 33 | 72 | `CoreB_StopCodec` | Waits until core B has stopped, then switches its clock off and resets it |
| `0x0308D076` | 33 | 436 | `CoreB_MboxIrq` ? | B->A mailbox channel 1: decoder status/buffer commands (2, 3, 4, 7...) from core B |
| `0x0308D23A` | 33 | 340 | `CoreB_FileService` | B->A mailbox channel 2: core B's file requests (0x69 seek, 0x6b read, ...) served with Fs_ReadBytes/Seek/Write/Close, answer via A2B. 0x66 is core B's answer to 0x65, not a request |

## Cover art

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x0308580C` | 18 | 1910 | `Cover_Id3FindPicFrame` ? |  |
| `0x030861C0` | 18 | 228 | `Cover_Id3Parse` ? |  |
| `0x03086594` | 18 | 1380 | `Cover_ExtractPictureBlock` ? | OGG only: the comment "METADATA_BLOCK_PICTURE" (base64 across OGG pages) -> temporary file "PICTURE OGG" (Fs_NewHiddenFile/Write/Delete). FLAC picture blocks are read in place, not here |
| `0x03086B82` | 18 | 1350 | `Cover_GetPicInfo` | -> ID3; APE -> "APETAGEX" + "Cover Art (front)"; FLAC/OGG -> picture block |
| `0x03087198` | 18 | 226 | `Cover_StartDecode` |  |
| `0x0308758A` | 18 | 106 | `Cover_DrawNextRow` ? | Decodes one row (JPEG 0x0308b066) and Gui_DrawBitmap at (x, y + row) |
| `0x030875F4` | 18 | 34 | `Cover_FindAndDecode` | Cover_GetPicInfo + Cover_StartDecode |
| `0x03087616` | 18 | 34 | `Cover_DecodeRow12` ? | Decodes a row and copies 12 pixels |
| `0x03087638` | 18 | 64 | `Cover_Draw12Rows` ? | 12 rows of 12 pixels via Gui_DrawBitmap |

## Cover art in tags

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03087784` | 18 | 4 | `CoverTag_Detect_thunk` | Branch to CoverTag_Detect |
| `0x03087788` | 18 | 10 | `CoverTag_SetCtxValue` ? | CoverTag_SetCtx(&v) |
| `0x03087792` | 18 | 4 | `CoverTag_SetFile_thunk` | Branch to CoverTag_SetFile |
| `0x03087796` | 18 | 4 | `CoverTag_GetPicInfoPtr_thunk` |  |
| `0x0308779A` | 18 | 4 | `CoverTag_GetPicOffset_thunk` | Branch to CoverTag_GetPicOffset |
| `0x0308779E` | 18 | 4 | `CoverTag_GetPicLength_thunk` | Branch to CoverTag_GetPicLength |
| `0x030877A2` | 18 | 4 | `CoverTag_MimeToType_thunk` | Branch to CoverTag_MimeToType |
| `0x030877A8` | 18 | 612 | `CoverTag_AsfFindPicture` ? | Walks ASF extended content descriptors for the picture attribute |
| `0x03087A0C` | 18 | 1636 | `CoverTag_Id3v23FindApic` | Walks the ID3v2.3 / 2.4 frames for the cover ("APIC"); synchsafe sizes for v2.4 |
| `0x03088336` | 18 | 666 | `CoverTag_Id3` | "ID3" header (v2/3/4, flags, size) -> v2.2 PIC (CoverTag_Id3v22FindPic) or v2.3/4 APIC |
| `0x030885D0` | 18 | 102 | `CoverTag_Mp4FindAtom` | Sibling walk for a 4-char atom (size + type), seeks past others |
| `0x03088636` | 18 | 312 | `CoverTag_Detect` | Container sniff: "ID3" -> CoverTag_Id3; ASF header GUID 75B22630-668E-11CF-A6D9-00AA0062CE6C -> CoverTag_Asf; "ftyp" -> CoverTag_Mp4 |
| `0x030887D4` | 18 | 8 | `CoverTag_SetCtx` ? | Stores \*v |
| `0x030887DC` | 18 | 6 | `CoverTag_SetFile` ? | 0x030251c0 = file |
| `0x030887E2` | 18 | 4 | `CoverTag_GetPicInfoPtr` ? |  |
| `0x030887E6` | 18 | 6 | `CoverTag_GetPicOffset` ? | 0x030251c4 |
| `0x030887EC` | 18 | 6 | `CoverTag_GetPicLength` ? | 0x030251c8 |
| `0x030887F2` | 18 | 88 | `CoverTag_MimeToType` | "image/jpeg"/"image/jpg"/"JPG" -> 1, "image/peg" -> 2, "image/bmp" -> 3 |
| `0x0308884A` | 18 | 806 | `CoverTag_Asf` |  |
| `0x03088C3C` | 18 | 1150 | `CoverTag_Id3v22FindPic` | Walks the ID3v2.2 frames for the cover ("PIC") |
| `0x0308919E` | 18 | 640 | `CoverTag_Mp4` | Moov/udta/meta/ilst/covr walk via CoverTag_Mp4FindAtom -> picture offset/length |
| `0x0308941E` | 18 | 146 | `CoverTag_AsfFindObject` ? | Walks ASF objects for GUID 5FBF03B5-A92E-11CF-8EE3-00C00C205365 (header extension) |

## CUE sheets

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03081924` | 37 | 210 | `Cue_ParseKeyword` | "PERFORMER" / "TITLE" / "FILE" / "TRACK" / "INDEX" ... -> keyword id (7 = unknown) |
| `0x030819F6` | 37 | 108 | `Cue_ReadValue` | Value up to CR LF (quotes stripped by keyword), code page -> UTF-16 (Tag_TextToUnicode) |
| `0x03081A62` | 37 | 976 | `Cue_Parse` |  |

## Custom EQ editor

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03083F38` | 32 | 58 | `UserEq_Init` | Custom EQ window +0x14: msgs 0xb2-0xb4 |
| `0x03083F72` | 32 | 2 | `UserEq_Deinit` | Custom EQ +0x18: empty |
| `0x03083F74` | 32 | 4 | `UserEq_Service` | Custom EQ +8: returns 0 |
| `0x03083F78` | 32 | 58 | `UserEq_VolumeUp` ? | Volume-popup copy; no callers |
| `0x03083FB2` | 32 | 58 | `UserEq_VolumeDown` ? | Volume-popup copy; no callers |
| `0x03083FEC` | 32 | 598 | `UserEq_Key` |  |
| `0x03084244` | 32 | 300 | `UserEq_PaintBands` | Background 0xc9, band sliders and labels |
| `0x030843B4` | 32 | 160 | `UserEq_PaintVolume` | Volume popup |
| `0x03084454` | 32 | 22 | `UserEq_Paint` | Custom EQ +0x10 |

## Decoder front end

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x0308E9B8` | 33 | 4 | `Decoder_Close_thunk` |  |
| `0x0308E9BC` | 33 | 30 | `Decoder_Begin` |  |
| `0x0308E9DA` | 33 | 30 | `Decoder_RunBlock` | Front-end command 0xc: decode the next block (mailbox command 4) |
| `0x0308E9F8` | 33 | 30 | `Decoder_SeekMs` | Front-end cmd 0xe |
| `0x0308EA16` | 33 | 30 | `Decoder_GetTimeMs` | Front-end cmd 7 (current position) |
| `0x0308EA52` | 33 | 30 | `Decoder_Rate` | Front-end cmd 4 (default 44100 in callers) |
| `0x0308EACA` | 33 | 30 | `Decoder_End` | Front-end command 0xf: close (mailbox command 0xd); no callers |
| `0x0308EB24` | 33 | 30 | `Decoder_BitDepth` | Front-end cmd 0x11: bits per sample (printed as bps) |

## Disks

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03082AE0` | 1 | 54 | `Disk_InitAll` | -1 if any fails |
| `0x03082B16` | 1 | 8 | `Disk_SetPart1SizeMiB` ? | Sets the size of part 1; Main_FileSysInit_ScanFwFile passes 200 |
| `0x03082B1E` | 1 | 8 | `Disk_SetPart3SizeMiB` ? | No callers (part 3 stays 0) |

## E-book bookmarks

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 30 | 26 | `ReaderMenu_Init` | Bookmark popup +0x14: key-lock hint, msg 0x137 |
| `0x030815DE` | 30 | 20 | `ReaderMenu_Deinit` | Bookmark popup +0x18: empty |
| `0x030815F2` | 30 | 22 | `ReaderMenu_Service` | Bookmark popup +8: msg 0x13e |
| `0x03081A46` | 30 | 386 | `ReaderMenu_Key` | Bookmark popup +0xc: Up/Down over "Save bookmark" / "Load bookmark" / "Delete bookmark" (str 0x10d-0x10f), A runs the action, B closes |
| `0x03081BC8` | 30 | 582 | `ReaderMenu_PaintBody` ? | Popup rows, page "nnnn/nnnn" (Reader_FormatPage) |
| `0x03081E0E` | 30 | 116 | `ReaderMenu_PaintTitle` | Title row with the selected action string (0x10d/0x10e/0x10f) |
| `0x03081EB8` | 30 | 174 | `ReaderMenu_Paint` | Bookmark popup +0x10: background, rows, scrolling, redraw msgs 0x138..0x13d |

## E-book reader

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03081608` | 30 | 104 | `Reader_RewriteBookmarks` | Reads the bookmark block, compares the open file with each entry and writes the block back unchanged |
| `0x03081670` | 30 | 234 | `Reader_SaveBookmark` | Reserved block 1: stores path, name and page offset of the open file in a free/matching record |
| `0x0308175A` | 30 | 64 | `Reader_RemoveBookmark` ? | Deletes a bookmark |
| `0x0308179A` | 30 | 46 | `Reader_ReadBookmarks` ? | SettingsStore_Read(1, buf, 0x800); no callers |
| `0x030817C8` | 30 | 564 | `Reader_LoadBookmark` | Finds the record for the open file, reopens it (File_OpenByLocation) and jumps to the saved page |
| `0x03081F68` | 30 | 42 | `Reader_UpdatePageText` ? | Every ~1 s: page string from the current page and page count |
| `0x03081FA4` | 30 | 88 | `Reader_MbcsByteLength` ? | Bytes for n characters: double-byte lead 0x81-0xFE for languages 0/1/3/4 (Chinese/Japanese/Korean code pages) |
| `0x03081FFC` | 30 | 154 | `Reader_IsJoiningChar` ? | Complex-script / Hebrew point check (no width of its own) |
| `0x03082096` | 30 | 174 | `Reader_LineFit` ? | Characters that fit in the line width (Text_CharWidth, joining characters) |
| `0x03082144` | 30 | 162 | `Reader_ReadLine` | Reads 0x7e (UTF-16) or 0x3e bytes (code page -> Mbcs_ToWStr), wraps to the box, returns the bytes used |
| `0x030821E6` | 30 | 100 | `Reader_NextLine` ? | Advances the line ring (5 x 0x8c) and reads the next line |
| `0x0308224A` | 30 | 186 | `Reader_Init` | Reader +0x14: opens the selected .TXT (File_OpenByLocation), encoding detection, bookmark/position restore (Reader_LoadBookmarks), clock manager module |
| `0x03082304` | 30 | 58 | `Reader_Deinit` | Reader +0x18: clock manager exit, close file, backlight / power-off timer restore |
| `0x0308233E` | 30 | 294 | `Reader_Service` | Reader +8: auto page turn (Backlight_Hold / PowerOffTimerA_Hold), msg 0xc9 -> bookmark popup (Window_Push), 0xcc |
| `0x030824B8` | 30 | 210 | `Reader_LoadBookmarks` | Prepares the bookmarks of the open file |
| `0x0308259C` | 30 | 122 | `Reader_LooksUtf8` ? | Checks whether the text is UTF-8 |
| `0x03082616` | 30 | 152 | `Reader_DetectEncoding` | Reads the head (BOM / ASCII test) and sets the text mode |
| `0x030826AE` | 30 | 168 | `Reader_ResetState` | Clears path/name, line ring links (5 x 0x8c at 0x03023c08) |
| `0x030827A6` | 30 | 50 | `Reader_JoinText` ? | Joins two strings |
| `0x030827D8` | 30 | 52 | `Reader_FwAreaRead` ? | FwArea_Read wrapper; no callers |
| `0x0308280C` | 30 | 152 | `Reader_LayoutPage` | Fills the 10x0x27..0x11e x 200 text box line by line; every 401 pages stores the offset in the page index (0x03023fd4) |
| `0x030828A4` | 30 | 188 | `Reader_FindPrevOffset` ? | Reads 0x200 before an offset to find a line start |
| `0x03082960` | 30 | 178 | `Reader_PrevPageOffset` | Offset of the previous page |
| `0x03082A12` | 30 | 66 | `Reader_PageBack` | Previous page: offset back, relayout 12 - n lines |
| `0x03082A54` | 30 | 638 | `Reader_Key` | Reader +0xc: Left/Right/Up/Down page back/forward, Select -> bookmark popup, Play -> auto scroll, B -> back to the browser, key lock |
| `0x03082D12` | 30 | 122 | `Reader_DrawText` ? | Shows the six text lines of the page |
| `0x03082D8C` | 30 | 172 | `Reader_FormatPage` | "nnnn/nnnn" in UTF-16 |
| `0x03082E38` | 30 | 96 | `Reader_DrawPageNumber` ? | Shows the page number (current / total) at the top |
| `0x03082E98` | 30 | 360 | `Reader_Paint` | Reader +0x10: text lines, status, battery |
| `0x03083000` | 30 | 114 | `Reader_DrawPageDigits` | Draws a number as four decimal digits; no callers |

## EXIF reader

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03084E5C` | 18 | 34 | `Exif_ResetResults` ? | Result words 0x03025180..98 and the 20-byte block 0x03025218 = 0xFF |
| `0x03084E7E` | 18 | 320 | `Exif_DecodeIfdEntry` ? | Entry with a file-check prologue; body shared with 0x03084e84 |
| `0x03084FBE` | 18 | 1016 | `Exif_WalkIfd` ? | Walks an IFD inside APP1 (file size checks), collects thumbnail offset/length and tags |
| `0x030854CE` | 18 | 8 | `Exif_SetCtx` ? | 0x0302519c = \*v |
| `0x030854D6` | 18 | 6 | `Exif_SetFile` ? | 0x030251a0 = file |
| `0x030854DC` | 18 | 24 | `Exif_Seek` ? | Fs_MoveTo, -1 on error. |
| `0x030854F4` | 18 | 6 | `Exif_GetResult0` ? | 0x03025180 |
| `0x030854FA` | 18 | 6 | `Exif_GetResult1` ? | 0x03025184 |
| `0x0308550C` | 18 | 6 | `Exif_GetResult4` ? | 0x03025190 |
| `0x03085512` | 18 | 4 | `Exif_GetInfoBlock` ? | &0x03025218 (20 bytes) |
| `0x03085516` | 18 | 6 | `Exif_GetResult5` ? | 0x03025194 (used as the thumbnail offset by ImgThumb_Read) |
| `0x0308551C` | 18 | 6 | `Exif_GetResult6` ? | 0x03025198 |
| `0x03085522` | 18 | 588 | `Exif_ParseHeader` ? | Reads JPEG markers up to APP1 Exif, byte order, IFD0 -> Exif_WalkIfd |
| `0x03085788` | 18 | 4 | `Exif_Read_thunk` |  |
| `0x0308578C` | 18 | 10 | `Exif_SetCtxValue` ? | Exif_SetCtx(&v) |
| `0x03085796` | 18 | 4 | `Exif_SetFile_thunk` | Branch to Exif_SetFile |
| `0x0308579A` | 18 | 12 | `Exif_CopyResult6` ? | Out[0] = Exif_GetResult6 |
| `0x030857A6` | 18 | 12 | `Exif_CopyResult0` ? | Out+4 = Exif_GetResult0 |
| `0x030857B2` | 18 | 12 | `Exif_CopyResult1` ? | Out+8 = Exif_GetResult1 |
| `0x030857BE` | 18 | 40 | `Exif_CopyInfoBlock` ? | Out+0x15.. = the 20-byte block |
| `0x030857E6` | 18 | 12 | `Exif_CopyResult4` ? | Out+0xc = Exif_GetResult4 |
| `0x030857F2` | 18 | 12 | `Exif_CopyResult5` ? | Out+0x10 = Exif_GetResult5 |
| `0x030857FE` | 18 | 14 | `Exif_SeekChecked` ? |  |

## Fav Popup

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03083030` | 26 | 30 | `FavPopup_Init` | Window 0x03024be8 +0x14: 3 items (0x3f "Delete file", 0x60 "Clear favorites", 0x34 "Exit"), msg 0x176 |
| `0x0308304E` | 26 | 2 | `FavPopup_Deinit` | Window +0x18: empty |
| `0x03083050` | 26 | 4 | `FavPopup_Service` | Window +8: returns 0 |
| `0x03083054` | 26 | 440 | `FavPopup_Key` | Window +0xc: item 0 -> FavPopup_RemoveEntry (removes the favourites entry, file untouched) + list refresh; 1 -> FavPopup_ClearAll + list reset; 2 / B -> close |
| `0x0308320C` | 26 | 358 | `FavPopup_Paint` | Window +0x10: same layout as LibItemPopup_Paint |
| `0x030833B4` | 26 | 26 | `FavPopup_RemoveEntry` | Favorites_Remove(entry) + Favorites_Save |
| `0x030833CE` | 26 | 16 | `FavPopup_ClearAll` | Favorites_Clear(0) + Favorites_Save |

## File browser

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 31 | 98 | `FileList_DeleteFileFat` | Fs_FindEntryByName, File_AllocHandle, Fat_FreeClusterChain, File_DeleteEntry |
| `0x03081626` | 31 | 10 | `FileList_DeleteFileExFat` | ExFat_DeleteEntrySet |
| `0x03081630` | 31 | 40 | `FileList_FindFilter` ? | First filter-table row whose extension list matches the entry (Fs_MatchExtension) |
| `0x03081658` | 31 | 30 | `FileList_FindByType` ? | Walks the browser's list for a file type and returns the row |
| `0x03081676` | 31 | 58 | `FileList_EntryHasType` ? | Entry extension belongs to filter type |
| `0x030816B4` | 31 | 104 | `FileList_SetRootName` | Root label "Internal" (str 0x47) or "SD Card" (0x49) depending on the current disk / card change |
| `0x0308171C` | 31 | 438 | `FileList_LoadPage` | Fills the visible rows (folders first, then filtered files; Dir_FindFileA/B, long names) |
| `0x030818D2` | 31 | 108 | `FileList_CountEntries` |  |
| `0x0308193E` | 31 | 210 | `FileList_InitRoot` | Root directory cluster (Dir_GetRootCluster), depth 0 |
| `0x03081A10` | 31 | 380 | `FileList_RestorePosition` | Dir_GotoGlobalFileIndex: rebuilds path, page and cursor for the playing file |
| `0x03081C40` | 31 | 242 | `FileList_Init` | Window +0x14: filter type from arg (1 music, 3 TXT, 4 pictures, 5 ...), root name, count, restore, redraw msgs 0x149-0x14b |
| `0x03081D32` | 31 | 8 | `FileList_Deinit` | Window +0x18: clears a message |
| `0x03081D3A` | 31 | 126 | `FileList_Refresh` | Recount + reload after a change (msg 0x141) |
| `0x03081DB8` | 31 | 294 | `FileList_DeleteSelected` |  |
| `0x03081EDE` | 31 | 258 | `FileList_GoUp` | Parent directory; at the root -> task 1 (Library) or back |
| `0x03082042` | 31 | 254 | `FileList_Open` | Enters a folder or opens a file (FileList_OpenFile); empty -> message box |
| `0x03082140` | 31 | 644 | `FileList_Service` | Window +8: Yes/No dialog results (0xd9 yes -> delete + library dirty -> task 13, 0xda/0xdb no), card change, redraw |
| `0x030823C4` | 31 | 58 | `FileList_VolUp` ? | Volume-popup copy; no callers |
| `0x030823FE` | 31 | 58 | `FileList_VolDown` ? | Volume-popup copy; no callers |
| `0x030824B4` | 31 | 138 | `FileList_PrevPage` ? | Previous page |
| `0x0308253E` | 31 | 172 | `FileList_NextPage` ? | Next page |
| `0x030825EA` | 31 | 106 | `FileList_Exit` | Leaves to task 0 or 1 depending on the entry point |
| `0x03082654` | 31 | 338 | `FileList_GetEntryInfo` |  |
| `0x030827A6` | 31 | 1042 | `FileList_OpenFile` | Pictures -> task 6; TXT -> task 8; title "Files" (str 0x46) |
| `0x03082C74` | 31 | 66 | `FileList_AskDelete` | File selected: Yes/No dialog (window 0x030055fc), msg 0x147 |
| `0x03082CB6` | 31 | 232 | `FileList_CursorUp` | Cursor/page up with Lcd_SlideTransition, msg 0x142 |
| `0x03082E70` | 31 | 250 | `FileList_CursorDown` | Cursor/page down with slide |
| `0x03082F90` | 31 | 978 | `FileList_Key` | Window +0xc: Up/Down, A enter/open, Back up, long Back exit, Select -> delete dialog, wheel volume, key lock |
| `0x030833A4` | 31 | 84 | `FileList_InitScroll` ? | ScrollText_Init for the selected row |
| `0x030833F8` | 31 | 1052 | `FileList_PaintList` |  |
| `0x03083872` | 31 | 160 | `FileList_PaintVolume` | Volume popup |
| `0x03083912` | 31 | 114 | `FileList_Paint` | Window +0x10: list or volume popup, icons |

## Img Dec

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030846A8` | 18 | 16 | `ImgDec_SetFileOps` | Decoder file callbacks 0x03025100.. = Fs_ReadBytes, Fs_MoveTo, Fs_CloseFile |
| `0x030846C8` | 18 | 20 | `ImgDec_Open` | Decoder table 0x0302511c[ImgDec type](9, 0, 0, b): open + parse headers (JpegDec_Entry cmd 9) |
| `0x030846DC` | 18 | 20 | `ImgDec_DecodeRow` | Decoder(11): decode the next output row (0 -> ImgSvc msg 0x15b) |
| `0x03084704` | 18 | 20 | `ImgDec_GetRow` | Decoder(10): row buffer pointer + row index |
| `0x03084718` | 18 | 20 | `ImgDec_GetOutWidth` | Decoder(6): output width |
| `0x0308472C` | 18 | 20 | `ImgDec_GetImageSize` | Decoder(7): source image size |
| `0x03084740` | 18 | 26 | `ImgDec_GetOutputSize` | Decoder(8): output size + x offset |
| `0x03084774` | 18 | 46 | `ImgDec_LoadDecoder` |  |

## JPEG decoder

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03089654` | 19 | 170 | `JpegDec_Entry` | ImgDec table[0]: 6 -> output width, 7 -> image w/h, 8 -> output w/h + x offset, 9 -> open (JpegDec_Open, width &lt;= 320, scale, centring), 10 -> next row pointer/index, 11 -> decode a row (JpegDec_DecodeRow) |
| `0x0308971C` | 19 | 336 | `JpegDec_Reset` | Clears decoder state, quant/Huffman tables, component arrays |
| `0x0308986C` | 19 | 328 | `JpegDec_ComputeMcuLayout` | Max sampling factors, per-component blocks per MCU and widths |
| `0x030899B4` | 19 | 854 | `JpegDec_FitOutput` ? | Size limit 8000, scale against the target box, sets the output size |
| `0x03089D0A` | 19 | 92 | `JpegDec_ChooseScale` ? | IDCT scale 1, 1/2, 1/4, 1/8 so the image fits the box |
| `0x03089D72` | 19 | 72 | `JpegDec_StartScan` ? | Find SOS, MCU layout, Huffman tables, scan check, restart counter, bit reader; 1 on success |
| `0x03089DBA` | 19 | 68 | `JpegDec_StartScan2` ? | Same, 0 on success / -216 |
| `0x03089DFE` | 19 | 286 | `JpegDec_CheckComponents` | 1 (grey) or 3 components; sampling layouts supported, else -225/-226 |
| `0x03089F1C` | 19 | 28 | `JpegDec_Prepare` ? | Components + scale + scan start; no callers |
| `0x03089F38` | 19 | 80 | `JpegDec_Open` | Reset, JpegDec_ReadHeaders, component check, scale, first scan |
| `0x0308A000` | 19 | 134 | `JpegDec_ParseDqt` | DQT segment (length, Pq/Tq, 64 entries); -203 |
| `0x0308A086` | 19 | 232 | `JpegDec_ParseDht` | DHT segment (class/id, 16 BITS, values); -202 |
| `0x0308A16E` | 19 | 190 | `JpegDec_ParseSof` | SOF: precision, height, width (1..8000), components; -205/-206 |
| `0x0308A22C` | 19 | 32 | `JpegDec_ParseDri` | DRI: restart interval (0x03026558); -211 |
| `0x0308A24C` | 19 | 28 | `JpegDec_NextMarker` | Skips to 0xFF, then past fill 0xFF bytes |
| `0x0308A268` | 19 | 36 | `JpegDec_SkipSegment` | Length word, skip; -210 |
| `0x0308A28C` | 19 | 332 | `JpegDec_ProcessMarkers` |  |
| `0x0308A3F2` | 19 | 70 | `JpegDec_ReadHeaders2` ? | SOI (FF D8) + marker loop copy; no callers; -217 |
| `0x0308A438` | 19 | 126 | `JpegDec_ReadHeaders` | SOI (FF D8), markers, SOF |
| `0x0308A4B6` | 19 | 224 | `JpegDec_ParseSos` | SOS: components in scan, table selectors |
| `0x0308A5E6` | 19 | 30 | `JpegDec_FindSos` | Markers until SOS (0xDA) -> JpegDec_ParseSos; EOI (0xD9) -> 0 |
| `0x0308A604` | 19 | 24 | `JpegDec_ResumeMarkers` ? | Bit count 16, marker + length, JpegDec_ProcessMarkers; body continues at 0x0308a606 |
| `0x0308A632` | 19 | 102 | `JpegDec_SaveRowState` ? |  |
| `0x0308A698` | 19 | 50 | `JpegDec_CheckScan` ? | Scan parameters valid; -222 |
| `0x0308A6D8` | 19 | 40 | `JpegDec_FillBuffer` | Reads the next 4 KiB into the input buffer |
| `0x0308A700` | 19 | 2 | `JpegDec_Stub` ? | Empty |
| `0x0308A702` | 19 | 30 | `JpegDec_GetByte` | Next input byte, refills at the 4 KiB end |
| `0x0308A720` | 19 | 42 | `JpegDec_GetByteUnstuffed` | Entropy-data byte: FF 00 -> FF, marker detection |
| `0x0308A7A2` | 19 | 12 | `JpegDec_UngetByte` | Pushes a byte back into the input buffer |
| `0x0308A7AE` | 19 | 74 | `JpegDec_InitBitReader` | Aligns/primes the bit buffer |
| `0x0308A7F8` | 19 | 954 | `JpegDec_DecodeBlock` | Huffman DC/AC decode of one 8x8 block (run/size, extend, zig-zag, dequant) |
| `0x0308ABC6` | 19 | 110 | `JpegDec_HandleRestart` | RSTn marker: resync, reset DC predictors; -228 |
| `0x0308AC34` | 19 | 54 | `JpegDec_FillBits` | Refills the bit buffer |
| `0x0308AC6A` | 19 | 72 | `JpegDec_HuffDecode` | 8-bit lookahead (+0x400) then max-code search (+0x500) |
| `0x0308ACB2` | 19 | 442 | `JpegDec_DecodeMcu` | All blocks of an MCU, restart handling, IDCT by scale (8x8 / 4x4 / 2x2 / DC) |
| `0x0308AE6C` | 19 | 84 | `JpegDec_DecodeMcuRow` ? | One MCU row |
| `0x0308AEC0` | 19 | 250 | `JpegDec_ScaleRow` ? | Fixed-point horizontal scaling to the output width |
| `0x0308AFBA` | 19 | 148 | `JpegDec_ProduceRows` ? | Decodes MCU rows into the line buffer and scales them |
| `0x0308B066` | 19 | 1142 | `JpegDec_DecodeRow` |  |
| `0x0308B4F0` | 19 | 66 | `JpegDec_SkipBits` | Drops n bits |
| `0x0308B532` | 19 | 88 | `JpegDec_ReadBits` | N bits for header parsing (8/16) |
| `0x0308B59C` | 19 | 294 | `JpegDec_BuildHuffTable` | Code lengths from BITS, codes, lookahead and max-code tables |
| `0x0308B6C2` | 19 | 220 | `JpegDec_PrepareHuffTables` | Table storage (0x0302e7e8, 0xd00 each) + JpegDec_BuildHuffTable; -221 |
| `0x0308B7E0` | 19 | 938 | `JpegDec_Idct8x8` | Full 8x8 integer IDCT (scale 1) |
| `0x0308BB9C` | 19 | 564 | `JpegDec_Idct4x4` | Reduced 4x4 IDCT (scale 1/2), zero-AC shortcut |
| `0x0308BDD2` | 19 | 132 | `JpegDec_Idct2x2` | Reduced 2x2 IDCT (scale 1/4) |
| `0x0308BE56` | 19 | 32 | `JpegDec_Idct1x1` | DC only: (dc + 4) >> 3 + 128, clamped (scale 1/8) |

## Lib Item Popup

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03083030` | 25 | 30 | `LibItemPopup_Init` | Window 0x03024be4 +0x14: 2 items (string ids at 0x03024be0: 0x5f "Add to favorites", 0x34 "Exit"), msg 0x173 |
| `0x0308304E` | 25 | 2 | `LibItemPopup_Deinit` | Window +0x18: empty |
| `0x03083050` | 25 | 4 | `LibItemPopup_Service` | Window +8: returns 0 |
| `0x03083054` | 25 | 422 | `LibItemPopup_Key` | Window +0xc: Up/Down (Left/Right in layout 5), A/Back on "Add to favorites" -> LibItemPopup_AddToFavorites for the selected song/list; B -> close (msg 0x160) |
| `0x030831FE` | 25 | 388 | `LibItemPopup_Paint` | Window +0x10: frame image 0xd1, rows 0xd2 / selected 0xd3 (red text) |
| `0x030833C8` | 25 | 36 | `LibItemPopup_AddToFavorites` | LibDb_ReadRecord -> Favorites_Add(1, cluster, index) + Favorites_Save |

## Library build screen

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 5 | 100 | `LibraryBuild_DrawProgress` | Image 0xd4+step at (0x67,0x70) + string 0x61, white text, flush |
| `0x03081628` | 5 | 158 | `LibraryBuild_Rebuild` | Rebuilds the media library and saves the settings |
| `0x030816C8` | 5 | 118 | `LibraryBuild_Init` | Window +0x14: return task = arg[0]; draws the library picture (0xd8) and string 0x50 |
| `0x0308173E` | 5 | 2 | `LibraryBuild_Deinit` | Window +0x18: empty |
| `0x03081740` | 5 | 288 | `LibraryBuild_Service` | Window +8: if settings block: clear, LibraryBuild_Rebuild, msg 0x18d; returns -1 |
| `0x03081860` | 5 | 4 | `LibraryBuild_Key` | Window +0xc: returns 0 |
| `0x03081864` | 5 | 12 | `LibraryBuild_Paint` |  |
| `0x0308FFBC` | 40 | 476 | `LibraryBuild_ResetFavArea` ? | Stage 3 of the library build: if the saved favourites count is not 0, sets it to 0, writes a header into the other spare area and switches to it |

## Library lists

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03081660` | 23 | 98 | `LibList_GetFirstIndex` ? | First DB index of the current sub-list |
| `0x030816C2` | 23 | 160 | `LibList_DeleteRecord` ? | Marks the record deleted, removes it from the sort list and saves the settings |
| `0x03081762` | 23 | 140 | `LibList_DeleteSelected` ? | Walks Dir_FindFileD/C to the selected entry, LibList_DeleteRecord; no callers in section 23 |
| `0x030817EE` | 23 | 222 | `LibList_IsNowPlaying` ? | Player active and All Music: compares the row's record with the playing file (0x03022f48/0x03022f4c) |
| `0x030818CC` | 23 | 154 | `LibList_ResetState` | 7-row page cache (0x10c-byte rows from 0x03023ba8, ring), depth/index arrays cleared |
| `0x03081966` | 23 | 48 | `LibList_FillUnknown` ? | Empty name -> string 0x12 "Unknown" |
| `0x03081996` | 23 | 336 | `LibList_GetItemName` | Name of a row by category/depth (DB read via LibList_ReadName, Favorites_GetEntry); strips the extension list |
| `0x03081B2C` | 23 | 588 | `LibList_LoadPage` | Fills the 7-row page cache (0 = all, 1 = scroll down, 2 = up); "Unknown" fallback |
| `0x03081D78` | 23 | 430 | `LibList_LoadRows` ? | Row cache fill for the other scroll direction |
| `0x03081F6E` | 23 | 40 | `LibList_Refresh` ? | Count + first index + LibList_LoadPage(0) |
| `0x03081F96` | 23 | 52 | `LibList_Init` | Window +0x14: reset, restore position (LibList_RestorePos), sort info, refresh, msgs 0x160/0x17c |
| `0x03081FCA` | 23 | 8 | `LibList_Deinit` | Window +0x18: clears a message |
| `0x03081FD2` | 23 | 58 | `LibList_VolumeUp` ? | Volume-popup copy; no callers |
| `0x0308200C` | 23 | 58 | `LibList_VolumeDown` ? | Volume-popup copy; no callers |
| `0x03082058` | 23 | 196 | `LibList_ReadName` ? | Reads a name from the DB (index -> 0x800-byte record) via Disk_ReadBytes(0x30001) |
| `0x03082188` | 23 | 178 | `LibList_LoadSortInfo` ? |  |
| `0x0308223A` | 23 | 192 | `LibList_RestorePos` ? | Title string = arg[1]; depth, start indices and cursor ids from arg |
| `0x03082344` | 23 | 1478 | `LibList_Key` |  |
| `0x03082992` | 23 | 242 | `LibList_Service` | Window +8: msg 0x182 -> message box; 0xdd -> task 1 |
| `0x03082A84` | 23 | 84 | `LibList_InitScroll` ? | ScrollText_Init for the selected row |
| `0x03082AD8` | 23 | 838 | `LibList_PaintList` | List background, title, rows, cursor bar, now-playing mark, scrolling name, battery |
| `0x03082F06` | 23 | 160 | `LibList_PaintVolume` | Volume popup |
| `0x03082FA6` | 23 | 114 | `LibList_Paint` | Window +0x10: list or volume popup + icons |
| `0x03083030` | 24 | 738 | `LibList_PlaySelected` |  |

## Library menu

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 22 | 88 | `LibMenu_Init` | Window +0x14: SD card newly present -> disk 4 + msg 0x1bc (rebuild); cursor from arg (LibMenu_SetCursor); msg 0x180 when arg == 9 (resume) else 0x17e |
| `0x0308161C` | 22 | 2 | `LibMenu_Deinit` | Window +0x18: empty |
| `0x03081632` | 22 | 26 | `LibMenu_ActionToRow` ? | 0-4 -> same row, 6 -> 5, 7 -> 6, else 0 |
| `0x0308170C` | 22 | 626 | `LibMenu_Open` | Disk choice (SD card detect GPIO0_11); 1-4 -> task 2 (category list) if settings block != 0; 6 -> task 9 arg 1 (Directory List); 7 -> Favorites_Load, task 2 if settings block != 0; 8 -> rebuild (task 13); 9 -> resume; empty -> message box |
| `0x03081986` | 22 | 154 | `LibMenu_Service` | Window +8: msg 0x1bc -> library dirty + task 13; msg 0x17a -> LibMenu_Open(0); msg 0x180 -> LibMenu_Open(9) |
| `0x03081A20` | 22 | 58 | `LibMenu_VolumeUp` ? | Copy of Home_VolumeUp; no callers |
| `0x03081A5A` | 22 | 58 | `LibMenu_VolumeDown` ? | Copy of Home_VolumeDown; no callers |
| `0x03081A94` | 22 | 818 | `LibMenu_Key` | Window +0xc: Up/Down scroll (7-row pages), A -> LibMenu_Open(action of the row), B / long B -> task 0, Play long -> msg 0x17a, wheel -> volume popup, key-lock popup |
| `0x03081E20` | 22 | 556 | `LibMenu_PaintList` | The list background and "Library" (str 0x50); rows 23 px apart from y 0x3d, cursor bar; partial redraw on msg 0x15f |
| `0x03082068` | 22 | 148 | `LibMenu_PaintVolume` |  |
| `0x030820FC` | 22 | 114 | `LibMenu_Paint` | Window +0x10: list or volume popup; volume + battery icons |

## Library scan

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03082400` | 38 | 32 | `LibScan_ClearTagFields` ? |  |
| `0x03082420` | 38 | 48 | `LibScan_ClearBuffers` | Two 4 KiB buffers cleared, one set to 0xFF |
| `0x03082450` | 38 | 348 | `LibScan_PackName` ? | UTF-16 name into the record (+0x300), up to 0x80 units |
| `0x030825AC` | 38 | 142 | `LibScan_AddFile` ? | Appends a found file to the scan table (g_file_table, 0x27e-byte entries); -1 when full |
| `0x0308263A` | 38 | 48 | `LibScan_IsFavorite` ? | Entry present in g_favorites_list; no callers |
| `0x0308266A` | 38 | 2646 | `LibScan_Run` | Library build stage 1 (section 38): walks all folders (Dir_Init / Dir_NextSubdir / Dir_FindFileB) for "MP1...DSF" + "CUE", reads tags (File_OpenByLocation + tag readers), writes 0x800-byte records to the DB, Wdt_Kick; FAVOURITES: builds a new list (0x0307cf10) keeping only entries of the RAM list g_favorites_list whose (cluster, entry) is found on the scanned disk, then saves it to the CURRENT disk's block (2 internal / 3 SD). The RAM list is not reloaded for that disk first, so a card change (rebuild of the other disk) wipes favourites: device-confirmed 2026-11-18 |

## Library sorting

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03081948` | 39 | 202 | `LibSort_CompareNames` | Compares two records' sort names (0x100 bytes each from the DB); 2 = error |
| `0x03081A12` | 39 | 116 | `LibSort_Partition` ? | Comparison-driven step of the sort (Wdt_Kick); no callers |
| `0x03081A86` | 39 | 40 | `LibSort_ClearKey` ? | Clears a key buffer; no callers |
| `0x03081AAE` | 39 | 132 | `LibSort_NormalizeKey` | Key text cleanup over 0x48 / 0x5b positions |
| `0x03081B32` | 39 | 186 | `LibSort_ReadKeys` | 8-byte key of each record (field offset) into the work table 0x03024098 |
| `0x03081BEC` | 39 | 372 | `LibSort_BuildGroups` | Groups records by key (artist / album / genre) into index tables at reserved base + 0x40000 / 0x44000 |
| `0x03081D8C` | 39 | 386 | `LibSort_SortChunk` | Sorts a chunk of up to 0x3800 bytes of index (LibSort_CompareNames) |
| `0x03081F0E` | 39 | 258 | `LibSort_SortByPinyin` | Gbk_PinyinSortKey keys, then chunk sorts |
| `0x03082010` | 39 | 460 | `LibSort_SortCategory` | Per category: keys, normalisation, groups, pinyin sort (recursive for sub-levels); work area 0x0302408c (0x18800) |
| `0x03082214` | 39 | 728 | `LibSort_Run` | Library build stage 2 (section 39): sorts All Music / Artist / Album / Genre, writes the sort tables (Disk_WriteSectors), fills the settings block counts, progress via MainWindow_CallEntry0 |

## Lyrics

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030817AC` | 27 | 378 | `Lyrics_Update` |  |
| `0x03081970` | 27 | 74 | `Lyrics_Refill` | Reads the next 0x400 bytes of the .lrc file into 0x03023cfc |
| `0x030819BA` | 27 | 212 | `Lyrics_ParseTimeTag` | Finds the next "[mm:ss" tag (refills across the buffer end) |
| `0x03081A8E` | 27 | 762 | `Lyrics_FindLineForTime` |  |
| `0x03081E04` | 27 | 206 | `Lyrics_NextLine` | Next tag and its text |
| `0x03081ED2` | 27 | 28 | `Lyrics_Close` | Fs_CloseFile(lyrics handle 0x03023b64) |
| `0x0308207E` | 27 | 74 | `Lyrics_CopyUtf16` ? | No callers |
| `0x030820C8` | 27 | 530 | `Lyrics_Open` | First line for the current time |

## Main

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030817D6` | 1 | 210 | `Main_InitClocksAndIrqs` ? | Called by Main_Init: clock manager setup, Pmu_CoreBPowerOff(1) (core B off), USB IRQ off, CRU soft-reset + clock-gate defaults (inlined), then the Int_InitSystemIrqs sequence |
| `0x030818A8` | 1 | 56 | `Main_InitGlobals` ? |  |
| `0x030818E0` | 1 | 60 | `Main_InitDisplayAndLogo` | No callers found |
| `0x03081986` | 1 | 252 | `Main_FileSysInit_ScanFwFile` | Mounts the file system and looks for an update file. No version check |
| `0x03081A82` | 1 | 64 | `Main_SelectFirstTask` | Chooses the first screen: the USB screen with USB power, else the main menu. No callers found (the start-up code has the same code inline) |

## Main menu

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 21 | 70 | `Home_Init` |  |
| `0x0308160A` | 21 | 10 | `Home_Deinit` | Window +0x18 |
| `0x030816A0` | 21 | 378 | `Home_Service` | Window +8. msg 0x192 (update file found): draws the "updating" picture; if the last library disk is not the internal one, switches to it and comes back; then runs the updater, saves the settings and lets the watchdog restart the player. msg 0x1b7 -> task 0x2f; after a firmware change -> task 10 arg 5 |
| `0x0308181A` | 21 | 58 | `Home_VolumeUp` ? | No callers |
| `0x03081854` | 21 | 58 | `Home_VolumeDown` ? | Same, - 1; no callers |
| `0x0308188E` | 21 | 336 | `Home_OpenSelected` | Item 0 (MUSIC slot): SD/internal disk choice (GPIO0_11 card detect), library dirty -> task 13, else task 1; 1 -> task 10 arg 7; 3 -> task 9 arg 5; 4 -> task 10 arg 3; 5 -> task 10 arg 4 |
| `0x030819E4` | 21 | 714 | `Home_Key` | Window +0xc: Up/Down/Left/Right move in the 2 x 3 grid (0x03023b94), A opens (Home_OpenSelected), wheel -> volume popup (msg 1); key-lock events 0x41000000/0x42000000 -> lock popup; msg 0x16a + VBUS -> volume 100 + open; msg 0x1bb -> A |
| `0x03081D7C` | 21 | 94 | `Home_AnimTick` ? | Msg 0x2f: every 10 ticks, 9 steps of Lcd_SetOrientation(1, ...) then redraw; no callers |
| `0x03081DDA` | 21 | 204 | `Home_PaintGrid` | Background picture 0xe + status bar; on msg 0x2d draws the image of the selected item from the table at 0x03023b64 |
| `0x03081EA6` | 21 | 160 | `Home_PaintVolume` |  |
| `0x03081F88` | 21 | 148 | `Home_Paint` | Window +0x10: skipped in DAC mode / msg 0x1bb; grid or volume popup; volume icon 0x49..0x4c, battery icon 0x11e + level |

## Now playing

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 27 | 148 | `NowPlaying_Init` |  |
| `0x03081658` | 27 | 76 | `NowPlaying_Deinit` |  |
| `0x03081744` | 27 | 2 | `NowPlaying_Stub` ? | Empty (called by NowPlaying_Deinit) |
| `0x0308174A` | 27 | 34 | `NowPlaying_RequestRedraw` ? | Clear msg, msg 0x33; no callers |
| `0x03081774` | 27 | 48 | `NowPlaying_StartPlayer` |  |
| `0x0308238C` | 27 | 50 | `NowPlaying_InitScroll` ? | ScrollText_Init for a long title |
| `0x030823BE` | 27 | 604 | `NowPlaying_Service` | Window +8: player messages (0xee / 0x4d end of list -> task 0, 0x4f / 0xeb track change -> new info, lyrics reopen), favourites reload, ticks |
| `0x0308261A` | 27 | 222 | `NowPlaying_DrawTrackNumber` ? | Small text at (0x28, 10): position in the list |
| `0x030826F8` | 27 | 594 | `NowPlaying_DrawFormatInfo` | Builds "NN BIT NNN.N KHZ" and draws it |
| `0x030829A2` | 27 | 360 | `NowPlaying_DrawTags` | Title/artist/album rows at x 0xa8, y 0x5b/0x70/0x85 (icon 0x45), "Unknown" (str 0x12) when empty |
| `0x03082B0A` | 27 | 242 | `NowPlaying_DrawTime` | Elapsed / total "mm:ss" at y 0xcb with the bar end caps (image 0x21) |
| `0x03082BFC` | 27 | 256 | `NowPlaying_LoadCoverArt` | Opens the playing file (File_OpenByLocation), Cover_GetPicInfo + Cover_StartDecode + ImgThumb_DecodeLoop (section 18) |
| `0x03082D28` | 27 | 1946 | `NowPlaying_PaintMain` | Background image 0x1a, status, cover art, tags, format line, progress bar, time, lyrics (Lyrics_Update), per-part redraw msgs 0x3c..0x4c |
| `0x03083558` | 27 | 148 | `NowPlaying_PaintVolume` |  |
| `0x030835EC` | 27 | 68 | `NowPlaying_Paint` | Window +0x10: main or volume popup, battery icon |
| `0x03083630` | 27 | 44 | `NowPlaying_VolumeUp` ? | No callers |
| `0x0308365C` | 27 | 44 | `NowPlaying_VolumeDown` ? | Volume-popup copy; no callers |
| `0x03083688` | 27 | 1968 | `NowPlaying_Key` |  |

## Panel driver

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03080EB4` | 4 | 46 | `LcdPanel_Standby` | 0x28 display off, 0x10 sleep in |
| `0x03080EE2` | 4 | 46 | `LcdPanel_Wakeup` | 0x11 sleep out, 120 ms, 0x29 display on |
| `0x03080F10` | 4 | 24 | `LcdPanel_WriteReg` |  |
| `0x03080FBA` | 4 | 50 | `LcdPanel_Clear` | Fills 296x240 |
| `0x03080FEC` | 4 | 122 | `LcdPanel_BlitDma` |  |
| `0x0308106E` | 4 | 30 | `LcdPanel_BeginRamWrite` | Vop mode 0, cmd 0x2C (RAMWR), Vop mode 2 |
| `0x0308108C` | 4 | 1160 | `LcdPanel_Init` | Reset on GPIO2_15 (H10/L100/H10 ms), SWRESET, 0xDF 98 53 unlock + 0xDE page select (Jadard JD9853-style command set [?]), MADCTL 0x36=0xA0, COLMOD 0x3A=0x05 (RGB565) |
| `0x03081520` | 4 | 50 | `LcdPanel_ClearBlack` |  |
| `0x03081552` | 4 | 50 | `LcdPanel_ClearBlack2` | Identical to LcdPanel_ClearBlack; this one is in the ops table |
| `0x030815BE` | 4 | 2 | `LcdPanel_Nop8` | Bx lr (ops slot 8) |
| `0x030815C0` | 4 | 2 | `LcdPanel_Nop9` | Bx lr (ops slot 9) |

## Picture viewer

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 17 | 42 | `Pictures_StartImageService` |  |
| `0x030815F8` | 17 | 60 | `Pictures_Init` | Window +0x14: slideshow flag settings block+0x1b2 (0x03022a46) -> Backlight_Hold + PowerOffTimerA_Hold; starts the image service |
| `0x03081634` | 17 | 30 | `Pictures_Deinit` | Window +0x18: backlight idle reset, power-off timer restart after a slideshow |
| `0x03081652` | 17 | 190 | `Pictures_ShowNotice` ? | Decode-state dependent: message box (msg 299 + Window_Push) or stores the request and asks the service to redraw (cmd 0x151) |
| `0x03081710` | 17 | 848 | `Pictures_Service` | Slideshow timing; back -> task 9 |
| `0x03081B0A` | 17 | 896 | `Pictures_Key` |  |
| `0x03081E8A` | 17 | 310 | `Pictures_Paint` | Window +0x10: Gui_DrawBitmap of the decoded frame on redraw messages |
| `0x03082036` | 17 | 60 | `Pictures_FlushLayer` ? | Fb_SelectLayer + Gui_SetDrawWindow + LCD flush |
| `0x03082072` | 17 | 78 | `Pictures_MarkUnsupported` ? |  |

## Playback control

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x0308BF84` | 33 | 4 | `Playback_Command_thunk` | B.w Playback_Command (the address the UI overlays call) |
| `0x0308BF88` | 33 | 16 | `Playback_SyncVolume` ? | 0x03022dc0 = 0, cached volume = settings block |
| `0x0308BF98` | 33 | 126 | `Playback_SetEqLevel` ? | Picks the EQ gain step (0x0304855d) from the preset (0x0304855c) and the volume, then Playback_SetupEffects |
| `0x0308C016` | 33 | 294 | `Playback_SelectCpuFreq` |  |
| `0x0308C146` | 33 | 164 | `Playback_SeekToTime` |  |
| `0x0308C1EA` | 33 | 198 | `Playback_OpenDecoder` ? | Opens the decoder and reads length, sample rate, bitrate, channels and bit depth |
| `0x0308C842` | 33 | 80 | `Playback_ReadTags` | Clears the tag block 0x03048580, File_OpenByLocation + Tag_ReadFileInfo (not for WMA, codec 1) |
| `0x0308C8CC` | 33 | 34 | `Playback_RegisterIrq` ? | IRQ 0xe (priority 0xe0) -> 0x030661a5; no callers |
| `0x0308C8EE` | 33 | 588 | `Playback_Start` |  |
| `0x0308CB3A` | 33 | 62 | `Playback_WaitIdle` |  |
| `0x0308CB78` | 33 | 216 | `Playback_Pause` |  |
| `0x0308CC50` | 33 | 470 | `Playback_GotoTrack` | (n) moves n tracks according to the play mode, then opens the decoder and starts core B |
| `0x0308CFB2` | 33 | 6 | `Playback_GetActive` ? |  |
| `0x0308CFB8` | 33 | 6 | `Playback_SetActive` |  |
| `0x0308D00C` | 33 | 24 | `Playback_UnregisterIrq` ? | IRQ 0xe off; no callers |
| `0x0308D424` | 33 | 92 | `Playback_Stop` ? | Cmd 0xe8: fade, wait, state 4 (stopped) |
| `0x0308D480` | 33 | 196 | `Playback_Resume` |  |
| `0x0308D544` | 33 | 168 | `Playback_RestartOutput` ? | Cmd 0xe9: seek to the current time, flush, first PCM block, DMA restart |
| `0x0308D5EC` | 33 | 200 | `Playback_Rewind` |  |
| `0x0308D6B4` | 33 | 12 | `Playback_SeekToCurrent` ? |  |
| `0x0308D6C0` | 33 | 210 | `Playback_FastForward` |  |
| `0x0308D842` | 33 | 44 | `Playback_EndFastForward` ? | Ends fast forward |
| `0x0308D86E` | 33 | 406 | `Playback_StopTrack` | Cmd 0xea: fade, DMA wait (0xd08), core B stop, close files, effect overlay exit; caller then Playback_SaveResumeInfo |
| `0x0308DA04` | 33 | 34 | `Playback_ChangeTrack` ? | Playback_StopTrack(1) + Playback_GotoTrack + msg 0x109 (= cmd 0x109); no callers |
| `0x0308DA26` | 33 | 24 | `Playback_SeekClamped` ? | = cmd 0xf4; no callers |
| `0x0308DA3E` | 33 | 36 | `Playback_SetPointA` ? | = cmd 0xf5 (A-B repeat point A); no callers |
| `0x0308DA62` | 33 | 176 | `Playback_AbRepeatTick` ? |  |
| `0x0308DB1A` | 33 | 168 | `Playback_AbRepeatCheck` | State 2 and position >= B: pause, seek to A, resume (repeat count setting settings block+0x19a) |
| `0x0308DBC2` | 33 | 312 | `Playback_Command` | 0xe5 start, 0xe6 pause, 0xe7 resume, 0xe8 stop, 0xe9 restart output, 0xea stop + save resume, 0xf2 fast forward, 0xf3 rewind, 0xf4 seek, 0xf5/0xf6/0xf7 A-B repeat set A / set B / off, 0xf8 apply volume, 0xfa sound settings (13 bytes) + EQ level, 0x106 refresh time, 0x109 change track, 0x10a stub |
| `0x0308DD48` | 33 | 136 | `Playback_CountFiles` ? | Fs_GetTotalFiles(audio extensions); none on internal + SD card present -> disk 4 |
| `0x0308EB58` | 33 | 252 | `Playback_RateClass` ? | Sample rate (Decoder_Rate) -> rate class for the effect tables |
| `0x0308EC9E` | 33 | 256 | `Playback_SetupEffects` |  |
| `0x0308EDA6` | 33 | 14 | `Playback_LoadEqOverlay` |  |
| `0x0308EDB4` | 33 | 42 | `Playback_ExitEffectFreq` ? |  |
| `0x0308F724` | 34 | 198 | `Playback_CodecFromExt` | Index in "MP1MP2MP3WMAWAVAPEFLAAACM4AOGGMP43GPDFFDSF" -> codec 0x03048b28: MP1-3 0 (MP3), WMA 1, WAV 3, APE 5, FLA 6, OGG 4, DFF 8, DSF 9; AAC/M4A/MP4/3GP by sniffed subtype (7 -> 2 AAC, 0xd -> 7 ALAC); else 0xff |
| `0x0308F810` | 34 | 762 | `Playback_OpenFile` | Display name from the long file name or the library DB record (+0x400 title, +0x500, +0x600) |
| `0x0308FC96` | 34 | 36 | `Playback_ClearOpenMsgs` ? | Clears the playback state word and msgs 0x46 / 0x39 / 0xf1 / 0x44 |
| `0x0308FCBA` | 34 | 120 | `Playback_CloseFiles` | Closes the main handle and the codec's extra handles through the file-ops close pointer |
| `0x0308FE94` | 34 | 240 | `Playback_SaveResumeInfo` | Resume data into settings block: list type (+0x89), name (+0x8b), record, file number |

## Settings

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 32 | 56 | `Settings_Init` |  |
| `0x030815FC` | 32 | 2 | `Settings_Deinit` | List +0x18: empty |
| `0x0308161C` | 32 | 104 | `Settings_LoadMenu` | Resets cursor/levels, reads the menu node record 0x7c ("Settings") via StrTbl_ReadField56 |
| `0x030816B8` | 32 | 506 | `Settings_PaintList` | Background, title, items with the current value marks, cursor bar, status bar |
| `0x030818B2` | 32 | 160 | `Settings_PaintVolume` | Volume popup |
| `0x03081952` | 32 | 126 | `Settings_Paint` | List +0x10: list or volume popup, icons |
| `0x030819D0` | 32 | 526 | `Settings_Service` | List +8: dialog results: factory reset (Settings_RestoreFactory, library dirty -> task 13), Bluetooth-related GPIO2_7/2_16/2_17 low + re-enter settings (0x03022b79 = 'U'), msg 0xcd -> task 13 |
| `0x03081C1A` | 32 | 58 | `Settings_VolumeUp` ? | Volume popup +1 (detail page key) |
| `0x03081C54` | 32 | 58 | `Settings_VolumeDown` ? | Volume popup -1 |
| `0x03081C8E` | 32 | 590 | `Settings_EnterNode` | Reads a menu node (StrTbl_ReadField56), loads the current value for value lists (backlight level preview, settings block+0x6c), back restores values |
| `0x03081EDC` | 32 | 1472 | `Settings_Key` | List +0xc: Up/Down, A enters a node or applies a value (Settings_ApplyItem), Back up a level (restores previews), exits to task 0 / 3 / 8 by entry point, wheel volume, key lock |
| `0x0308253E` | 32 | 18 | `Settings_SetBacklightTimeout` | Settings block = v |
| `0x03082550` | 32 | 10 | `Settings_SetBacklightPreview` ? | Stores the level being previewed (0x03023bc0) |
| `0x0308255A` | 32 | 10 | `Settings_SetOption16` ? |  |
| `0x03082564` | 32 | 90 | `Settings_SetSleepTimer` | Settings block = v; soft timer 0x03005788 removed / added |
| `0x030825BE` | 32 | 108 | `Settings_SetAutoPowerOff` | Settings block = v; PowerOffTimerA hold / restart |
| `0x0308262A` | 32 | 124 | `Settings_FormatSize` ? | Storage size text for the About page |
| `0x030826A6` | 32 | 50 | `Settings_AskUpdate` ? | Yes / No question for a firmware update; no callers |
| `0x030826D8` | 32 | 652 | `Settings_RestoreFactory` | Defaults from the stage3 descriptor block (+0x154: language, volume, backlight, timeouts...), clears favourites (reserved blocks 2/3), RTC = 2026-08-19 09:00:00 (the factory firmware date) |
| `0x030829CC` | 32 | 50 | `Settings_AskConfirm` ? | Yes/No dialog from Settings_ApplyItem |
| `0x030836D0` | 32 | 44 | `Settings_ShowNotice` ? | Opens a message box |
| `0x030836FC` | 32 | 1208 | `Settings_ApplyItem` |  |
| `0x03083F1C` | 32 | 2 | `Settings_Stub1` ? | Empty (2 bytes) |
| `0x03083F20` | 32 | 2 | `Settings_Stub2` ? | Empty |
| `0x03083F22` | 32 | 2 | `Settings_Stub3` ? | Empty |
| `0x03083F24` | 32 | 2 | `Settings_Stub4` ? | Empty |
| `0x0308446A` | 32 | 30 | `Settings_ApplyEqMode` ? | Msg 0x10c (sound setting change for the player) |
| `0x03084488` | 32 | 30 | `Settings_ApplyEqMode2` ? | Msg 0x10d |
| `0x030844A6` | 32 | 10 | `Settings_SetEqChoice` ? | Stores the chosen EQ entry (Normal ... Custom EQ); returns 0 |

## Settings detail pages

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030829FE` | 32 | 186 | `SetDetail_Init` | Detail page +0x14: Rtc_Fetch, BCD -> editable year (2000 + yy), month, day, hour, minute, second |
| `0x03082AB8` | 32 | 16 | `SetDetail_Deinit` | Detail page +0x18 |
| `0x03082AC8` | 32 | 4 | `SetDetail_Service` | Detail page +8: returns 0 |
| `0x03082AE8` | 32 | 162 | `SetDetail_StepField` | Date and time editor: steps the chosen field up or down, from one limit round to the other. The month's length is only looked at when the day itself is stepped |
| `0x03082B8A` | 32 | 398 | `SetDetail_EditTime` | Date/time field editing; A writes back as BCD with Rtc_Store, closes the page |
| `0x03082D18` | 32 | 340 | `SetDetail_Key` | Detail page +0xc: time editing keys, volume, back |
| `0x03082ED8` | 32 | 50 | `SetDetail_InitScroll` ? | ScrollText_Init |
| `0x03082F0A` | 32 | 144 | `SetDetail_DrawLine` ? | Background rows + Text_DrawInRect |
| `0x03082F9A` | 32 | 178 | `SetDetail_DrawNumber` ? | Small number text |
| `0x0308304C` | 32 | 500 | `SetDetail_PaintClock` | Date / time editor, 3 fields in each row |
| `0x0308327E` | 32 | 1046 | `SetDetail_Paint` | Battery digits |
| `0x03083F26` | 32 | 16 | `SetDetail_ReadFwInfo` | FwArea_ReadHeaderInfo2 (date / version for About) |

## Thumbnail service

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03084664` | 18 | 58 | `ImgSvc_MinMax` ? | 1 if hi != width |
| `0x030847B0` | 18 | 540 | `ImgSvc_OpenCurrent` | Fs_CursorStart(picture index 0x03022a43) else msg 0x155; open; type from extension table "JPGJPEBMP" (0x03005722) and magic (FF D8 -> JPEG, "BM" -> BMP); loads the decoder |
| `0x030849CC` | 18 | 52 | `ImgSvc_StepIndex` | Picture index +-1 with wrap over the count 0x03023144 |
| `0x03084A00` | 18 | 14 | `ImgSvc_PrevIsEmpty` ? |  |
| `0x03084A0E` | 18 | 14 | `ImgSvc_NextIsEmpty` ? |  |
| `0x03084A1C` | 18 | 12 | `ImgSvc_CurIsBusy` ? |  |
| `0x03084A28` | 18 | 12 | `ImgSvc_PrevIsBusy` ? |  |
| `0x03084A34` | 18 | 12 | `ImgSvc_NextIsBusy` ? |  |
| `0x03084A40` | 18 | 14 | `ImgSvc_CurFailed` ? |  |
| `0x03084A4E` | 18 | 14 | `ImgSvc_PrevFailed` ? |  |
| `0x03084A5C` | 18 | 14 | `ImgSvc_NextFailed` ? |  |
| `0x03084A6A` | 18 | 14 | `ImgSvc_PrevReady` ? |  |
| `0x03084A78` | 18 | 14 | `ImgSvc_NextReady` ? |  |
| `0x03084A86` | 18 | 44 | `ImgSvc_ResetSlots` | Slots {0, 3, 3}, layer = Fb_GetLayer, ticks |
| `0x03084AC0` | 18 | 424 | `ImgSvc_Command` | 0x14d open current, 0x14e decode next part (-> msg 0x159 / 0x15b), 0x14f/0x150 slideshow off/on (settings block+0x1b2), 0x151 close file, 0x152/0x153 move previous/next |
| `0x03084CA0` | 18 | 116 | `ImgSvc_Init` | Service node +8: picture index/flags from arg, screen size 0x03022df4/6, ImgSvc_ResetSlots, clock manager module 0x1a, msg 0x14d |
| `0x03084D14` | 18 | 210 | `ImgSvc_Service` | Service node +0xc: runs the queued commands (0x14d/0x14e/0x151...) and the slot state machine |
| `0x03084DE6` | 18 | 38 | `ImgSvc_Deinit` | Service node +0x10: clock manager exit, close file, orientation 0, layer 0, LCD flush resume |

## USB audio (never selected)

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03082928` | 11 | 36 | `UsbSound_RingFree` ? |  |
| `0x0308294C` | 11 | 76 | `UsbSound_RingPut` ? |  |
| `0x03082998` | 11 | 112 | `UsbSound_VolumeSetCb` ? | Control-OUT completion of SET_CUR volume: 0x8000 -> 0, 0x80ff -> 60, else (v-0x8000)\*60/255 into host volume 0x03023e0c |
| `0x03082A08` | 11 | 362 | `UsbSound_Setup` | Function +0x18: GET_DESCRIPTOR HID report (0x22, 0x21 bytes at 0x03023ea2); SET_INTERFACE alt 1 -> UsbCore_ActivateEp(0x02 iso OUT, 0x83 HID IN); GET/SET_IDLE; UAC SET_CUR (mute/volume), GET_CUR/MIN 0x8000/MAX 0x80ff/RES 1 |
| `0x03082B72` | 11 | 224 | `UsbSound_EpEvent` | Function +0x28: EP2 OUT data -> UsbCore_ReadFifo, even/odd iso frame toggle, ring put; event 0x10 (enum done) -> MPS 0xc0 |
| `0x03082C52` | 11 | 6 | `UsbSound_OnResume` | Function +0x20: msg 8 |
| `0x03082C58` | 11 | 12 | `UsbSound_OnSuspend` | Function +0x1c: alt setting off, msg 9 |
| `0x03082C64` | 11 | 12 | `UsbSound_OnDisconnect` | Function +0x24: alt setting off, msg 9 |
| `0x03082C70` | 11 | 66 | `UsbSound_SendHidKey` | 1-byte HID report on EP3: bit 0..7 pressed, 8 = release |
| `0x03082CBC` | 11 | 42 | `UsbSound_Init` | Class table init (mask 4): clears state, DMA buffer 0x0302e02c, function 0x03023ec4, UsbCore_RegisterFunction; body continues at 0x03082cbe |
| `0x03082CE6` | 11 | 40 | `UsbSound_Deinit` | Class table deinit: stop playback (state 4), PowerOffTimerA_Restart, Dac_Stub2(0) |
| `0x03082D3C` | 11 | 122 | `UsbSound_ApplyVolume` ? | Scales samples by host volume/60, zero when settings block == 0; silence flag 0x03023f54 |
| `0x03082DB6` | 11 | 26 | `UsbSound_GetDmaBlock` ? |  |
| `0x03082DD0` | 11 | 26 | `UsbSound_RingUsed` | Bytes in the ring |
| `0x03082DEA` | 11 | 64 | `UsbSound_RingGet` ? | Reads up to len bytes from the ring |
| `0x03082E2A` | 11 | 112 | `UsbSound_FillDmaBlock` ? | Fills the next 0x800-byte half from the ring; empty -> clear buffer, 0 |
| `0x03082E9A` | 11 | 78 | `UsbSound_DmaDoneCb` | DMA ch5 completion (self-registered): refill, volume, Dma1_Start(5, buf, I2S1_TXDR) |
| `0x03082EE8` | 11 | 36 | `UsbSound_ResetDmaBlocks` ? | Block size 0x200, index 0, clear 0x1000 bytes |
| `0x03082F4E` | 11 | 482 | `UsbSound_Start` | Sets the DAC's rate, I2S, the DMA channel and the volume, then starts |
| `0x030831D0` | 11 | 44 | `UsbSound_HandleMsg` ? | 1 if handled |
| `0x03083206` | 11 | 80 | `UsbSound_Service` | Class table service: ring > 0x6c00 -> PowerOffTimerA_Hold, UsbSound_Start |
| `0x03083280` | 11 | 162 | `UsbSound_Key` | Called from UsbMenu_Key: wheel/Up/Down -> settings block +-1 + Dac_SetVolume; Right/Left/A -> HID keys 4/5/3 then release |
| `0x03083322` | 11 | 12 | `UsbSound_RingReset` ? |  |
| `0x03083358` | 11 | 154 | `UsbSound_Pause` |  |
| `0x030833F2` | 11 | 214 | `UsbSound_Resume` |  |
| `0x030834C8` | 11 | 78 | `UsbSound_FlowControl` ? | Pauses the output when the ring holds less than 0x3000 bytes; resumes above 0x6c00 |

## USB control requests

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 10 | 40 | `UsbLink_WaitResume2` ? | While USB power is there: waits while suspended; on resume -> msg 8; no callers |
| `0x030815EC` | 10 | 66 | `UsbLink_WaitResume` |  |
| `0x0308162E` | 10 | 198 | `UsbLink_Init` | Connects again and waits up to 10 s for the computer, else msg 0x11; starts charging |
| `0x030816F4` | 10 | 160 | `UsbLink_Service` | Ends the USB screen (msg 10) on msg 5 gone, msg 7 or msg 0x192; msg 8 = resumed |
| `0x03081794` | 10 | 120 | `UsbLink_Deinit` |  |

## USB device core

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030818E0` | 10 | 114 | `UsbCore_ActivateEp` | OUT: DAINTMSK bit 16+n, DOEPTSIZ, DOEPCTLn = 0x94008000 / type&lt;&lt;18 / maxpkt |
| `0x03081952` | 10 | 142 | `UsbCore_WriteEp0` | Waits for NP TX FIFO space (prints an error if there is none), DIEPTSIZ0, DIEPCTL0 = EPENA/CNAK, pushes words to FIFO 0x60081000 |
| `0x030819E0` | 10 | 196 | `UsbCore_ReadFifo` | Pops the RX FIFO; >= 512 bytes aligned -> DMA1; unaligned via bounce buffer 0x03023c08; ep 0 re-arms DOEPTSIZ0 |
| `0x03081AA4` | 10 | 284 | `UsbCore_WriteEp` | prints an error if no FIFO space; DIEPTSIZn, DATA0/1 toggle, EPENA/CNAK, FIFO push (DMA1 for >= 512 aligned) |
| `0x03081BE6` | 10 | 60 | `UsbCore_Ep0SendData` ? | Next &lt;= 64-byte chunk of a control IN transfer; state 2 = more, 3 = status |
| `0x03081C22` | 10 | 34 | `UsbCore_Ep0Stall` | DIEPCTL0 / DOEPCTL0 /= STALL |
| `0x03081C44` | 10 | 40 | `UsbCore_EpEnable` |  |
| `0x03081C6C` | 10 | 40 | `UsbCore_EpSetNak` |  |
| `0x03081C94` | 10 | 6 | `UsbCore_Ep0SendZlp` | UsbCore_WriteEp0(0) |
| `0x03081CB2` | 10 | 90 | `UsbCore_SetEpStall` | Set/clear STALL on DIEPCTLn/DOEPCTLn (IN: also EPDIS if enabled) |
| `0x03081D58` | 10 | 498 | `UsbCore_StdRequest` | Standard requests: GET_STATUS, CLEAR_FEATURE (endpoint halt -> class callback), SET_FEATURE (remote wakeup, test modes 1-5), SET_ADDRESS (DCFG), GET_DESCRIPTOR device/config/other-speed/string(0,1,2,3; 0xee MS OS -> stall)/qualifier; class requests -> function +0x18 |
| `0x03081F5E` | 10 | 12 | `UsbCore_SoftDisconnect` | Called by section 12 |
| `0x03081F6A` | 10 | 44 | `UsbCore_Connect` ? | Mode &lt; 2 -> Usb_CoreSoftReset(mode), else enable the USB IRQ |
| `0x03081F96` | 10 | 76 | `UsbCore_WaitConnect` |  |
| `0x03081FE2` | 10 | 6 | `UsbCore_IsConnected` | Called by section 12 |
| `0x03081FE8` | 10 | 6 | `UsbCore_IsSuspended` | Called by section 12 |
| `0x03081FEE` | 10 | 70 | `UsbCore_RegisterFunction` ? |  |
| `0x03082034` | 10 | 32 | `UsbCore_ResetState` ? | Zeroes the device state at 0x03023be0..0x03023c04, control buffer = 0x03023c08 |
| `0x03082054` | 10 | 4 | `UsbCore_GetCtrlXfer` ? | Returns &0x03023bec (control transfer record) |
| `0x030820F4` | 10 | 140 | `UsbCore_Ep0Handler` | EP0 state machine: 1 idle + setup (8) -> UsbCore_StdRequest; 2 data IN (4); 3 data OUT complete (2) -> callback, ZLP |
| `0x03082180` | 10 | 166 | `UsbCore_EnumDone` | DSTS speed: high speed (bulk 512) / FULL / LOW; EP0 MPS, function callback event 0x10, DCTL CGOUTNAK |

## USB mode menu

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x03084590` | 9 | 436 | `UsbMenu_ModeMenu` | "USB Mode" (str 0x74) on the list background: option 0 = "File Transfer" (0x75), 1 = "USB audio" (0x76, DAC mode); Up/Down toggle, A picks, B -> 0; 20 x 300 ticks (60 s) -> current selection (default 0, device-observed auto File Transfer); VBUS gone -> 0 + abort flag |
| `0x03084970` | 9 | 234 | `UsbMenu_Deinit` | Window +0x18: PowerOffTimerB_Stop; GPIO1_4 = 0, GPIO0_14 = 1 (USB back to the RK), GPIO2_1 = 1, GPIO0_12 = 0; after DAC mode with VBUS: GPIO1_0 = 1; key IRQ 0x23 = Key_TickCallback2 again; g_usb_dac_mode = 0 |
| `0x03084B9E` | 9 | 358 | `UsbMenu_Key` | Window +0xc: B (0x40000040) -> main menu; Back (0x40000002) twice within 1 s (not in DAC mode) -> library dirty, msgs 0x16a/0x17a, main menu; when 0x03022b7c == 1 forwards Left/Right/Up/Down/A to 0x03083280 (USB-overlay key/volume handler [?]) |
| `0x03084D08` | 9 | 160 | `UsbMenu_DrawVolumeOverlay` ? | Menu background (0xe) and status bar |
| `0x03084DA8` | 9 | 252 | `UsbMenu_Paint` | Window +0x10: picture 3 for File Transfer; the music picture (0x11) and the clock in DAC mode; volume and battery icons |

## Other functions

| Address | Section | Bytes | Name | What it does |
|---|---|---|---|---|
| `0x030815C4` | 1 | 84 | `Adc_Prepare` ? | ADC driver state, clock gates, reference voltage, ADC power on |
| `0x0308162C` | 1 | 168 | `Key_Setup` | Clears key state; GPIO2_5 (power key) input no pull; GPIO2_0/2_9 (wheel) inputs + initial levels; SysTimer_Add(g_key_systimer); IRQ 0x23 = Key_TickCallback2; Timer_Run(0) |
| `0x03081730` | 1 | 50 | `Cru_SetDefaultClockGates` ? | No direct callers |
| `0x03081762` | 1 | 22 | `Cru_SetDefaultSoftResets` ? | No direct callers |
| `0x03081778` | 1 | 94 | `Int_InitSystemIrqs` | Nvic_InitPriorities; Nvic_IrqOn 4,5,6,0xf,0x16,0x24,0x34,0; IrqGlobalEnable |
| `0x03081AC2` | 1 | 40 | `SysTick_Init10ms` |  |
| `0x03081BEC` | 1 | 40 | `Font_LoadBaseAddresses` | Header +0x78 (font[0]) / +0x80 (font[1]) |
| `0x03081CC0` | 1 | 200 | `Lcd_DriverInit` | Copies ops to g_lcd_ops; calls ops[1] (PanelInit) |
| `0x03081E50` | 1 | 238 | `Battery_BootCheck` | 18 SARADC samples (first 10 dropped), mV = raw\*5000>>10, level from g_battery_mv_table |
| `0x0308202C` | 1 | 78 | `Nvic_InitPriorities` | AIRCR = 0x05fa0500 (PRIGROUP 5); priorities of exceptions 4..0x38 from the table at 0x03082b84 (SCB SHPR / NVIC_IPR) |
| `0x03081924` | 7 | 626 | `FileSys_GetSpaceKiB` | Switches disk if needed; counts free clusters: FAT16 (u16 = 0), FAT32 (u32 = 0; 0x0ffffff7 bad -> 0), exFAT allocation bitmap; reads through the 64 KiB bss buffer 0x03023b70 |
| `0x03082028` | 8 | 138 | `Fw_WriteSectorsVerified` | Unlocks the firmware area, writes in 16-sector chunks, reads back and compares, locks again |
| `0x0308727A` | 18 | 254 | `ImgThumb_DecodeLoop` ? | Decodes and draws rows, Wdt_Kick, aborts on a key |
| `0x030874AA` | 18 | 224 | `ImgThumb_Read` ? |  |
| `0x0308EB4C` | 33 | 12 | `EqTable_Read` |  |
| `0x0308EDDE` | 33 | 256 | `Pcm_ApplyEffectGain` ? | Per-mode gain on 32-bit samples (e.g. x5 >> 3) |
| `0x0308F7FA` | 34 | 22 | `Buf_IsAllZero` ? |  |
| `0x0308FFBC` | 41 | 648 | `Mp3Fe_Entry` |  |
| `0x0308FFBC` | 42 | 8 | `WmaFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC8` | 42 | 644 | `WmaFe_Entry` |  |
| `0x0308FFBC` | 50 | 8 | `AacFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 50 | 622 | `AacFe_Entry` |  |
| `0x0308FFBC` | 51 | 648 | `WavFe_Entry` |  |
| `0x0308FFBC` | 52 | 8 | `OggFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 52 | 630 | `OggFe_Entry` |  |
| `0x0308FFBC` | 53 | 8 | `FlacFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 53 | 638 | `FlacFe_Entry` |  |
| `0x0308FFBC` | 54 | 8 | `AlacFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 54 | 638 | `AlacFe_Entry` |  |
| `0x0308FFBC` | 55 | 8 | `ApeFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 55 | 702 | `ApeFe_Entry` |  |
| `0x0308FFBC` | 56 | 8 | `DsdiffFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 56 | 648 | `DsdiffFe_Entry` |  |
| `0x0308FFBC` | 57 | 8 | `DsfFe_TransferDone` ? | DMA-complete callback: sets the transfer-done flag |
| `0x0308FFC4` | 57 | 660 | `DsfFe_Entry` |  |
