# 《斥醫斷》（畑惟和著，寶曆十二年序，千葉大學附屬圖書館亥鼻分館，國書 300055444） / Seki idan — Hata Korekazu’s Critique of Yoshimasu’s Idan in Edo Japan (Preface dated 1762)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25649831)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《斥醫斷》是江戶時代日本醫家畑惟和針對吉益氏《醫斷》所作的答辯，卷前有寶曆壬午（1762）序。書中討論病人的死生與醫者的責任，以及醫家應如何取捨古代典籍。凡例說明全篇四十三章，先低格節引《醫斷》，再高格寫畑氏的答辯。這種排法讓讀者能逐段對照爭論雙方的措辭，也能追查引文的取捨。

一冊 47 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

In Seki idan, Japanese physician Hata Korekazu challenges Yoshimasu’s Idan on the responsibility physicians bear for their patients’ lives and on the authority of medical classics. A preface dates to 1762. The editorial notes describe forty-three chapters in which indented extracts from Idan precede Hata’s replies at the top of the column. The arrangement allows readers to compare the two voices and study how a physician selected quotations in an Edo-period medical debate.

All 47 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300055444-seki-idan/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055444) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055444/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055444-seki-idan)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 47 幅。第 003 幅起為序，005 左面起為叙，007 左面至 008 為凡例。第 009 幅左面起為畑氏正文，043 左面起為〈題斥醫斷後〉，046 右面有跋末署年。依凡例，低格摘引吉益氏《醫斷》，高格為畑氏答語。橫排閱讀本不復刻高低格，辨認引文起訖時請對照各幅原圖。印記與紙損見[逐幅註](frames.tsv)。

The two prefaces begin in frames 003 and 005. The editorial notes in 007–008 explain the layout. Extracts from Idan begin lower than Hata’s responses in the printed columns. Check the scans for that distinction, which is not reproduced in the horizontal reading edition. Hata’s text begins on the left in 009 and ends on the right in 043. The afterword runs from the left in 043 through 046.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標訓點、小字，兩側同形以｜分隔。閱讀本保留本文、正文假名、重文、合文與原句讀，略去旁訓、連線和返點，署名小字恭以圓括號列出。 逐欄本共 713 欄。閱讀本收 003–046，共 44 幅、713 欄。先右面再左面，各面自右至左。PDF 每行對應一欄，頁邊列原欄號，頁首連至原圖。

Read the right side before the left, each from right to left. Each PDF line identifies its source column, and the header links to the scan. The reading edition keeps original punctuation but omits glosses, joining strokes and reading-order marks. A small character in a signature is retained in parentheses. The column edition preserves small text in 〔 〕. The symbols 〖 〗 indicate tentative readings and □ an unread character.








- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 4692 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 225 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 217 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055444-seki-idan/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。分欄本保留原句讀、旁訓、返點和合符，幅註另記版心、印記及破損。閱讀本保留原句讀，省去欄旁小訓與返點。蟲蝕及細小訓點仍有疑讀，辨別引文與答語的排印位置宜對照原圖。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text retains punctuation, glosses, reading-order marks and joining strokes. Frame notes record fold titles, seals and damage. The reading text keeps original punctuation but omits side glosses and return marks. Some small signs and damaged characters remain uncertain. Consult the scans to distinguish the vertical positions of quotations and responses.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-11061，81510。國書資料庫題「斥医断」，第 008 幅凡例署足高恭，第 009 幅卷首署「法眼平安畑惟和栁安甫　著」。1762 為序年。田中榮信《辨斥醫斷》是另一部著作。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-11061, 81510. Source DOI 10.20730/300055444. NIJL title 斥医断. See frame 008 for the editorial notes and 009 for the attribution. The date refers to the preface. Tanaka’s Benseki idan is a separate work. No library scans are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《斥醫斷》（畑惟和著，寶曆十二年序，千葉大學附屬圖書館亥鼻分館，國書 300055444） / Seki idan — Hata Korekazu’s Critique of Yoshimasu’s Idan in Edo Japan (Preface dated 1762)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055444-seki-idan/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055444-seki-idan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
