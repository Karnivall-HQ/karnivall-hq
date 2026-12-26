# Fab: WA follow-up script for "Form submitted, never chatted" (W4)
_2026-11-06 08:02 WIB · Fuku draft · NOT sent. Nothing goes out until Alvian approves and the Fab team sends it from the Fab WA number._

**Why:** 7d pixel shows 101 Form events vs 61 Lead events (~40% gap) [data, `2026-11-06_landing_page_audit.md`]. If Lead fires only when WhatsApp opens, the gap = people who left a name + WA number in Fluent Form #10 but never sent the chat. They raised a hand; a same-day reply is the cheapest lead Fab can get (no ad spend). [INFERRED until W4 confirms how Lead fires.]

**Facts used (only those already on the live site/ads):** "Harga Promo Launching" Rp750.000/bulan (the site's own wording; the site never mentions a code, the PEIKIRA ads say "kode FAB750") (⚠️ the WA form page + 1 FAQ line still say Rp800.000 = W2; confirm before sending) · ITC Kuningan Ambasador, Sudirman, Jakarta Selatan · no minimum rental, monthly payment, **can be** no deposit (page: "Bisa tanpa uang deposit/ jaminan"), free pickup · Small 3.8 m³ / Medium 7.6 m³ / Large 15.2 m³ (ad landing page, 11/12 curl; an older read said 4.75/9.5/19). ⚠️ Confirm all with Alvian before use.

## How to run it (for the Fab team)
1. Daily, export Fluent Form #10 entries from WP admin (Fluent Forms → Entries).
2. Match against the WA chat list. Anyone with no chat within 2 h of submitting → send Message 1.
3. No reply after 24 h → Message 2. No reply after 3 days → Message 3, then stop. Never more than 3 messages.
4. Only message people who submitted the form themselves (they gave the number to be contacted). Respect "stop".
5. Log: submitted → messaged → replied → survey → closed. This gives the close rate Fuku still needs.

## Messages (Bahasa Indonesia, casual-polite, short)
Placeholders: `{nama}`, `{kebutuhan}` (from the form's "Kebutuhan" field), `{ruangan}` ("Untuk merapikan ruangan dimana?").

**Message 1 (≤ 2 h after submit)**
> Halo Kak {nama}, ini Fab Self-storage 👋 Tadi Kakak isi form di website kami untuk {kebutuhan}. Mau kami bantu cek ukuran unit yang pas?
> Unit kami di ITC Kuningan Ambasador (Sudirman, Jaksel), lagi harga promo launching Rp750rb/bulan. Bisa tanpa deposit, tanpa minimal sewa, pickup gratis.
> Barangnya kira-kira apa aja, Kak? 😊

**Message 2 (+24 h, no reply)**
> Kak {nama}, biar gampang pilihnya: Small 3,8 m³ (± isi 1 kamar kos), Medium 7,6 m³, Large 15,2 m³. Mau kami kirim foto unitnya dulu?

**Message 3 (+3 days, last one)**
> Kak {nama}, kalau masih butuh tempat simpan barang, harga promo launching Rp750rb/bulan masih berlaku. Mau survei langsung ke gudang Fab di ITC Kuningan Ambasador minggu ini? Balas "survei" nanti kami atur jamnya. Kalau sudah tidak perlu, tidak apa-apa, terima kasih ya Kak 🙏

## Notes
- "± isi 1 kamar kos" is Fuku's sizing analogy [INFERRED], not a site claim. Have the team check it against real units, or drop it.
- **Price wording (2026-11-12 11:01):** Messages 1 and 3 now use the site's own phrase "harga promo launching Rp750rb/bulan" instead of "kode FAB750" (`fab_advertising/reports/2026-11-12_wave1_price_wording_check.md`). Reason: a form-filler arrives from the site, so the WA reply should echo the site. If a lead quotes "FAB750" from an ad, the team just confirms it (same 750 price). Message 3 no longer claims "slot" scarcity, which nothing on the site backs. If **800 is real**, change the number in Messages 1, 3 and Reply A.
- Message 2's "foto unit" ties in with the phone photo shoot (the same real photos double as ad creative).
- Measure: replies ÷ messaged and surveys ÷ messaged for 2 weeks. If reply rate < 10%, rewrite Message 1 (lead with the price, not the question).

## Page check (playbook `ad-copy-page-check.md`, 11/12 18:02, live `/sewa-gudang-self-storage-jakarta/`, HTTP 200)
| Claim in the script | On page | Verdict |
|---|---|---|
| harga promo launching Rp750rb/bulan (M1, M3) | ✔ "Harga Promo Launching: Rp750.000 /bulan" (750 ×9; "Rp 800" ×1 = W2) | ✔ STATED |
| ITC Kuningan Ambasador (Sudirman, Jaksel) (M1) | ✔ ×1: "**akan launching** di ITC Kuningan Ambasador Sudirman, Jakarta Selatan" | ⚠️ see gate below |
| tanpa deposit · tanpa minimal sewa · pickup gratis (M1) | ✔ deposit/jaminan ×2, "tanpa minimal lama sewa" ×8, "Gratis: Pickup barang dari tempat-mu" | ✔ STATED |
| Small 3,8 / Medium 7,6 / Large 15,2 m³ (M2) | ✔ each ×1 | ✔ STATED |
| "± isi 1 kamar kos" (M2) | ✗ 0 ("kos" hits are all "Kosong") | ⚠️ INFERRED, already flagged; team checks or drops |
| survei ke gudang (M3) | ✔ "Cara Sewa: 01 Chat via WhatsApp · 02 Datang survey ke warehouse · 03 Booking unit" | ✔ STATED; M3 mirrors the page's own step 02 |
| "masih berlaku" (M3) | 0 (no end date on the page) | ✔ OK: no deadline is claimed, only "still valid now". Don't add a deadline. |
| "bayarnya cuma Rp750rb bulan ini aja" (Reply A) | "per 1 bulan" ✔; "Harga sudah All-in" ×1 (table row, no detail) | ⚠️ "cuma … aja" implies no other fee; true only if "All-in" holds. Gate: Alvian confirms what All-in covers. |

**Fixed (18:02):** M3 "survei langsung ke Kuningan" → "ke gudang Fab di ITC Kuningan Ambasador" (one named site, same line as the ads).
**New gate (G6), before any message that offers a survey or a move-in:** the page says the site **"akan launching"** (will launch). If units are not open yet, M3's survey offer and "unit gudangmu siap dipakai" (Wave 2 B5) can't be kept. Confirm with Alvian: is ITC Kuningan Ambasador open for survey and move-in now? If not, M3 becomes "Mau kami kabari begitu unit siap disurvei?" and B5's last line drops "siap dipakai".

## Page re-check 11/21 10:01 (playbook step 8: sheet > 3 days old; live `/sewa-gudang-self-storage-jakarta/`, HTTP 200, 271 visible lines)
| Claim in the script | On page 11/21 (visible lines) | Verdict |
|---|---|---|
| harga promo launching Rp750rb/bulan (M1, M3) | 750 ×9, "Promo Launching" ×10; FAQ still "mulai dari Rp 800.000" ×1 (W2 unapplied) | ✔ STATED; 800 gate stays |
| ITC Kuningan Ambasador (Sudirman, Jaksel) (M1, M3) | ITC Kuningan ×1, FAQ: "**akan launching** di ITC Kuningan Ambasador Sudirman, Jakarta Selatan"; "Jakarta Pusat" ×9 (W1 unapplied) | ⚠️ G6 open (open for survey?) |
| tanpa deposit (M1, Reply A) | only "**Bisa** tanpa uang deposit/ jaminan" (comparison table) | ❌→ fixed to "bisa tanpa deposit" |
| tanpa minimal sewa · per bulan (M1) | "tanpa minimal lama sewa" ×6, "per 1 bulan" ×6 | ✔ STATED |
| pickup gratis (M1, Reply A) | "Gratis: Pickup" ×6 + "Bantu Pickup barang dari Apartemen/ Rumah/ Kantor-mu" | ✔ STATED; **no area or Rp cap on page** (150 ×0): the ads' Rp150k pickup cap must not appear in WA until Alvian confirms it |
| Small 3,8 / Medium 7,6 / Large 15,2 m³ (M2) | each ×1 | ✔ STATED |
| "± isi 1 kamar kos" (M2) | 0 (all 6 "kos" hits = "kosong/Kosongkan") | ⚠️ INFERRED, unchanged |
| survei ke gudang (M3) | "Datang survey ke warehouse Fab" ×1 | ✔ STATED (G6 still applies) |
| "cuma Rp750rb … aja" (Reply A) | "Harga sudah All-in" ×1 (table) | ⚠️ All-in gate unchanged |

**Don't claim (page contradicts itself, 11/21):** security setting. Line 68 "Berlokasi di dalam Building … security 1×24 jam" vs line 155 "Satpam **Komplek Ruko** yang aktif 24/7". No message mentions security; if a lead asks, the team answers from the real site, not the page. Access hours: 0× on page, don't promise any.
**If a lead asks "Jakarta Pusat?"** (page says it ×9): "Lokasinya di ITC Kuningan Ambasador, area Sudirman, Jakarta Selatan Kak" (= the page FAQ's own wording, STATED).
**What changed and why:** "tanpa deposit" → "bisa tanpa deposit" in M1 + Reply A: the page only says deposit-free is *possible*; a flat promise could break if the team asks a deposit for some units. Everything else still matches. Script stays **NOT sent**; gates left: 750 vs 800 (W2), open for survey (G6), All-in (Reply A).

## Page re-check 11/27 14:01 (playbook step 8: 11/21 check > 3 days old; live `/sewa-gudang-self-storage-jakarta/`, HTTP 200, 288,285 B, 272 visible lines)
| Claim in the script | On page 11/27 | Verdict vs 11/21 |
|---|---|---|
| harga promo launching Rp750rb/bulan (M1, M3) | 750 ×9, "Promo Launching" ×10; FAQ line 250 still "mulai dari Rp 800.000" | = unchanged; W2 gate stays |
| ITC Kuningan Ambasador (M1, M3) | ×1, line 248 "**akan launching** di ITC Kuningan Ambasador Sudirman, Jakarta Selatan"; "Jakarta Pusat" ×9 | = G6 open |
| bisa tanpa deposit (M1, Reply A) | line 200 "Bisa tanpa uang deposit/ jaminan" (only deposit wording) | = ✔ STATED as "bisa" |
| tanpa minimal sewa · per bulan (M1) | "tanpa minimal (lama) sewa" lines 65/93/131/148/224/245 + "Tidak ada Kontrak Minimal Sewa" | = ✔ STATED |
| pickup gratis (M1, Reply A) | "Gratis: Pickup" lines 81/244 + "Bisa & Gratis" table; 150 ×0 | = ✔; still no Rp150k cap in WA |
| Small 3,8 / Medium 7,6 / Large 15,2 m³ (M2) | each ×1 | = ✔ STATED |
| "± isi 1 kamar kos" (M2) | 0 (all "kos" hits = kosong) | = ⚠️ INFERRED |
| survei ke gudang (M3) | line 206 "Datang survey ke warehouse Fab Self-storage" | = ✔ (G6 applies) |
| "cuma Rp750rb … aja" (Reply A) | line 185 "sudah All-in" ×1 | = ⚠️ All-in gate |

**Security (don't claim, unchanged):** line 139 "di dalam building dengan security 1x24 jam di area Sudirman, Jakarta Pusat" vs line 154 "Satpam Komplek Ruko yang aktif 24/7". Still contradictory; no message mentions security.
**What changed and why:** nothing. Page text identical on every script claim since 11/21, so no copy edit. Script stays **NOT sent** and is paste-ready the moment 3 gates close: 750 vs 800 (W2), Kuningan open for survey (G6), what "All-in" covers (Reply A only). Next re-check due ≥ 11/30 if still unsent.

## Price-line check vs the 11/28 Jaksel price scan (11/28 22:02, `fab_advertising/reports/2026-11-28_jaksel_storage_price_scan.md`)
| Check | In the script | Verdict |
|---|---|---|
| No "termurah / paling murah / hemat" claim | 0 hits in M1–M3, Reply A/B (only "cheapest" = the internal "Why" note, not sent) | ✔ keep it that way: SpaceHub's 388–400k headline beats any "cheapest" claim |
| Leads with all-in / no deposit / free pickup, not price level | M1 = price + "bisa tanpa deposit, tanpa minimal sewa, pickup gratis"; Reply A = pickup + deposit + minimum | ✔ matches the scan's edge (no other source puts free pickup or no-deposit next to the price) |
| "ada yang mulai 400rb" (Reply A) | Echoes the lead's own number; SpaceHub now "from 388k–400k" | ✔ OK: it repeats what the lead says, makes no claim of its own. Don't correct the lead to 388 |
| Lead quotes ~700rb (Tiger-type 3.5 m³ unit) | No reply covers it | → use **Reply B** (size first: Small 3,8 m³), no new reply. Never name the operator, never say "lebih besar" unless the lead gives the other unit's size |
| 750 vs 800 | M1, M3, Reply A use 750 | ⚠️ W2 gate unchanged; the scan makes it stronger (50k gap = 6.7%, same as the gap to Tiger) |

**What changed and why:** no copy edit. Every price line already fits the scan; this table only adds the ~700rb route (→ Reply B). Script stays **NOT sent**; gates unchanged: W2 (750 vs 800), G6 (Kuningan open for survey), All-in (Reply A).

## Objection reply: "Kok lebih mahal dari yang 400rb?" (added 2026-11-10 18:02, draft, NOT sent)
**Context:** SpaceHub (Thamrin, ~10 min away) advertises "From Rp 400k / month" for its smallest unit, but asks a **security deposit**, needs **online self-booking + pay first**, and you **move your stuff yourself** (its own FAQ, `fab_advertising/research/2026-11-10_competitor_angles.md`). Rule: compare **total cost and effort**, never knock the competitor by name, never discount on the spot.
**Gate:** use only after Alvian confirms 750 vs 800, no deposit, free pickup (+ pickup area), and the Small unit size. Unit size of SpaceHub's 400k unit is **unknown**, so the reply does not claim "ours is bigger".

**Reply A (default, short)**
> Betul Kak, ada yang mulai 400rb 🙏 Bedanya di Fab: barang Kakak **kami jemput gratis**, **bisa tanpa deposit**, dan **tanpa minimal sewa**, jadi bayarnya cuma Rp750rb bulan ini aja.
> Jadi Kakak nggak perlu sewa mobil bak, cari tenaga angkut, atau siapkan uang deposit di depan. Tinggal tunjuk barangnya 😊
> Barangnya kira-kira berapa banyak, Kak? Biar kami cek unit yang pas.

**Reply B (if they push on price again)**
> Kami paham Kak 🙏 Supaya adil, coba bandingkan dari ukurannya juga ya: unit Small kami 3,8 m³. Kalau barangnya sedikit, kami bantu cek dulu apakah memang perlu unit itu.
> Mau kami kirim foto unitnya + estimasi jadwal jemput?

**Notes**
- Reply A makes no "total cost is the same" claim: no Jakarta pickup-truck price is checked, and deposits are usually refundable. If a lead asks for a cost comparison, the team should not quote a number.
- Reply B hands the sizing question back instead of discounting: protects the promo-launching 750 price and moves to a photo/pickup step (the same next step as Message 2).
- Measure: tag chats that raise the 400rb objection; if > 20% of chats raise it in 2 weeks, test a price-led reply (and tell Fuku).

## Garage-angle replies (added 2026-12-26 11:01 WIB, cloud · draft, NOT sent)
**Why now:** the Garage ad (`120255146885140572`, creative 2191684781555399, in W52 Proven) carried 5 of the 6 extra sets' leads on 12/23–12/25 at 46.1k *(calc, 5 leads = small count)*. Its leads arrive with promises the script above never makes, and in one place the script **promises more than the ad**. Ad copy re-pulled this run (`ads_get_creatives`, read-only); page re-curled (HTTP 200, 288,352 B).

| Garage ad promise (verbatim) | Page 12/26 | Script above | Gap → fix |
|---|---|---|---|
| "Gratis Pickup 1x hingga 150rb via GoBox/Lalamove (bisa kami bantu pesankan atau reimburse) + dibantu loading tim Fab" | "Gratis: Pickup" ×7; 150 / GoBox / Lalamove 0× | M1 + Reply A: "pickup gratis" / "kami jemput gratis" with **no cap** | ❌ **script overpromises vs the ad.** A Garage lead with a big load (sofa + kulkas, > 150rb by truck) reads M1 as "unlimited free". → Reply G1 states the ad's own terms. M1/Reply A unchanged for site-form leads (page has no cap). |
| "Muat barang besar (tinggi unit 2m — bukan loker): sepeda, perlengkapan hobi, lemari, kulkas, kasur, sofa, puluhan box/kardus" | each size lists its items, e.g. Small "1 kulkas, 1 lemari, 1 sepeda, 1 rak … box-box kontainer/kardus"; all units 2m tall | M2 sizes by m³ + INFERRED "± isi 1 kamar kos" | ⚠️ no item-based sizing → Reply G2 uses the **page's own item lists** (STATED; replaces the kos analogy for this angle). |
| "mobil / mobil box langsung parkir depan pintu gudang (tanpa repot lift barang) + tersedia troli" | depan pintu / lift / troli 0× | 0 | ⚠️ unanswered. W1 ads say "Parkir Mobil Atas P6" → Reply G3 asks the team to confirm both are the same spot before use. |
| "survey langsung setiap hari 09.00–19.00 WIB (termasuk Sabtu & Minggu)" | hours 0×; "Sabtu & Minggu bisa" ×1; "**akan launching**" ×1 | M3 offers survey, no hours (G6 gate) | ⚠️ the ad already promises open-for-survey; the page says not yet → Reply G4 uses the ad's hours; G6 is effectively answered by the team's own ad, but confirm once. |
| "security gedung 1×24 jam" | 1x24 ×7, but page contradicts itself (building vs "Satpam Komplek Ruko") | not mentioned | = keep: echo "security gedung 1×24 jam" only if asked (the ad's own words). |

**Reply G1: "Pickup-nya gratis?" (Garage-ad leads)**
> Iya Kak, gratis pickup 1x sampai Rp150rb pakai GoBox/Lalamove 🙏 Bisa kami bantu pesankan, atau Kakak pesan sendiri lalu kami reimburse, dan tim Fab bantu loading di gudang.
> Kalau barangnya banyak (misal sofa + kulkas + sepeda), kirim foto/list barangnya ya Kak, kami bantu cek perlu mobil apa.

**Reply G2: "Muat nggak barang garasi saya?"**
> Bisa Kak, semua unit tingginya 2m (bukan loker) 😊 Contoh: unit Small 3,8 m³ muat kira-kira 1 kulkas, 1 lemari, 1 sepeda, 1 rak + box-box kardus. Medium 7,6 m³ tambah kasur/sofa, Large 15,2 m³ muat sampai 2 kasur + sofa panjang + piano.
> Barang di garasinya apa aja, Kak? Kami bantu pilihkan unitnya.

**Reply G3: "Loadingnya gimana? Ada lift?"** *(team confirms first: is "depan pintu gudang" = the P6 parking deck in the W1 ads?)*
> Gampang Kak, mobil / mobil box bisa parkir langsung di depan pintu gudang, nggak perlu naik-turun lift barang, dan ada troli 👍

**Reply G4: "Bisa survey kapan?"**
> Bisa setiap hari jam 09.00–19.00 WIB, termasuk Sabtu & Minggu Kak 😊 Mau survey hari apa? Nanti kami kirim share-location gudang Fab di ITC Kuningan Ambasador, Sudirman.

**Rules for these replies:** use them only for chats that mention garasi/carport or the Garage ad (the team can tag "W52-Garage"); never add "termurah"; don't quote Medium/Large prices (1,3jt / 2,5jt come from the SizeGuide ad, not the page). Gates: G3 (loading spot), and once: the 150rb cap + survey hours are the team's own ad copy, so the team only confirms they still hold. No new ask: this ships with the script whenever the team adopts it.
