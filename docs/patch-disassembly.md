# ATA8/TRIM patch disassembly

The [experimental patch](experimental-ata8-trim.md) changes the operand at
code address `0xBB54` (image offset `0x7F54`) from `FE` to `FF`. The listings
show 8051 code addresses, instruction bytes, and assembly.

## Original

```text
BB4F: 90 3C A1       MOV DPTR,#0x3CA1
BB52: E0             MOVX A,@DPTR
BB53: 54 FE          ANL A,#0xFE
BB55: 60 14          JZ 0xBB6B
BB57: 90 3D 52       MOV DPTR,#0x3D52
BB5A: E0             MOVX A,@DPTR
BB5B: 30 E0 04       JNB ACC.0,0xBB62
BB5E: 7F 01          MOV R7,#0x01
BB60: 80 02          SJMP 0xBB64
BB62: 7F 00          MOV R7,#0x00
BB64: 90 46 47       MOV DPTR,#0x4647

```

## Patched

```text
BB4F: 90 3C A1       MOV DPTR,#0x3CA1
BB52: E0             MOVX A,@DPTR
BB53: 54 FF          ANL A,#0xFF
BB55: 60 14          JZ 0xBB6B
BB57: 90 3D 52       MOV DPTR,#0x3D52
BB5A: E0             MOVX A,@DPTR
BB5B: 30 E0 04       JNB ACC.0,0xBB62
BB5E: 7F 01          MOV R7,#0x01
BB60: 80 02          SJMP 0xBB64
BB62: 7F 00          MOV R7,#0x00
BB64: 90 46 47       MOV DPTR,#0x4647
```
