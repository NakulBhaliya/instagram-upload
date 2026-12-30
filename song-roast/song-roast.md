# Song roast (experiment): "Love song ki bezzati"
Dec 30 2026. Hindi, 29.9 s, 1080x1920, 30 fps, -14 LUFS. Drawn and synthesized in code, no paid credits, no real song. Captions in Roman Hinglish (easier to read fast on a phone than Devanagari; no Devanagari on screen).

## Script
| who | line | meaning |
|---|---|---|
| Song 1 | Tere liye aasmaan le aaunga | I'll bring you the sky |
| Roast 1 | Aasmaan? Bhai, mummy ne subah dhaniya bola tha. Pehle wo le aa! | The sky? Bro, mum asked for coriander this morning. Bring that first! |
| Song 2 | Teri aankhon mein main doob jaunga | I'll drown in your eyes |
| Roast 2 | Aankh hai uski, swimming pool nahi! Tujhe tairna bhi nahi aata! | It's her eye, not a swimming pool! You can't even swim! |
| Song 3 | Raat bhar main teri yaad mein jaagunga | I'll stay awake all night thinking of you |
| Roast 3 | Itna exam ke liye jaagta, toh teen back nahi lagti! | Stay up like that for exams and you wouldn't have three backlogs! |
| Song 4 | Umar bhar tera saath nibhaunga | I'll stay by your side for life |
| Roast 4 | Umar bhar? Tera recharge kal khatam ho raha hai! | For life? Your phone recharge runs out tomorrow! |
| Mummy (phone) | Dhaniya kahan hai?! | Where is the coriander?! |
| Song 5 | Mummy, main dhaniya le aaunga (same tune as song 1) | Mummy, I'll bring the coriander |
| Tag | Ab aaya na line pe! | Now he's back in line! (pun on song line) |

## Caption
Aasmaan baad mein, pehle dhaniya le aa. Agla gaana kaunsa roast karein? Comment karo.

#songroast #hindicomedy #desimemes #lovesong #reelsindia

## How it was made
- Song: own tune (C minor, 116 BPM). The singing is the Hindi Kokoro voice hm_psi re-pitched note by note with the WORLD vocoder (vo/sing.py). Roaster: hm_omega. Mummy: hf_beta.
- Word times: matched to the audio twice (vo/speak.py, vo/chk.py) and corrected in vo/build.py.
- Rebuild: vo/sing.py + vo/speak.py > vo/build.py > node song.js > node engine/render.js video > mux. Project: song-roast-project.tgz.
