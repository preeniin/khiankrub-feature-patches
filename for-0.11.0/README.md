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
Test `clicking_text_near_the_window_edge_does_not_scroll_the_view` (egui_kittest) clicks 6 px above the bottom
edge of the view: without the change the view scrolls by about 58 px, with it by 0. Selecting an object by
click (the `objects.rs` part) has no test.
บั๊ก: คลิกข้อความหรือเลือกวัตถุใกล้ขอบบน/ล่างของหน้าต่างแล้วหน้าจอเลื่อนเองทั้งที่เมาส์ไม่ขยับ ตอนนี้เลื่อนเฉพาะเมื่อ caret อยู่นอกจอจริง
มีเทสต์ `clicking_text_near_the_window_edge_does_not_scroll_the_view`: ถ้าไม่มีการแก้ หน้าจอเลื่อนเอง ~58 px ถ้ามีการแก้เลื่อน 0
(ส่วนเลือกวัตถุด้วยการคลิกใน `objects.rs` ยังไม่มีเทสต์)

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
**Known rough edge:** in tables and in tightly spaced lists the size labels on the left can overlap each other
(seen in a screenshot of the sample document); the labels are not spread apart there.
ปุ่ม มุมมอง › แสดง › Spacing Guides วาดบนหน้ากระดาษให้เห็นว่าย่อหน้า/บรรทัดห่างกันเท่าไร วัดจากผลจัดหน้าจริง ปิดทุกครั้งที่เปิดโปรแกรม
**ข้อบกพร่องที่รู้อยู่:** ในตารางและรายการที่บรรทัดชิดกัน ป้ายตัวเลขด้านซ้ายซ้อนทับกันได้ (เห็นในภาพเอกสารตัวอย่าง) ยังไม่ได้จัดให้ห่างกัน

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
session's own copy; the two texts are compared with CRLF read as LF, because Windows returns a copy's text with
CRLF line ends (test `a_clipboard_with_crlf_line_ends_is_still_our_own_copy`; the first upload of this folder
lacked that and a copy with line breaks was taken for another program's on Windows). `ui_shot` accepts a
`clipboard` on its first line to fake the system clipboard.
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

All of this was run on plain `879ccd7` with the ten patches applied (a clean `git am -3`, same tree as our
working branch), on Windows 11, Rust 1.99.
ทั้งหมดรันบน `879ccd7` ล้วนๆ ที่ใส่ 10 แพตช์ (`git am -3` สะอาด ต้นไม้เดียวกับ branch งานของเรา) บน Windows 11, Rust 1.99

**Project gates (`cargo xtask ci` run step by step) / ด่านตรวจของโปรเจกต์**
- `cargo fmt --all -- --check`: passes, and every single patch is formatted on its own. (Plain `main` passes it too.)
- `cargo clippy --workspace --all-targets -- -D warnings`: the patches add **no** clippy error (9 found in a first
  pass were fixed). It still fails on errors that are already in plain `main` and are not ours: unused imports in
  `xtask/src/stats.rs`, an unused function `names` in `crates/mcp/tests/automation_roots.rs`, and a redundant
  borrow in `crates/ui-egui/src/print_page.rs`; with those three silenced, the rest is clean.
- `cargo xtask assets` (all 140 asset files attributed), `cargo xtask layers` (no layering violation) and
  `cargo xtask wasm` (all 19 wasm-safe crates, `wordcraft-ui-egui` included): pass.
- `cargo test --workspace --no-fail-fast`: 3555 passed, 5 failed. The same 5 fail on plain `main` on this
  machine (checked there): `hunspell::tests::reads_are_bounded_and_regular_files_only` (Windows error text) and
  four `ui-egui` font tests (`the_most_seen_parts_are_in_thai`, `thai_heading_text_has_glyphs`,
  `interface_symbols_have_glyphs`, `big_button_label_lines_fit_their_slot`; the cause was not investigated).
  So the patches add no failure.
- New tests fail without their change and pass with it: 0004 (view scrolled ~58 px without the change, 0 with
  it), 0008 (an own copy with CRLF text), 0010. The other patches carry tests for what they add (see each entry).

**Other platforms / แพลตฟอร์มอื่น**
- `cargo check` (type-check only: not linked, not run) of `wordcraft-ui-egui` and, with `--tests`, of
  `wordcraft-ui-egui`, `-layout`, `-engine`, `-pdf`, `-render` and `-fonts`, for `x86_64-unknown-linux-gnu` and
  `aarch64-apple-darwin`: pass. Nothing was built into an app, linked or run on Linux or macOS.

**Looked at in the app / ดูในโปรแกรมจริง**
- Built `wordcraft` from plain `main` + the series and looked at headless screenshots (`ui_shot`) of: the Mint theme
  (band, tabs, ink), the Insert › Emoji picker (colour emoji, search box, group tabs), Spacing Guides, the File ›
  Print page with its "Pages per sheet" row inside the maintainer's layout, the Picture pane (its menus were not
  opened, so the new menu icons themselves were only tested, not seen), and the Paste Options button after pasting rich text and after an image-only paste.
- Ran that app for real and pasted from the **real Windows clipboard** (set by a script as a browser would:
  bitmap + CF_HTML `<img>`, and CF_HTML bold text + plain text): the image-only copy pasted as a picture, the
  rich text pasted with its bold, the `(Ctrl)` button opened the Paste Options menu (Picture greyed when the
  clipboard has no picture), and Keep Text Only undid the paste and pasted plain text once.
- The Ctrl+V key was sent through the control channel (a synthetic key event, not the real keyboard): it pasted
  **twice**, on plain `main` as well as with the series, so that is not from these patches (the ribbon Paste
  button pastes once). Real keyboard Ctrl+V was not tried.

**Not checked / ยังไม่ได้ตรวจ**
- Real keyboard Ctrl+V (see above); Paste Options with Excel tables, LINE or Chrome images (only a script-made clipboard).
- The Corrections / Color / Transparency / Group menus of the Picture pane opened with their new icons (0007: unit tests only).
- The PDF produced with "Pages per sheet" was not opened in a viewer (it has unit tests; the Print page row was seen).
- Clicking an emoji into the document with the mouse in the running app (there is a test for it, and the picker was seen).
- 0004 and 0010 by hand in a running window of plain `main`; the object-click part of 0004 has no test.
- The Mint theme on every page and dialog; the spacing-label overlap noted under 0006.
- Anything on macOS or Linux beyond the type-check above.
ยังไม่ได้ลอง: Ctrl+V ด้วยคีย์บอร์ดจริง, Paste Options กับตาราง Excel/รูปจาก LINE/Chrome, เปิดไฟล์ PDF ของ Pages per sheet ดู,
คลิกเลือกอิโมจิลงเอกสารด้วยเมาส์ในโปรแกรมจริง, 0004/0010 ด้วยมือบน `main` ล้วน, ธีม Mint ครบทุกหน้า/ไดอะล็อก,
และทุกอย่างบน macOS/Linux นอกจาก type-check

**Revision note / บันทึกการแก้:** the first upload of this folder (commit `8bc1712`) had a bug in 0008 (the
own-copy comparison, see above), patches that were not `cargo fmt` clean and 9 clippy errors, and 0004 had no test.
This revision fixes all of them; if you already took the first upload, take these files instead.
ชุดที่อัปครั้งแรก (commit `8bc1712`) มีบั๊กใน 0008 (เปรียบเทียบสำเนาของตัวเอง) โค้ดที่ยังไม่ผ่าน `cargo fmt` และ clippy 9 จุด และ 0004 ไม่มีเทสต์
ฉบับนี้แก้แล้วทั้งหมด ถ้าเคยเอาชุดแรกไปแล้วให้ใช้ไฟล์ชุดนี้แทน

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
