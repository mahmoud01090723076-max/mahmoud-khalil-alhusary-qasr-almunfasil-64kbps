# استثناءات / Exceptions

سور نُزّلت بمستوى صوت أقل من -19.0 LUFS لأن الذروة الحقيقية (true peak) منعت الوصول إلى الهدف.
Surahs delivered below the -19.0 LUFS target because the true peak cap (-1.0 dBTP) would otherwise be broken. No limiter or compression was used anywhere; the whole surah keeps a single gain.

| سورة | surah | gain | integrated | true peak 128k / 64k | السبب |
| --- | --- | --- | --- | --- | --- |
| 067 الملك | Al-Mulk | +1.4 dB | -19.8 LUFS | -1.1 / -1.2 dBTP | ذروة عالية في المقطع عند 1960.3 ث من الجزء 11083937 (الذروة الأصلية -2.0 dBFS والباقي تحت -3.5). رفع الصوت إلى -19.0 كان سيجعل الذروة -0.2 dBTP. Hot spot at 1960.3 s of part 11083937 (source peak -2.0 dBFS while the rest of the surah stays under -3.5). Reaching -19.0 LUFS would put true peak at -0.2 dBTP. |
| 068 القلم | Al-Qalam | +2.0 dB | -19.4 LUFS | -1.2 / -1.0 dBTP | ترميز 64k يرفع الذروة 0.2 dB فوق 128k، فخُفّض الكسب ليسقط عند -1.0 dBTP. The 64 kbps encode peaks 0.2 dB above the 128 kbps, so the gain was set to land at -1.0 dBTP. |

الحصري المرتل، النسخة الرسمية للإذاعة المصرية. Boundaries at the midpoint of natural silence.
