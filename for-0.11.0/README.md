# Ten KhianKrub changes for KrubOffice 0.11.0 / การแก้ 10 เรื่องของเขียนครับ บน KrubOffice 0.11.0

Patches against `kruboffice-desktop` `main` at commit `879ccd7` (KrubOffice 0.11.0, KhianKrub 0.24.0).
They are the changes we made in our own fork that `main` does not have yet, cut again from plain
`main` (not from our fork), so each one only touches what it needs. They touch `sources/khiankrub`
only. Code is under the project's own licence (MIT OR Apache-2.0). No new image or font files: the
new icons are drawn in code. The one data file is `emoji_data.tsv` (Unicode's `emoji-test.txt`,
Unicode License v3, row added to `ATTRIBUTION.md` in patch 0005).

แพตช์ทำบน `main` ของ `kruboffice-desktop` ที่ commit `879ccd7` (KrubOffice 0.11.0 / KhianKrub 0.24.0)
เป็นของที่เราทำใน fork ของเราและ `main` ยังไม่มี ตัดใหม่จาก `main` ล้วนๆ (ไม่ใช่จาก fork) จึงแตะเฉพาะที่จำเป็น
แตะเฉพาะ `sources/khiankrub` ไม่มีไฟล์ภาพหรือฟอนต์ใหม่ (ไอคอนวาดด้วยโค้ด) มีไฟล์ข้อมูลไฟล์เดียวคือ
`emoji_data.tsv` (จาก `emoji-test.txt` ของ Unicode, Unicode License v3, เพิ่มแถวใน `ATTRIBUTION.md` แล้วในแพตช์ 0005)

## How to apply / วิธีใส่

```sh
git checkout -b try-features 879ccd7            # or your current main
git am -3 for-0.11.0/0*.patch                   # all ten, in order
cargo test -p wordcraft-ui-egui --lib           # in sources/khiankrub
```

All ten apply in this order with no conflict on `879ccd7` and give one commit each (author
`KhianKrub Plus`). **`0006` and `0007` need `0005` first** (it creates `custom_icons.rs`). Other subsets
were not tried: if one fails to apply, `git am -3` and the hunks it names (usually `i18n/th.tsv` or
`lib.rs`, where several patches add lines) show where.
ทั้งสิบไฟล์ใส่ตามลำดับได้โดยไม่ชนบน `879ccd7` ได้ 1 commit ต่อไฟล์ **`0006` และ `0007` ต้องใส่ `0005` ก่อน**
(เพราะ `0005` สร้าง `custom_icons.rs`) การใส่เป็นบางชุดยังไม่ได้ลอง ถ้าชนให้ดูจุดที่ `git am -3` บอก (มักเป็น `th.tsv`, `lib.rs`)

## The patches / รายการแพตช์

### 0001 Mint green interface theme / ธีมสีเขียวมิ้น
A fourth theme next to Light, Dark and System: a lime-mint band (`#B9FF66`) with near-black ink
(`#191A23`). The band is light, so what the interface paints by hand (File sidebar, the band's Thai
motif, the About / Check for Updates / Commands rows) asks `mint_theme::nav_wash` / `motif_base` for ink
instead of white. The "Top band colour" choice is greyed out under it. New `mint_theme.rs` (with tests);
small hooks in `theme.rs`, `backstage.rs`, `band_motifs.rs`, `options.rs`, `lib.rs`, `th.tsv`.
ธีมที่ 4 ต่อจาก สว่าง/มืด/ตามระบบ แถบบนเขียวมิ้น ตัวอักษรเกือบดำ ส่วนที่วาดเองบนแถบ (แถบข้าง File ลายไทย
แถวเกี่ยวกับ/ตรวจอัปเดต/คำสั่ง) ใช้สีจาก `nav_wash`/`motif_base` แทนสีขาว และช่อง "สีแถบบน" ถูกปิดเมื่อใช้ธีมนี้

### 0002 Pictures stay sharp when zoomed out / รูปไม่เบลอเมื่อย่อหน้าจอ
A picture with small text was sharp zoomed in and fuzzy zoomed out: it was drawn from the full-size
bitmap with a bilinear sampler and no mip chain. Now a picture drawn at less than half of its pixel
size is drawn from a copy halved (2×2 mean, premultiplied) as many times as needed (up to 12
levels), each made once and kept in the existing picture cache. At normal size the path is the same
as before; the page background picture and bitmaps inside metafiles are untouched. Tests in
`render/src/tests_downscale.rs` (thin lines shown small come out an even grey; nothing changes at
own size; the level chosen; odd sizes; a cropped picture keeps its crop).
รูปที่มีตัวหนังสือเล็กชัดตอนขยายแต่เบลอตอนย่อ เพราะวาดจากบิตแมปเต็มขนาดโดยไม่มี mip ตอนนี้ถ้าวาดเล็กกว่าครึ่งของขนาดจริง
จะวาดจากสำเนาที่ย่อครึ่งซ้ำๆ (สูงสุด 12 ระดับ) เก็บใน cache เดิม ขนาดปกติทำงานเหมือนเดิม

### 0003 Underline › Underline Color / สีเส้นใต้
Home › Font › Underline › Underline Color: Automatic or a colour from the palette, as the Font dialog
already allows. New command `format.underlineColor` (`{"color": "RRGGBB" | "auto"}`, undoable), test in
the engine tests.
เมนู Underline มี Underline Color: อัตโนมัติ หรือเลือกสีจากจานสี (กล่องโต้ตอบ Font ทำได้อยู่แล้ว) คำสั่งใหม่ `format.underlineColor`

### 0004 Clicking no longer scrolls the view / คลิกแล้วหน้าจอไม่เลื่อนเอง
Bug: clicking text (or selecting an object) near the top or bottom edge of the window scrolled the view
without the pointer moving. A click runs `caret.set`, which asked the canvas to follow the caret with a
60 px margin. Now after a click only a caret that is really off screen scrolls into view, and selecting
an object by click no longer follows the object's anchor. Files: `canvas.rs`, `objects.rs`.
**No regression test** (the headless harness did not reproduce the edge case); it was checked by hand in
the running window of our fork only.
บั๊ก: คลิกข้อความหรือเลือกวัตถุใกล้ขอบบน/ล่างของหน้าต่างแล้วหน้าจอเลื่อนเองทั้งที่เมาส์ไม่ขยับ ตอนนี้เลื่อนเฉพาะเมื่อ caret อยู่นอกจอจริง
**ไม่มีเทสต์** (เครื่องทดสอบแบบไม่มีหน้าต่างจำลองกรณีนี้ไม่ได้) ลองด้วยมือเฉพาะในโปรแกรมของ fork เรา

### 0005 Insert › Emoji / แทรกอิโมจิ (สี)
Insert › Symbols › Emoji opens a picker: a search box, the emoji used last, a tab per group, the grid.
egui draws text in one colour, so each emoji is shaped in the colour emoji font and painted by the
document renderer (COLR, sbix, CBDT) into a small texture, only for the rows on screen. The list is
Unicode's `emoji-test.txt` (fully-qualified, no skin tones) without the emoji the installed font cannot
draw (flags on Windows come out as two letters). New command `insert.emoji` (tested): types it in the first
colour-emoji family installed, so text-by-default emoji (the heart) come out in colour. Also `fonts`
(`COLOR_EMOJI_FAMILIES`, tried first for emoji code points), `widgets::menu_button_with` (a menu that
stays open while its tabs and search box are used) and the new `custom_icons.rs` (icons drawn in code).
ปุ่ม Insert › Symbols › Emoji เปิดป๊อปอัปค้นหา + แท็บหมวด + ตารางอิโมจิ วาดเป็นสีด้วยตัววาดเอกสาร (egui วาดตัวอักษรได้สีเดียว)
รายการมาจาก `emoji-test.txt` ของ Unicode ตัดอันที่ฟอนต์ในเครื่องวาดไม่ได้ (ธงบน Windows ออกมาเป็นสองตัวอักษร)

### 0006 View › Spacing Guides / ไกด์ระยะห่างย่อหน้าและบรรทัด (needs 0005)
View › Show › Spacing Guides draws over the pages how far apart things are, measured from where the lines
were laid out (so it is what is on the page whatever made it): gaps between paragraphs (amber bands with
their size), the baseline-to-baseline distance (blue bracket), the room above and below a line (pale blue),
a colour key, and the line spacing multiple / font / size on each paragraph. Off at every start (not saved).
Command `ui.spacingGuides`. New `spacing_guides.rs` (with tests), one paint call in the canvas.
ปุ่ม มุมมอง › แสดง › Spacing Guides วาดบนหน้ากระดาษให้เห็นว่าย่อหน้า/บรรทัดห่างกันเท่าไร วัดจากผลจัดหน้าจริง ปิดทุกครั้งที่เปิดโปรแกรม

### 0007 Picture pane menu icons / ไอคอนในเมนูแผงรูป (needs 0005)
The Corrections, Color, Transparency and Group menus of the Picture pane show an icon on each choice, like
the Wrap Text, Rotate, Styles and Border menus. Original artwork drawn in code on the 24-unit grid. New
`picture_icons.rs` (with tests), reached from `custom_icons.rs` for names starting with `pt_`.
เมนู Corrections, Color, Transparency, Group ในแผงรูปมีไอคอนหน้าตัวเลือกเหมือนเมนูอื่น วาดเองด้วยโค้ด

### 0008 Paste Options / ตัวเลือกการวาง
- After a paste, a small `(Ctrl)` button shows under the end of what was pasted, with: Keep Source
  Formatting, Merge Formatting, Picture, Keep Text Only (K, M, U, T) and Set Default Paste. Choosing one
  undoes the paste and pastes the same clipboard again that way. It goes away when anything else happens.
- A paste of only pictures (a browser's Copy Image: a picture and an `<img>` tag) pastes the picture; the HTML
  stays on offer through Keep Source Formatting.
- File › Options › Advanced › "Cut, copy and paste": how a plain Paste pastes a copy from this program and one
  from another program (source, merge or text).
- The right-click menu's Paste Options row is the same row, now with Picture.
New `paste_options.rs` (tests included); hooks in `WordApp::run`, the canvas, `system_clipboard.rs` and the
Options page. A copy counts as "from this program" when the system clipboard still holds the text of the
session's own copy. `ui_shot` accepts a `clipboard` on its first line to fake the system clipboard.
หลังวางมีปุ่ม `(Ctrl)` เลือกวิธีวาง (คงรูปแบบต้นฉบับ/ผสาน/รูปภาพ/ข้อความล้วน/ตั้งค่าเริ่มต้น) การวางเฉพาะรูป (Copy Image
จากเบราว์เซอร์) จะวางเป็นรูป ตั้งค่าเริ่มต้นได้ใน File › Options › Advanced

### 0009 File › Print › Pages per sheet / พิมพ์หลายหน้าต่อแผ่น
A "Pages per sheet" choice on the Print page (1, 2, 4, 6, 9 or 16): pages are shrunk onto each sheet in a
grid (2 side by side, 4 as 2×2, 6 as 3×2, 9 as 3×3, 16 as 4×4), keeping each page's shape, in the PDF that is
printed or saved. Booklet printing is unchanged (it takes precedence). `PdfOptions.pages_per_sheet` and the
grid in `pdf` (with tests); `pagesPerSheet` param of `ui.print` / `file.printPdf` (clamped to 16).
หน้า Print เลือก "Pages per sheet" 1/2/4/6/9/16 ย่อหน้าเรียงเป็นตารางบนแผ่นเดียวในไฟล์ PDF ที่พิมพ์หรือบันทึก

### 0010 Header picture: a blank header paragraph no longer blocks a click / คลิกรูปหัวกระดาษที่อยู่หลังบรรทัดว่าง
Bug: while editing the header, a Behind Text picture (an emblem) could not be selected by clicking where a
blank header paragraph lay over it: the paragraph holds only the picture's anchor, but its line band was
treated as text. Now a header/footer paragraph with no text, space or tab in any line is not "text" for this
test (`layout/src/hit.rs`, `hf_text_at`). Test `a_behind_text_picture_over_an_empty_header_line_is_picked`
fails without the change and passes with it.
บั๊ก: ตอนแก้หัวกระดาษ คลิกรูป Behind Text (เช่นตราครุฑ) ตรงที่ทับบรรทัดหัวกระดาษที่ว่างไม่ได้ เพราะนับแถบบรรทัดว่างเป็นข้อความ

## Checked / ผลตรวจ

- All ten applied in order with `git am -3` on a clean checkout of `879ccd7` and give the same tree as our
  working branch. `cargo check --workspace --tests` passes on that base. Tests run on that base (not the whole
  workspace): `wordcraft-layout` all 382 pass (with 0010's new test; it fails without the fix), `wordcraft-pdf`
  45, `wordcraft-render` the 5 new downscale tests, `wordcraft-engine` the new underline-colour, emoji and
  print tests (1 + 1 + 6), and in `wordcraft-ui-egui --lib` the 49 tests whose names match `mint_theme`,
  `spacing_guides`, `emoji`, `picture_icons`, `paste_options`, `print_page`, `system_clipboard`: all pass.
  The whole-workspace test run (`cargo test --workspace`; app 54, engine 853, ui-egui 745 passed) was done in
  our fork with these changes on top of 0.11.0, not on the plain base. Not run: `cargo clippy`, `cargo xtask ci`.
  ใส่ทั้งสิบไฟล์ตามลำดับด้วย `git am -3` บน `879ccd7` ที่สะอาด ได้ต้นไม้เดียวกับ branch งานของเรา `cargo check --workspace --tests`
  ผ่าน; เทสต์บนฐานนั้น (ไม่ใช่ทั้ง workspace): layout ผ่านหมด 382 (รวมเทสต์ใหม่ของ 0010 ซึ่งล้มถ้าไม่มีการแก้), pdf 45, render
  เทสต์ย่อภาพใหม่ 5, engine เทสต์ใหม่ (underline color, emoji, print) และ ui-egui 49 ตัวที่ชื่อตรงกับฟีเจอร์ในชุด ผ่านหมด
  เทสต์ทั้ง workspace (app 54 / engine 853 / ui-egui 745 ผ่าน) ทำใน fork ของเราที่มีการแก้เหล่านี้บน 0.11.0 ไม่ใช่บนฐานล้วน
  **ยังไม่ได้รัน** `cargo clippy` และ `cargo xtask ci`
- **Not checked / ยังไม่ได้ตรวจ:** the series was **not launched as a running app on plain 0.11.0** (the UI
  patches were developed and checked in our fork); Paste Options with a real system clipboard and the Mint theme on
  every page; macOS and Linux were not built; the emoji picker was only seen with Windows' colour emoji font;
  0004 and 0010 were not tried by hand on this exact base (0004 has no test; 0010 has one).
  ยังไม่ได้เปิดโปรแกรมที่ build จาก 0.11.0 ล้วนๆ ดูด้วยตา (พัฒนาและตรวจใน fork ของเราเท่านั้น) ยังไม่ได้ลอง Paste Options กับคลิปบอร์ดจริงของระบบ,
  macOS/Linux ยังไม่ได้ build, อิโมจิดูเฉพาะฟอนต์อิโมจิสีของ Windows

## Not in this set / ที่ไม่ได้อยู่ในชุดนี้

Things our fork has that are **not** here, and why / สิ่งที่ fork เรามีแต่ไม่ได้ใส่ไว้ และเหตุผล:
- **KhianKrub Plus** branding, installer, separate settings folder, Default-apps registration: ours only.
- **The icon-row layout of the Print page** (printer search/status, page range, sides, collate, orientation,
  paper, margins as rows with pictures): the maintainer redesigned that page in 0.9.0; ours is a different
  layout on top of it, so only the one new choice (0009) is cut out. Ask if you want the rest.
- **Finer arrow-key nudge** of pictures (1 pt per arrow, ¼ pt with Ctrl/Alt, 6 pt with Shift; `main` uses
  6 pt / 1 pt): a preference, not a bug.
- **Sarabun as the interface font, UI text weight, split-button shape**: taste/branding, and the font file
  would go to `craft-fonts`.
- **Thai wording of engine error messages on the status bar**: those messages are not in `main`'s catalogue.
- **Splash card at start-up**: `main` now has its own Start Center.
- **Ports of WordCraft fixes** (clipboard picture + CF_HTML, table / text-box copy and paste, etc.): they come
  from WordCraft itself (`tools/wordcraft-sync`), so they are not ours to hand over.
- The earlier three patches for 0.5.0 (underline samples, Character Spacing, object distances) are already in
  `main` (taken in 0.6.1), so they are not repeated here; they stay at the top level of this repo for history.
