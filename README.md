# CPM Speed & Grip Finder

A scan-only VansonMod Pro 4.5.5 script package for investigating candidate values in a private/offline Car Parking Multiplayer test session.

## Files
- `CPM-Speed-Grip-Candidate-Finder.vmsc` — package using the script metadata fields identified in the VansonMod Pro 4.5.5 app binary.
- The embedded script uses `vm.searchFuzzy()`, `vm.refine()`, `vm.getResultsCount()`, `vm.getResults()`, `vm.clear()`, and `vm.log()`.

## Important limitations
- This is a candidate finder, not a verified speed/grip offset database.
- `TASK` is only a label; the script cannot automatically determine which candidate controls speed or tire grip.
- `F32` is an initial search type, not a confirmed type for every game value.
- The script only searches and reports. It does not write or lock memory.
- Use only in a private/offline session and only where you have authorization.

## Initial use
1. Import the `.vmsc` file in VansonMod Pro 4.5.5.
2. Set `ACTION = "START"` and run.
3. Change the value under investigation in your private/offline test session.
4. Set `ACTION = "REFINE"` and run again.
5. Use `COUNT` and `SHOW` to inspect the remaining candidates.
