# استثناءات / Exceptions

سور نُزّلت بمستوى صوت أقل من -19.0 LUFS لأن الذروة الحقيقية (true peak) منعت الوصول إلى الهدف.
Surahs delivered below the -19.0 LUFS target because the true peak cap (-1.0 dBTP) would otherwise be broken. No limiter or compression was used anywhere; the whole surah keeps a single gain.

| سورة | surah | gain | integrated | true peak 128k / 64k | السبب |
| --- | --- | --- | --- | --- | --- |
| 054 القمر | Al-Qamar | +1.3 dB | -20.2 / -20.6 LUFS (128k / 64k) | -1.1 / -1.8 dBTP | ذروة المصدر عند 0.0 dBFS، فبلوغ -19.0 يحتاج +1.2 dB إضافية في 128k، وهو ما يرفع الذروة إلى +0.1 dBTP، فوق السقف. Source peaks at 0.0 dBFS: reaching -19.0 would need a further +1.2 dB (128k), putting true peak at +0.1 dBTP, over the ceiling. |
| 056 الواقعة | Al-Waqi'ah | -1.4 dB | -19.3 / -19.8 LUFS (128k / 64k) | -1.2 / -1.2 dBTP | ذروة المصدر عند 0.0 dBFS، فبلوغ -19.0 يحتاج +0.3 dB في 128k و+0.8 dB في 64k، وهو ما يرفع الذروة إلى -0.9 و-0.4 dBTP، فوق السقف. Source peaks at 0.0 dBFS: reaching -19.0 would need +0.3 dB (128k) and +0.8 dB (64k), putting true peak at -0.9 and -0.4 dBTP, over the ceiling. |
| 057 الحديد | Al-Hadid | ملاحظة بنية المصدر / source structure note | — | — | الجزء 11083940 يبدأ بالاستعاذة والبسملة ثم يعيد الآية 21 من أولها، بينما ينتهي الجزء 11083921 في منتصف الآية 21. لذلك بُني الملف 057021 من الجزء 11083940 بعد البسملة، وأُسقطت الاستعاذة والبسملة. Part 11083940 restarts with isti'adha and basmala and then re-reads ayah 21 from its head, while part 11083921 ends inside ayah 21. File 057021 was therefore built from 11083940 after that basmala, and the mid-surah isti'adha and basmala were removed. |
| 067 الملك | Al-Mulk | +1.4 dB | -19.8 LUFS | -1.1 / -1.2 dBTP | ذروة عالية في المقطع عند 1960.3 ث من الجزء 11083937 (الذروة الأصلية -2.0 dBFS والباقي تحت -3.5). رفع الصوت إلى -19.0 كان سيجعل الذروة -0.2 dBTP. Hot spot at 1960.3 s of part 11083937 (source peak -2.0 dBFS while the rest of the surah stays under -3.5). Reaching -19.0 LUFS would put true peak at -0.2 dBTP. |
| 068 القلم | Al-Qalam | +2.0 dB | -19.4 LUFS | -1.2 / -1.0 dBTP | ترميز 64k يرفع الذروة 0.2 dB فوق 128k، فخُفّض الكسب ليسقط عند -1.0 dBTP. The 64 kbps encode peaks 0.2 dB above the 128 kbps, so the gain was set to land at -1.0 dBTP. |
| 072 الجن | Al-Jinn | — لم يُطبَّق / not applied | -20.6 / -21.0 LUFS (128k / 64k) | -1.2 / -1.1 dBTP | قياس بعد التسليم: بلوغ -19.0 يحتاج +1.6 dB في 128k و+2.0 dB في 64k، وهو ما يرفع الذروة إلى +0.4 و+0.9 dBTP، فوق السقف. لم يُضف كسب ولم يُمس الصوت. Measured after delivery: reaching -19.0 would need +1.6 dB (128k) and +2.0 dB (64k), putting true peak at +0.4 and +0.9 dBTP, over the ceiling. No gain added; audio untouched. |
| 073 المزمل | Al-Muzzammil | — لم يُطبَّق / not applied | -19.2 / -19.6 LUFS (128k / 64k) | -1.1 / -1.1 dBTP | بلوغ -19.0 يحتاج +0.2 dB في 128k و+0.4 dB في 64k، ويرفع الذروة إلى -0.9 و-0.7 dBTP، فوق السقف. لم يُضف كسب ولم يُمس الصوت. Reaching -19.0 would need +0.2 dB (128k) and +0.4 dB (64k), putting true peak at -0.9 and -0.7 dBTP, over the ceiling. No gain added; audio untouched. |

الحصري المرتل، النسخة الرسمية للإذاعة المصرية. Boundaries at the midpoint of natural silence.
