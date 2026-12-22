# Changelog

All user-facing changes to Docalto, newest first. Per-version notes are in [release-notes/](release-notes/) and on the [Releases](https://github.com/1tordroid/Docalto-Releases/releases) page.

This repository starts at **1.1.0** (versionCode 2), imported on 1 November 2026. There is no 1.0.x tag or version name in the git history. Version codes that shipped under a version name are listed with that name. **1.3.0** was development work on this branch. It was renamed to **2.0.0** before any 1.3.0 release.

## 2.9.0

versionName **2.9.0**, versionCode **29**. December 2026.

- **New: Digital signature trust & green-tick save.** Verify embedded LTV/DSS, timestamps and OCSP/CRL revocation, inspect detected signature lines, trust signer certificates or import CA files (.cer/.crt/.pem), and save a validated PDF with a green tick without breaking the original signature (or save a universal print/share green-tick copy).
- **New: Upgraded AI Assistant across tools.** Interconnected across Review, Compare, Slides, Mind Map, Edit and Form Auto-Fill. Works offline on-device, and when your API key is connected, online mode stays on by default (with a clear token-usage notice and one-tap disable), adding prompt caching, tier-based model routing, billing detection and a local self-tuning feedback loop with automatic offline fallback.
- **New: Document version comparison.** Compare saved PDF versions side by side with paragraph, metadata, form-field and annotation diffs, next/previous change navigation and a plain-text summary export.
- **New: Batch target-size PDF compression.** Compress multiple PDFs at once with per-file or total batch size budgets, a never-inflate guard, and one-tap ZIP export.
- **New: Multi-layer PDF, image & text overlays.** Stack multiple foreground and background overlay layers in one pass with independent opacity, scale, rotation, page ranges and z-order.
- **New: Strict searchable OCR verification.** Automatically verify every OCR page's invisible text layer with PDFBox after saving and retry pages that fail.
- **New: Handwriting to text, comments summary & spell check.** Convert ink strokes into PDF FreeText or sticky notes, export filtered PDF comment summaries (PDF, Markdown or TXT), and check spelling offline with a personal dictionary.
- **New: Slides from doc & mind-map image export.** Turn PDF, DOCX, Markdown or text documents into themed PPTX or slide PDF presentations, and export non-overlapping mind maps as PNG or JPEG images.
- **New: Cloud audio streaming & live sync progress.** Stream cloud audiobooks over HTTP range requests with retry backoff, and watch real-time library and cloud folder sync progress with ETA, cancel and retry.
- **Improved: Forms, XFA & paragraph reflow.** Add AFDate formatting, auto-sizing and button appearances, fix hidden answers and comments, add CSV/JSON form data and dynamic XFA inspection, and harden Unicode paragraph reflow.
- **Improved: Open-with, Share-into & app polish.** Route more document, comic, book, drawing and archive formats by magic bytes from other apps, and clean up About and Terms legal links.

## 2.8.0

versionName **2.8.0**, versionCode **28**. December 2026.

- **New: A much better scanner.** The page is found on messy and low-contrast backgrounds, the corners have a magnifier and snap to the page, a dial turns the photo in fine steps to any angle, and crooked, sideways or upside-down pages straighten themselves.
- **New: Long screenshots.** A long scrolling screenshot becomes several sharp, full-width pages cut between lines of text, or one long page if you prefer. Join screenshots puts several together into one.
- **New: More page tools.** Split into a set number of files, by bookmarks or at QR divider sheets, any grid of pages on a sheet with borders, poster tiles, typed page orders, more overlay modes, and several photos on one scan saved as separate pictures.
- **New: Document care tools.** Remove all pictures, adjust or replace page colours, unlock form fields, remove digital signatures, add a timestamp, see the scripts and all the details inside a PDF, add a QR stamp, and make a PDF look scanned.
- **New: OCR modes.** Skip pages that already have text or read everything again, straighten and clean pages first, and save the text as a file.
- **New: More formats.** Open email files (EML, MSG) and Kindle KFX books without a lock, turn DXF drawings, comics and emails into PDF, and save a PDF as a Kindle book, a video, PDF/X-4 or PDF/A 1b, 2b and 3b with a check.
- **New: Forms and invoices.** See the data inside XFA forms and e-invoices, and find form fields on a page without an AI key.
- **New: Earlier versions.** Docalto keeps the previous copy when you save over a PDF of up to 80 MB, so you can go back.
- **New: Tags and file-name patterns.** Label files and filter by label, and let saved files and scans name themselves.
- **New: Automation.** Save a chain of tools, run it on any files, or let a watched folder do it for every new PDF. Folder alerts tell you when files in a folder change.
- **New: Photo tools.** Translate the text in a photo, restore old photos, count objects, measure with a sheet of paper or a card for scale, search photos by their words, and check a photo or PDF for signs of editing.
- **New: Full SVG editor.** Select several shapes at once, join or cut them out of each other, move the points of a shape, draw with a pen, use gradients and dashed lines, lock layers, open and save SVGZ, and export as PDF, PNG or an animated GIF.
- **New: Make things.** Posters, cards and invitations, letters and emails from templates, and answer sheets that Docalto grades.
- **New: Listen and read along.** Play audiobooks and follow the words, make an audiobook from a book or PDF, translate a whole book, and make synced text from a recording.
- **New: Audiobook editor.** Change the title, author, cover and chapters of an audiobook, split or join books, shorten long silences, or make one M4B book with chapters, and save it to the phone. Your original files are never changed.
- **New: Wi-Fi Direct.** Send files straight to another phone running Docalto with no router, hotspot or internet: one phone shows a code, the other scans it.
- **New: PikPak sign-in.** Sign in on PikPak's own page in your browser, then open and save your PikPak files. PikPak over WebDAV still works.
- **New: FTP servers and a library sync file.** Open and save on an FTP server, and move your recent list, stars, bookmarks, signature, stamps and settings to another device in one locked file.
- **New: Spanish, Portuguese and Indonesian.** Docalto now speaks 18 languages, and the newer tools are translated in all of them.
- **Improved: Open file on Home.** It opens books, comics, email and Office files too, not only PDFs.
- **Improved: Fill forms.** Fill a form on its own pages or as a list. Dropdown answers are saved, Hindi and the rupee sign appear, fields inside groups, radio buttons and choices show their real names, and the keyboard no longer covers the field.
- **Improved: Read aloud.** It reads the whole file, starts where you are, remembers where it stopped, skips page numbers, and has lock screen controls.
- **Improved: Translate PDF.** Pictures, tables, colours and page layout stay; only the words change.
- **Improved: PDFs that showed blank pages.** Pages the phone cannot draw are now drawn by Docalto itself.
- **Improved: PDF viewer.** Pages show sooner, search has next and previous and reads scans, and text sharpens while you move a zoomed page.
- **Improved: Edit text.** Words are replaced inside the page in their own font, size and colour, also in PDFs made by Word and Chrome.
- **Improved: PDF to Word and Excel.** Real paragraphs, headings, lists, tables, columns, pictures and colours; scans are read automatically, and Excel gets real numbers.
- **Improved: Edit text in a picture.** Change a whole paragraph of a scan at once and let the words flow over its lines, with closer matching of light, typewriter and Hindi print.
- **Improved: OCR.** The original page stays as sharp as it was, and links and bookmarks stay.
- **Improved: Compress.** Pictures keep the sharpness they need on the page, and slow tools can be cancelled and show a percentage while they go through the pages.
- **Improved: Merge, Split and Organize.** Links, bookmarks and form fields are kept, deleted pages are really gone from the file, and you can pick several pages at once with undo and redo.
- **Improved: Sign.** A drawn signature moves as one piece with smooth lines, and a second certificate keeps the first one valid.
- **Improved: Word, Excel and PowerPoint editing.** Formatting beside a changed word stays, totals update, and charts, filters, notes and other sheets follow when you add or delete rows and columns.
- **Improved: Books, comics and email.** Books and comics open where you stopped, late chapters of big books are no longer missing, and email attachments open in Docalto.
- **Improved: Compare, Ask PDF and Summary.** They read the whole file instead of the first 30 pages, and understand questions in Hindi.
- **Improved: Watermark, page numbers and stamps.** Sharp, level on turned pages, and they accept Hindi.
- **Improved: PDF to images.** Choose the pages, and Sharper is now 300 dpi.
- **Improved: Files.** Renaming keeps the star, bookmarks and tags, and Word, Excel, PowerPoint, EPUB and EML files can be shared into Docalto from other apps.
- **Improved: Wording in every language.** More than a thousand wrong or outdated texts were corrected.
- **Fixed: Rotated pages.** Measure, Form builder, Sign request and Pictures place things where you tap on turned pages.
- **Fixed: Missing text or pictures.** Some PDFs lost them after Split, Organize or OCR.
- **Fixed: Sync.** A download or upload that breaks halfway no longer replaces a good file on the phone or in the cloud.
- **Fixed: Password files.** Every tool asks for the password once instead of saying the file is not a PDF.
- **Fixed: Signed PDFs.** Changing pictures or asking for a signature keeps earlier signatures valid.
- **Fixed: Smaller bugs.** Page ranges such as 8- and -3, the file count when splitting every few pages, links and form fields after resizing pages, and handwriting that was straightened the wrong way.
- **Improved: Security and stability.** Security and stability improvements.

## 2.7.0

versionName **2.7.0**, versionCode **27**. 20 December 2026 (Asia/Calcutta, IST).

- **New: Edit Word, Excel and PowerPoint properly.** Bold, italic, underline, colour and size in Word, with adding, splitting and deleting paragraphs; number and date formats, formulas and adding or deleting rows and columns in Excel; adding, deleting and moving slides, text formatting and speaker notes in PowerPoint.
- **New: Create a document.** Start a new Word, Excel or PowerPoint file and edit it straight away.
- **New: Old Office to new.** Turn DOC, XLS, PPT, RTF and OpenDocument files into DOCX, XLSX and PPTX, from a new tool or from Read document.
- **New: Many more export formats.** Save a PDF as CSV, TSV, RTF, ODT, ODS, ODP, ODG, MHT, FB2, JSON, XML, OXPS, EPS, OFD, EMF, WMF, CBZ or CB7, with the common ones first and the rest under More formats.
- **New: Edit whole paragraphs in PDFs.** A paragraph rewraps as one block instead of line by line.
- **New: Books, comics and older files.** Read EPUB, FB2, MOBI and AZW3 books, CBZ, CB7, CBT and ACBF comics, Apple Pages, Numbers and Keynote, Hangul and CHM help files, and Office templates and OpenDocument files. They open from other apps, appear in Recent, and can be starred and shared.
- **New: Page tools.** Auto rotate pages, split pages into halves or quarters, put one PDF on another such as a letterhead, draw redaction boxes, redact typed words, reverse, odd and even and duplex page orders, merge with sorting, bookmarks per file and signature removal, and a greyscale option in Compress.
- **New: Find documents in photos and Handwriting to typed page.** Find receipts, pages and ID cards among the photos you pick and turn them into a PDF; photograph handwritten notes and save them as clean text in a PDF or Word file.
- **New: Charts in Word and PowerPoint files.** Bar, column, line and pie charts now show instead of an empty box.
- **Improved: Home.** Quick tools sit in two rows ending with All tools; Recent shows the last 3 files and Starred the last 5, each with See all.
- **Improved: A softer look.** Rounded tiles, cards and buttons with a gentle edge, and one calm mark for AI features instead of sparkles.
- **Improved: Easier to use.** Every icon button has a spoken label, small buttons are easier to tap, and long screens scroll more smoothly.
- **Fixed: Damaged GIF pictures.** A broken GIF can no longer use up memory.
- **Improved: Security and stability.** Security and stability improvements.

## 2.6.9

versionName **2.6.9**, versionCode **26**. 19 December 2026 (Asia/Calcutta, IST).

- **Improved: Calmer colours.** The Assistant, the search bar and the prompt border use the same Docalto blue as the rest of the app instead of purple and rainbow colours.
- **Improved: Sync folder.** The Sync folder screen now carries its own name, searching for "sync folder" in any app language opens it, and Open from a cloud app is clearly marked Under development in every language. Searches for cloud accounts, WebDAV and Google Drive still open Cloud accounts.
- **Fixed: Restore brush.** The Restore brush in scan clean-up no longer fails when its brush mask and the page are different sizes.
- **Fixed: SVG text and outlines.** Letters with holes and paths with several outlines keep each outline separate when they are turned into shapes.
- **Improved: Privacy policy.** The privacy policy now names every download and online service the app can use, and the Privacy policy link in Settings shows the right address.
- **Improved: Behind the scenes.** Work on OpenDocument and older Office files, more export formats, deeper Word, Excel and PowerPoint editing and recovery of older Hindi fonts is in the app but switched off until it has been checked on phones.

## 2.6.8

versionName **2.6.8**, versionCode **25**. 16 December 2026 (Asia/Calcutta, IST).

- **New: Docalto Assistant.** Chat with one file or several, get answers with page numbers you can tap, summaries of long files read in parts, explain, translate and rewrite a paragraph. Offline search always works; Gemini Nano runs on the phone where available; your own key or AI account is an opt-in online engine that shows exactly which pages it sends and can hide ID numbers, phones and emails first. Chats are saved encrypted on the phone and can be searched.
- **New: Plans and routines.** Type what you want, like "make this 200 KB, then sign it". Docalto shows the steps first and runs nothing until you confirm; you can edit the plan, and signing always asks. Save a plan as a routine under My shortcuts › Routines.
- **New: Extract tables, Create with Docalto, Fix OCR and My details.** Tables in a PDF go to Excel with numbers kept as numbers; a letter, resume or invoice is drafted from a few words and saved as a PDF; reading mistakes in scanned text are listed so you keep or reject each one; Fill form fills known fields from details kept encrypted on the phone and asks before ID numbers.
- **New: Signed PDFs stay valid.** Saving a signed PDF after adding comments, filling a form or similar changes now appends the changes as an update, so the earlier signatures stay valid. Redaction and Remove hidden details still rewrite the whole file, so earlier versions are really gone.
- **New: Hindi and other Indian-script text in PDFs.** Add text and line edit now accept Hindi and other shaped scripts. The letters are drawn as shaped outlines, so they look right in any PDF viewer, with an invisible text layer so the words can still be searched and copied. The dialog says so.
- **New: FDF comment files.** Review file can now save a PDF's comments as an FDF file, the older comment format that Adobe Acrobat and other PDF apps read, and it opens FDF or XFDF comment files back onto a PDF, finding out which kind the file is by itself.
- **New: Lines, polygons, polylines and stamps in comment files.** Straight-line, polygon, connected-line and stamp comments now go into XFDF and FDF files and come back from them, with their points, colour, author and stamp name. Imported shapes and stamps get a drawn outline so they show in any PDF viewer.
- **New: Carets, file attachments and line endings in comment files.** Insert-here carets and attached files (with their paper clip, pin, graph or tag icon) now go into XFDF and FDF files and come back out with the attached file intact. Lines and connected lines keep their arrow, circle, square, diamond, bar or slash endings, and imported ones are drawn with them.
- **Improved: Search, compare and scans.** Find in files can search by meaning as well as exact words, Compare PDFs explains the changes in plain words, a new scan gets a blur check, a document type and a suggested name, and after saving Docalto suggests next steps that fit the file.
- **Improved: AI account sign-in and Assistant settings.** Sign in to an AI account in the browser instead of pasting a key, and Settings has an Assistant section for engines, privacy, My details and chats. An offline AI model is under testing and shown as coming soon.
- **Fixed: Text from real-world PDFs.** Copy, search, read aloud and AI now read the real words that browsers and office apps store for Hindi, Tamil, Bengali, Malayalam and Arabic text (ActualText), put Arabic and Urdu lines in reading order, repair Indic letters stored in drawing order, and leave out hidden layers. A page whose text layer is unreadable is read with OCR in the viewer search and smart tools instead of showing junk. A damaged PDF that will not open is repaired into a copy and opened (your file is unchanged), and protected files open safely on Android 8.
- **Improved: Offline text reading and Fix OCR.** Reading scanned pages (search, Assistant, smart tools, Fix OCR) no longer depends on Google's text module: when it is missing, the English and Hindi reader packaged in the app takes over, and a page with no readable text says so instead of showing nothing. Fix OCR "Apply" now saves a new PDF copy with the corrected invisible text layer (your file is unchanged); saving the text as a file is still there. Edit text no longer shows stray letters for text a file cannot spell out; it offers OCR instead.
- **Improved: Libraries.** Kotlin 2.5, the latest Compose, Play Billing, Firebase and the on-device image description model are updated.
- **Fixed: Small leftovers.** File picker label, PDF-only recent files, crop page count, HTML title metadata, key removal text and localized count lines.
- **Improved: Honest signature notice.** When an edit removes or replaces content in a signed PDF, Docalto rewrites the file in full and says that the signature is no longer valid, instead of leaving the old content inside the file.
- **Improved: Excel formulas.** Spreadsheets saved without formula results (common from scripts and some apps) now show calculated values, and date cells show in the workbook's own date format in the reader. In the editor, date cells show as a year-month-day date, and a date typed that way is saved back as a date. Formulas that refer to themselves stop safely.
- **Improved: Icons.** The icons the app uses are now kept inside Docalto instead of coming from a Google library that has stopped getting updates. They look the same as before.
- **Improved: PDF engine.** The code that reads and edits PDF files is now part of Docalto, with its Apache open-source licence and credits shown in Settings, Open-source licenses, in every language. PDFs open, save and edit exactly as before; it also lets us keep the engine up to date ourselves.
- **Fixed: Damaged and tricky PDFs.** The PDF engine now carries more than 500 fixes made by the Apache PDFBox project since it was copied, so broken, huge or booby-trapped PDF files are refused or repaired instead of freezing or crashing the app, and text marked with replacement text (like some scanned and tagged files) is read correctly.
- **Improved: Merging PDFs.** Each file is let go as soon as its pages have been copied into the merged PDF, so merging many or large PDFs needs less memory.
- **Fixed: Pictures inside PDFs.** Grey, black-and-white and 16-bit pictures, pictures with inverted values or a see-through colour, and very large pictures are now read correctly instead of coming out wrong or being skipped. Zero-width characters no longer add stray blanks to fonts saved into a PDF.
- **Fixed: CMYK, palette and grey-profile pictures in PDFs.** Print-style pictures made of four inks (including CMYK JPEG files, which could not be shown before) now come out in sensible colours instead of being skipped or tinted wrongly, palette-based pictures with any palette are read, and grey pictures that carry a colour profile are no longer read as colour. Comment colours given as four ink values are understood too.
- **Fixed: Calibrated colours in PDFs.** Pictures, text, shapes and gradients in the CalGray and CalRGB colour spaces, and in profiles that store Lab colours, now come out in the colours the file asks for instead of plain grey or RGB, and gradients in Lab and other wide-range colour spaces are no longer almost black.
- **Fixed: Blend modes inside transparent groups.** Multiply, Screen and the other blend modes inside a group that has its own transparency, soft mask or knockout now blend with the page behind it instead of with an empty layer, and in a knockout group each object blends with the page, not with the ones before it.
- **Fixed: Transparent groups, print colours and rare JPEG files in PDFs.** Pictures and stencils inside a see-through group that replaces what is behind it now keep their shape, groups inside groups and groups with their own blend mode blend with the right background, dark print colours from CMYK colour profiles no longer look washed out, spot colours mixed by the file (NChannel) come out as the file mixes them, lossless arithmetic-coded and hierarchical JPEG pictures now show, and a dash pattern with an extremely large start offset is drawn at the right place.
- **Fixed: Transparent groups with soft masks and knockout.** A group or a masked picture inside a knockout group now blends with the page behind it in its own shape, and a group with a soft mask that holds objects with another soft mask no longer fails to draw.
- **Fixed: 12-bit and 16-bit JPEG pictures in PDFs.** These pictures now keep their full precision until their colours are worked out, so see-through colour keys and Decode arrays on them match the file, and lossless and layered (hierarchical) JPEG files with reduced colour detail show correctly instead of as noise.
- **Fixed: Annotations when printing.** Comments and stamps that are marked as print-only are drawn when a page is printed (and not shown on screen), and ones not marked for printing are left out of the printout.
- **Improved: Libraries and build tools.** Every library, build tool and bundled script was checked against its newest stable release; the build tool is updated, and libraries that have stopped getting releases are listed with a plan in docs/DEPENDENCY_AUDIT.md. New checks make sure no tool or saved setting is ever dropped, ads and purchases stay switched off until they are turned on on purpose, and the store text stays free of other companies' product names.
- **Fixed: Names with accented letters in old PDFs.** A PDF that stores a name (a font or picture name, for example) in Latin-1 letters used to be saved with different bytes, so after saving or merging the page could lose that font, picture or transparency setting, or two names with the same letters were joined. Names are now saved exactly as they were read.
- **Improved: Opening and reading PDFs.** The code that reads names inside pages is rewritten to do less work: in a 2,000-page test file, reading every page took about 20% less time and allocated about 22% less memory, and opening allocated about 30% less. Damaged files take the same repair path as before, with the same results.
- **Improved: Cross icon on note comments.** The cross icon of imported note comments is redrawn with a cleaner symbol.
- **Improved: SVG engine.** The code that draws SVG pictures is now part of Docalto too, with its open-source licence shown in Settings, Open-source licenses. SVG files open and draw exactly as before.
- **Changed: Cloud apps shows Under development.** Cloud apps is marked "Under development" (Hindi: "विकासाधीन") on the Tools card, the Files row and the Recent files chip. Tapping it, or opening the Cloud apps search result, now shows an "Under development" message instead of opening the file picker. Cloud accounts and Sync folder work as before.
- **Coming soon (built, switched off in this release):** paragraph editing that reflows text, rewrapping paragraphs in scans, the offline AI model, and readers for ebooks, comics, audio and old formats.

## 2.6.7

versionName **2.6.7**, versionCode **23**. 10 December 2026 (Asia/Calcutta, IST).

- **New: Smart compress and Smart resize.** Fit a PDF or picture to a size such as 200 KB, 2 MB or 5 MB, keep it above a portal's minimum, or resize pictures by pixels, centimetres or presets like passport photo, A4 and Full HD. If the size cannot be reached, Docalto saves the closest and tells you.
- **New: AI Enhance.** Clearer scans and sharper photos with a before and after slider, four styles and Make it options (clearer text, sharper, less noise, fix blur, 2× or 4× bigger). It runs offline on the phone; your own key is an opt-in online engine that asks first.
- **New: Print Studio.** Two or four pages per sheet, booklets, zines and flash cards from pages or a question and answer list, on A4, A3, A5, Letter or Legal, with fold guides, crop and registration marks.
- **New: SVG editor.** Open an SVG or start a blank drawing, select and move shapes, change fill, stroke and opacity, arrange and align, edit text, add shapes, manage layers and change the canvas size.
- **New: Crop pages, HTML to PDF and PDF properties.** Crop each side in mm, inches or percent with auto-detect and page choice; paste or open HTML and see a live preview; edit or remove a PDF's title, author and other details.
- **Improved: Favourites, results and settings.** Star tools for a Favourites row and switch Tools between grid and list. Tools that make several files show them all with Share all. Files and storage settings add a default save folder, a temporary files limit, remember my options and a photo details (EXIF) switch. Smart modes choose how AI tools run and which tasks may go online. Shortcuts get a new Add a step screen and step options.
- **Fixed: Invert colours and QR screen.** Dark paper with colours kept no longer saves text twice, and the QR scanner's status bar reads correctly in the light theme.

## 2.6.6

versionName **2.6.6**, versionCode **22**. 10 December 2026 (Asia/Calcutta, IST).

- **New: One camera for every scan.** Tap Scan, or any tool or shortcut that starts with a scan, and the Docalto camera opens straight away, with no chooser first. Swipe the strip to change between Document, Text, QR & Barcode, ID card, Business card and Book. Select from gallery stays in every mode.
- **New: QR & Barcode shortcut.** QR & Barcode now sits on Home right after Scan and opens the camera in QR & Barcode mode. All tools has a Scan QR or barcode card for links, Wi-Fi and UPI.
- **New: Invert colours.** Turns white pages dark for night reading, with three looks (full invert, dark paper with colours kept, greyscale), an option to leave photos as they are, and the choice of pages. Text stays real text.
- **Improved: Pro controls inside.** Zoom, Macro, Night and HD scans are now part of the same camera, in every mode. Google's document scanner can still be chosen in Settings.
- **Improved: Remembers your mode.** The camera opens in the mode you used last.
- **Fixed: Steadier, more private AI.** Shortcut steps keep the order of your sentence, an online request that is blocked falls back to the phone, the Translate step works offline, translation keeps sentences whole, a used-up daily allowance is reported at once instead of after retries, and Docalto no longer sends the first page of a saved file online to suggest its name.
- **Fixed: Scanner texts.** The scanner texts now say that Docalto's own scanner is the default, in all 15 languages.
- **Fixed: What's new in your language.** What's new lists every change of the version in each of the 15 languages.

## 2.6.5

versionName **2.6.5**, versionCode **21**. 10 December 2026 (Asia/Calcutta, IST).

- **New: Voice search inside Docalto.** Tap the mic in search and speak. Docalto asks for the microphone once, then listens on its own screen with a live wave and shows your words as you speak. Speech is turned into text on the phone by a small voice pack (English, Hindi, Telugu, Russian or Chinese) that you choose to download, so it works offline and on phones without Google services. Typing works as before.
- **New: All-in-one scanner.** One Docalto camera with six modes: Document, Text, QR & Barcode, ID card, Business card and Book. Every mode has Select from gallery for JPEG, PNG, WebP, HEIC, GIF and BMP pictures and PDF pages, several at once where the mode allows. The QR reader finds several codes in one picture and says clearly when there is none. The tool cards open the scanner in their own mode, and the camera explains why it needs permission, while Gallery always works without it.
- **Improved: Smooth, deep PDF zoom.** Pinching and panning heavy pages, such as tickets with fine print, stays smooth. Only the part on screen is drawn sharp, so text and lines stay crisp at deep zoom. The deepest zoom is set from your phone's memory, and phones with 8 GB or more get an Extra zoom setting. The Edit screen zooms just as smoothly.
- **Improved: Google scanner optional.** Docalto's own scanner is now the default for every scan. Google's document scanner can still be turned on in Settings on phones with Google Play services.
- **Fixed: No stray text box after zooming.** In Edit, a two-finger pinch never counts as a tap on the page, so no text box appears after zooming, and line outlines stay thin when zoomed in.
- **Fixed: Gallery photos in QR mode.** A photo picked in QR mode is read for codes instead of being added as a scanned page.
- **Fixed: Get the official app.** Get the official app opens the Docalto testing page on Google Play.
- **Fixed: Kannada Done button.** The Done button in Kannada reads ಮುಗಿದಿದೆ.
- **Quality checks: Tests and checks.** New tests for zoom maths and memory budgets, voice text, code reading, scanner modes and the scanner setup.

## 2.6.4

versionName **2.6.4**, versionCode **20**. 9 December 2026 (Asia/Calcutta, IST).

- **New: Search by everyday words.** Search finds tools by everyday words as well as their names: "shrink", "reduce size" or "chhota" finds Compress, "join" finds Merge, "photo to pdf" finds Images to PDF. Every tool has its own search words in English and Hindi (Hindi typed in Devanagari or in English letters), and the most used tools have them in every app language. English words always work, whatever the app language. Tools whose names match still come first.
- **New: Settings in search.** Search finds every setting. A new Settings filter in the search, and tapping a setting opens Settings showing that setting.
- **Fixed: Indian-language text fixed.** Fixed text in Kannada, Malayalam, Gujarati, Telugu, Odia, Punjabi and Tamil: 75 lines had letters from other scripts or stray English words mixed in (for example "Open Google Play" in Telugu). Each now reads as a proper sentence in its own script.
- **Fixed: Clear, centred launch screen.** The launch screen shows the Docalto tile in the centre with DOCALTO by Tordroid at the bottom, clear in light and dark theme, on Android 12 and later and on Android 8 to 11. The optional screen saver no longer appears when you come back to the app, and its logo is easier to see.
- **Fixed: What's new never blank.** What's new is no longer blank in the Play build: the release build kept the notes file but could not read it. It now always shows this version, with a fallback and the link to the full list if the notes cannot be read, and has a new look: a version header with counts, and one card per change.
- **Fixed: Pop-up says “shortcuts”.** The 2.6 What's new pop-up says shortcuts instead of flows, in every language.
- **Quality checks: Tests and checks.** Tests: a check that every language uses its own script, a check that no screen says flow, search tests, a test for Report this answer, and checks for the launch screen and the What's new notes.

## 2.6.3

versionName **2.6.3**, versionCode **19**. 9 December 2026 (Asia/Calcutta, IST).

- New look across the app: five tabs (Home, Scan, My shortcuts, Files, Tools), an Offline pill at the top, the Source Sans 3 typeface and new line icons. Every tool, setting and flow from 2.6.2 is still reachable, and settings and saved data carry over.
- Home: quick tiles for Scan, Open file, PDF to Word, Edit, Merge, Compress, Sign, QR code and All tools; cards for the free notice, Edit text in photos and the on-phone recommendation with "Why this?"; Recent, Starred and My Documents with a one-line way to continue the last file.
- Scan: after a scan, Then… lists the next steps (Extract text, Sign, Compress, Merge, Edit, Protect, Edit text, Smart name). Undo this copy removes a scan you do not need, and Save steps as a shortcut starts a shortcut with the scan step. The camera mode row reads Multi-page, Document, ID card and QR & Barcode.
- Files: one list of sources (this device, Photos, My Documents, Starred, Cloud apps, Sync folder, Find in files), and Recent files with type chips, a sort menu (Recent first, Name, Size), select mode with Share, Star and Remove, and Clear all. The file sheet can now star or unstar a file.
- Tools: every tool in two columns with section tabs and search. My shortcuts lists ready-made and your own shortcuts with Run and Edit.
- Viewer: the tools sheet is in sections (Use with this PDF, More with this PDF, All tools by section), including Summary and key points, Audio summary and Smart tools.
- "Next: you can also…" under every tool now carries the open file into the next tool when that tool takes a file.
- Every ? button opens a help sheet for that tool: what it does, what works well with it, and whether it runs on the phone or needs your OK to go online, with a link to the three-step guide.
- Report this answer under AI answers: choose a reason, add a note, keep the report on the phone or send it through an app you pick. Nothing is sent on its own, and the report never includes the file.
- Free while we build: a dismissible Home card, a Settings section and an About row lead to a page that explains that Docalto is free while it is developed and improved, and that ads and optional subscriptions are planned for later. The old shop page and the "Free today" counters are hidden while every tool is free; the billing and ad code stays in place, switched off.
- Names: Flow is now My shortcuts everywhere, Audio overview is Audio summary, Cloud folders is Cloud apps. No crown or Pro badges remain.
- Hindi: one spelling for PDF and फ़ाइल, "कनवर्ट करें" for Convert and "बदलें" only for Change, and "सबसे छोटी फ़ाइल".
- Fixes: Extract text and the other text-reading tools no longer crash in the Google Play build, and barcode scanning, translation and handwriting start reliably there too. Changing the app language no longer closes the app. Tapping the label of Improve results with online data, of the per-feature online rows and of App lock now flips the switch. App lock on a phone without a screen lock asks you to set a Docalto PIN. Long tool titles, such as Ask this PDF, step down in size instead of being cut off.
- Licences list Source Sans 3 (SIL Open Font License 1.1) and the Spectrum 2 workflow icons (Apache License 2.0).

## 2.6.2

versionName **2.6.2**, versionCode **18**. 8 December 2026 (Asia/Calcutta, IST).

- Saving after an edit works again for PDFs that open without a password but limit changes (common for bank statements and tickets). The saved file keeps the same protection. A PDF that needs its open password, or does not allow changes, now gets a short message in the app language instead of a technical error, and every other failed save or task shows a short, translated reason.
- Saving a replaced file now always truncates it first, and Pictures, Measure and Form builder save through the same safe path as the other tools.
- Edit text in photos & scans opens with two buttons: Capture takes a photo with the camera, and Select file opens a photo or a PDF. Recent PDFs are still listed below and every earlier way in still works. A photo is edited at full size and saved back as a photo (JPEG or PNG).
- Tool screens are cleaner: the three-line how-to text on file pickers and inside tools is gone. No tool or option was removed.
- Edited words in photos blend in better: the font choice follows the weight of the original letters (a bold serif stays bold), and the camera's sharpening edge and the paper grain are measured around the old words and given to the new ones.
- Copies installed from outside Google Play (the website download or a shared APK) now check the public release page for a newer version and show a notice with Get update and Later. Google Play installs keep updating through Play.
- Word documents open with their real page layout: photos, columns, boxes and colours. Pages, headers and footers, tables, bullets, shapes and footnotes look like the original, scaled to the screen with pinch zoom. If a file cannot be laid out, it opens in the plain reader as before.
- Excel sheets open as real sheets, with dates shown as dates, number formats, colours, borders and merged cells. PowerPoint slides open as slides, with their backgrounds, pictures, shapes, tables and text in place. Files that cannot be laid out open in the plain reader as before.
- What's new shows the 2.6.2 highlights in all 15 app languages.
- Docalto is now 64-bit only (arm64-v8a). The 32-bit ARM and x86 code is removed, which makes the app much smaller: the universal APK is about 160 MB instead of 211 MB, and a typical 64-bit phone downloads about 28 MB from Google Play. It needs a 64-bit phone or tablet with at least 4 GB of RAM; 6 GB or more is recommended.
- Security and library updates: Word to PDF uses docx-preview 0.4.1 with a strict page policy, turns off embedded HTML parts and removes unsafe link targets (such as javascript:, data: and file:) from the laid-out document. Bouncy Castle 1.87 (signing and timestamps), AndroidX Biometric 1.4.0 (app lock), ML Kit GenAI prompt 1.0.0, AndroidX Lifecycle 2.11.1, and newer build tools (Gradle 9.9.3, Android Gradle plugin 9.5.3).

## 2.6.1

versionName **2.6.1**, versionCode **17**. 26 November 2026 (Asia/Calcutta, IST).

- Why choose Docalto in Settings is refreshed with the November 2026 comparison against both leading Android apps and PC software (Acrobat Pro, FineReader PDF, Foxit, PDFelement, Nitro, PDF24 Creator, WPS Office and Microsoft 365 Word), states where desktop tools go further, and keeps “Only in Docalto” limited to the Android apps compared.
- The screens added in 2.6 are translated into all 15 app languages: Marathi, Gujarati, Bengali, Punjabi, Odia, Tamil, Telugu, Kannada, Malayalam, Arabic, Urdu, Russian and Simplified Chinese, alongside English and Hindi.
- Terms of use: sections 6 to 8 (Good to know, Our responsibility, If these terms change) use friendlier, clearer wording with the same legal effect.

## 2.6.0

versionName **2.6.0**, versionCode **16**. 25 November 2026 (Asia/Calcutta, IST).

### Highlights

- **Edit text in photos:** change words in a scanned page or a photo in your PDF, and keep the original font, size and colour. OCR and inpainting run on the phone. Style reading is available when Online mode is on.
- **Online AI, off until you allow it:** a switch on Home and in Settings covers AI, translation and cloud tools. When you turn it on, AI can step into tools, flows and search. Docalto asks before it goes online.
- **Your own AI key:** Gemini, Claude, OpenAI, Grok (xAI), or an OpenAI-compatible model. Keys stay encrypted on the phone. No Docalto account. Gemini accepts both older AIza keys and new AI Studio auth keys (AQ.). Gemini always uses the native Google API. The model list is fetched live, the newest stable flash is the default, and a retired model is replaced automatically.

### Also in this release

- A cleaner Home, Files, Tools and Settings, in light or dark, with the phone's font on by default.
- AI recommends the next step for a recent file, worked out on the phone. "Why this?" explains it, and "Not now" hides it for that file.
- My recommendation on Compress: a suggested level with a before and after size estimate, Use this or Keep mine.
- Search every tool, file, recent and flow by voice or text. A request that names tools can run in one go, or go to the AI assistant, which asks before going online.
- AI steps in flows, a clearer flow builder, and new ready-made flows.
- A Home widget for Quick Scan and Recent files, and app shortcuts for Scan, Edit image text and Search.
- An encrypted local copy of your work, unfinished jobs, flows and settings in Documents/Docalto. After a clear data or a reinstall, Docalto can restore it, or delete it after you confirm.
- A password-protected local backup of settings and flows. Files, keys and purchases are not included.
- 75 tools in All Tools. A short What's new sheet for people updating from 2.5, and a three-screen first-run tour.
- Security and stability improvements.
- Terms of use are accepted on first run and from About. The licence forbids commercial reuse, rebranding, or use of the code, design or assets in other apps without written permission.
- If the app closes unexpectedly, a short report can be kept on the phone and shared by hand; nothing is sent on its own.

## 2.5.1

versionName **2.5.1**, versionCode **15**. 25 November 2026.

- Fixed: a Google Play install of 2.5.0 closed as soon as it opened, because ONNX Runtime's start-up component was listed in the app even when the layout OCR add-on had not been downloaded.

## 2.5.0

versionName **2.5.0**, versionCode **14**. 24 November 2026. Includes the 2.2.0 fixes.

- New simpler design: a bottom bar with Home, Files, a centre Scan button, Tools and Flow; Settings at the top right; big labelled tiles; Figtree and Noto Sans Devanagari; all seven colour themes with deeper fills and soft icon tints (Lime is now #4A7312 for contrast).
- Ask across files: up to 100 PDFs indexed on the phone, answers with file and page; optional web-searched answers on your own AI key.
- Ask about charts and pictures, and Rebuild layout with AI (scans to Word with headings, lists and tables), on your own key.
- Audio overview: two voices talk through a PDF; natural voices from a Gemini or ChatGPT key, otherwise the phone's voices.
- Layout OCR (PaddleOCR) reads columns and mixed scripts in order. On Google Play it comes as an add-on from Play on first use, with its size shown before the download (about 31 MB, plus about 7 MB for each extra script), so the app itself stays near the 2.2.0 size. The website copy keeps the one-time checked download.
- Pen: pen-only mode, pressure, and Snap shapes (lines, boxes and ovals). Reading view spacing, width, serif and justify. Tabs for open files.
- Accessibility check with fixes and a tag editor; Print check for PDF/X-4 basics.
- Signatures with a timestamp now add long-term validation (certificates, revocation data and a document timestamp).
- Forms: totals and formulas update as you type; static XFA forms fill everywhere; fill saves as an incremental update.
- Compare: Word, text, sheet and slides files as well as PDFs, and a Word file with tracked changes.
- Batch: chain several steps on each file with name and size filters.
- "Docalto: Save as PDF" in every app's Print menu, saved to Downloads/Docalto.
- Work and school devices: administrators can turn off online features, online AI, web search, downloads, or limit AI providers (managed configuration).
- Online AI retries briefly on busy or failed connections and sends smaller page pictures on mobile data.
- Fixed: saving many photos as one PDF could fail on large sets.
- Large-file benchmark published in docs/BENCHMARK.md.

## 2.1.0

versionCode 12. Released 24 November 2026 to internal and closed testing on Google Play.

### What's new

- **Seven colour themes:** Lime, Ocean, Rose, Amber, Violet, Mint and Coral, in Settings next to the app icon.
- **Recent on Home:** your last 3 files at the bottom of Home, with View more. Settings is one tap away on every tab.
- **Study tools:** flashcards, a quiz and an outline map made on the phone from a PDF's own text, with Save study notes.
- **More reading scripts:** text reading for Arabic, Urdu, Bengali, Tamil, Telugu, Gujarati, Punjabi, Kannada, Malayalam, Odia and Russian. Each is a one-time download after you agree, then works offline.
- **Pro Camera:** Macro, Night and adjustable corners, plus Scanner Enhance.
- **New tools:** Measure (distance, area and perimeter at a drawing scale), Reading view, Make a fillable form, Pictures in PDF, Web page to PDF, a visual change report in Compare, and review file (XFDF) import.
- **Office export:** PDF to Word, Excel and PowerPoint now export every page.
- Security and stability improvements.
- **Your language:** What's new shows translated highlights in all 15 app languages, and Why Docalto has new rows and an online and AI section in every language.

### Online and AI, honestly

- **Offline:** every tool, text reading, summaries (Gemini Nano on phones that have it, key sentences on others), Ask this PDF, Study tools and signatures.
- **With your own AI key** (Gemini, Grok, Claude or ChatGPT) and online turned on: chat with PDF, online summary, rewrite, translation and page text reading. Docalto asks before the first use; the key is encrypted on the phone and never backed up.
- **Coming soon** (needs a Docalto server): exact Office layout, sign by link, review by link, and online AI without your own key. These are marked Coming soon in the app and do nothing online.

Full list: https://docalto.tordroid.com/changelog/#v2-1-0

## 2.0.1

Released 24 November 2026 to closed testing on Google Play.

### What's new

- **Scan button.** A new Scan button in the middle of the bottom bar. Scan a document straight to PDF at full quality, or scan a QR code or barcode.
- **Next steps after a scan.** A sheet offers what to do next: save as PDF, extract text, sign, compress, merge, edit, protect or share. A finished file from any tool can go straight into the next tool.
- **Safe links from codes.** A scanned web address shows the full link and asks before opening it (Open, Copy or Cancel). Scanned codes are kept in a history on the phone.
- **Phones without Google Play services** (LineageOS, AOSP and other de-Googled phones) get an in-app camera scanner for documents and codes. Only then does Docalto ask for the camera, and pictures stay on the phone.
- **Voice search.** Search has a mic button: say what you are looking for and the phone's speech app types it in. The app does not ask for microphone permission.
- **What's new screen** in Settings, with this version's changes and the notes from earlier releases. It opens with a Why Docalto card.
- **About.** The Developer row shows Tordroid and opens the Tordroid GitHub page. A new Visit website row opens docalto.tordroid.com.

### Fixes

- Play Store installs no longer show "This copy of Docalto was modified" on newer Android versions (Android 17).
- Saving a PDF from many photos works again, at full original quality.
- Tapping a tool no longer reads its name aloud. "Read labels aloud" is now off by default, and this update turns it off once on phones that had it on.
- The related tools strip no longer covers the Edit PDF tool labels on smaller screens, and folds away on short screens.

### Why Docalto

PC-class PDF tools in one Android app, running offline on your phone with no account and no upload, which very few apps offer.

## 2.0.0

Released 24 November 2026 to closed testing on Google Play.

### New features

- Home, My Files, All Tools and Flow. Home has a full-width All Tools row.
- Flow runs several tools on one file. Ready-made flows are included, and you can save your own.
- Markup (highlight, underline, strike, ink, notes, rectangle) and one-step removal of those marks.
- Bookmarks you can add, rename, nest and reorder.
- Remove hidden details (metadata, scripts, attached files). Remove blank pages. Bates-style page numbers and header lines.
- Find words across recent PDFs. Search more folders from My Files when you allow it.
- Pages on one sheet, split by a size you pick, booklet order, and batch jobs.
- Office export keeps layout. Edit one positioned text run. Replace a plain line and fill header tokens.
- Digital signatures can take a timestamp when the phone is online (only a hash is sent, never the PDF).
- Handwriting recognition. OCR and Office work can wait in a queue.
- Optional app lock with fingerprint or the screen lock. Saved PDF passwords are encrypted.
- Optional All files access, asked for only in My Files. Every tool still works through the file picker without it.
- The new ink D on lime app icon.

### Improvements

- A finished PDF is written to a temporary file before the original is replaced, so a failed save never damages your file.
- Pro tools are free while Docalto is in testing.
- On-device AI and language packs download in the background on Wi-Fi or mobile data, and the screen stays usable.
- English interface, with translations for 14 more languages.
- Light paper, dark and AMOLED black themes with the lime accent.
- Back from My Files, All Tools or Flow returns to Home.

### Fixes

- The app lock and saved passwords work on Android 8.
- A model download no longer holds the screen.

### Compatibility

- Android 8 and later, targets Android 16.
- Ready for phones with 16 KB memory pages.

## 1.2.0

Released 6 November 2026 to closed testing on Google Play.

- Library updates and the Play Store listing.
- Newest build tools and libraries across the app.

## 1.1.1

Released 6 November 2026 to closed testing on Google Play.

- If no ad is available, the tool still runs.
- Sturdier read aloud.

## 1.1.0

The first Docalto release, November 2026 (closed testing on Google Play).

- Merge, split, compress, protect, unlock, images to PDF, Word to PDF, page numbers, watermark, forms, organize pages.
- Edit PDF: text, pen, highlight, whiteout, and a saved signature.
- Scan to PDF, OCR, and translation with an on-device language pack.
- Read aloud, text view, extract images, long image, crop margins, compare two PDFs, Ask this PDF, PDF to PowerPoint.
- Smart tools: on-device summary (Gemini Nano on phones that support it), key details, QR and barcodes, auto-redact, handwriting.
- Image formats: JPEG, PNG, WebP, GIF, HEIC, AVIF, JPEG 2000, JPEG XL, TIFF (including fax Group 3 and Group 4), Photoshop and SVG.
- File Rescue, layered PDF repair, and an isolated sandbox for rare formats.
- Read and edit Office files. Type filters and date groups in Files.
- Verify signatures, including on password-protected PDFs, and PDF/A archive copies.
- Search on Home, Files and Settings. Recent files. Select and Select all in Files.
- A free plan, and Premium monthly, yearly and lifetime.
- Themes and a choice of home-screen icons.
- Translations, and a smaller Play build that uses Play services for OCR and barcodes.
