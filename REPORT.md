# Husary 030-040 audit

Repos: husary-radio-official-murattal-128kbps-ayat (measured) and mahmoud-khalil-alhusary-qasr-almunfasil-64kbps (same 820 files for the block).
Head audited: pulled 2026-12-04 05:44 EET. Audit closed 2026-12-05.

## Results

| surah | files | integrated LUFS (part = surah) | true peak | shortest file | speech-gate flags |
|---|---|---|---|---|---|
| 030 | 61 | -19.2 | -2.5 | 3.11 s | 0 |
| 031 | 35 | -19.1 | -4.2 | 3.9 s | 0 |
| 032 | 31 | -19.0 | -2.2 | 3.9 s | 0 |
| 033 | 74 | -18.9 | -2.3 | 3.7 s | 0 |
| 034 | 55 | -19.0 | -2.5 | 4.0 s | 0 |
| 035 | 46 | -19.0 | -2.3 | 3.9 s | 0 |
| 036 | 84 | -19.0 | -3.8 | 4.0 s | 0 |
| 037 | 183 | -19.0 | -2.6 | 3.4 s | 0 |
| 038 | 89 | -19.0 | -4.1 | 3.4 s | 0 |
| 039 | 76 | -19.0 | -2.7 | 3.5 s | 0 |
| 040 | 86 | -19.0 | -2.2 | 3.6 s | 0 |

- Level: all eleven inside +/-0.5 of -19.0. No level flag.
- Duration: no file under 1.2 s anywhere in the 820.
- Speech-fraction gate (-30 dB / 0.12 s): 0 of 820 flagged. Lowest speech seconds 2.11 (030002), lowest speech fraction 0.58 (033000).
- Endpoint silence, first and last file of each surah: head 0.00-1.29 s, tail 0.00-1.03 s. Nothing exceeds the 1.5 s / 2.0 s ceilings, so no endpoint trim applies to this block.
- Word count against ayah text: 030-038 done (641 files). No truncated ayah, no mid-ayah waqf split. 039 and 040 not word-counted.

## Flags and their closure

- 033035 (Al-Ahzab 35): reported 2026-12-04 as a boundary not at the pause midpoint, with a re-cut coordinate taken from cdn.mp3quran.net master 033.mp3 (midpoint 878.23 s). On closure this flag did not hold. The mp3quran r1 file is a different broadcast of the surah (envelope correlation against the repo files only 0.38-0.45), so its pause map does not transfer. Verified against the true master (api.misrquran.gov.eg murattal parts 11083917 and 11083920, correlation 0.98-1.00): 033035 ends at 2452.28 s of part 11083917, inside the pause 2452.05-2452.85 and 0.17 s from its midpoint 2452.45; 033036 starts at 7.53 s of part 11083920, exactly the midpoint of the pause 7.15-7.90 after that part's isti'adha and basmala. The seam is a part boundary and both sides sit at their pause midpoints, matching the repo's construction rule. No change made; the files stand.
- ASR-gap files (returned no transcript while carrying speech-level audio), all verified by measurement - duration against the ayah's word count at the surah's own rate, both edges in real pauses, cut position against the true master map: 030027, 031034, 032004, 033033, 034012, 034015, 034031, 034033 (first run), and 037059, 037110, 037126, 038051 (closed 2026-12-05 against parts 11083919 and 11083899, correlation 1.000, edges sharing the neighbours' pauses).

## Method notes

1. Cumulative-offset drift. Locating a file's cut in the master by summing file durations drifts, because every file carries its own head and tail pads: up to 13.8 s by file 33 of Al-Ahzab. The reliable join is envelope correlation against the true master, plus the file's own edge RMS.
2. Two different "radio" masters circulate. cdn.mp3quran.net/audio/mahmoud-husary/r1/NNN.mp3 and api.misrquran.gov.eg murattal parts are different broadcasts for at least surah 033 (correlation below 0.5). Cut coordinates never transfer between them. The repo's source of truth is misrquran.
3. Surah-average speech rate over-predicts speed for long ayat. Use it only as a coarse screen, never as a defect.
4. ASR behaviour on this service: empty transcripts on files with full speech, output script chosen at random, word loops, and occasional hallucination. A null or odd transcript is not evidence about the file; verify by measurement.
