# Speed MIDI Editor audit fixtures

These small synthetic Format 1 files reproduce historical editor issues. The
table records the expected document import result on main at 770985d.
Use copies for manual edits. The three rejection cases intentionally exceed
the editor's supported tick range.

| File | Import | What to check |
| --- | --- | --- |
| conductor_sysex.mid | Accept | The conductor packet and note start at tick 2043. Insert one 4/4 measure at tick 1920 and verify both move to 3963 after export. |
| offgrid_marker.mid | Accept | Find OFF_GRID_MARKER at tick 123, between grid lines. |
| cue-before.mid | Accept | Insert a measure before the cue and check that it moves with the note. |
| cue-after.mid | Accept | Historical faulty output. The note moved to 3840 while the cue stayed at 1920. |
| write0.mid | Accept | Shared starting document for the high-resolution boundary tests. |
| write1.mid | Reject | Historical out-of-range write result. |
| extend1.mid | Reject | Historical out-of-range extension result. |
| quantize1.mid | Accept | In-range document before the failing quantization. |
| quantize2.mid | Reject | Historical out-of-range quantization result. |

The November 15 audit captured identical snapshots during Undo and Redo.
Each group below shares the same bytes (all names use the .mid extension).

- write0, write2, extend0, extend2, quantize0
- write1, write3
- extend1, extend3
- quantize1, quantize3
- quantize2, quantize4

See the [audit notes](../../../docs/AUDIT_2026-11-15_HU.md) and
[editor regressions](../../editor_regression.cpp) for the corresponding operations.
