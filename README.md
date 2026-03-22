# UTAU Voicebank Converter ローマ字 ⇄ ひらがな

> **Free · Offline · No installation required**  
> **Gratis · Sin internet · Sin instalación**  
> **無料 · オフライン · インストール不要**

---

## 🇪🇸 ESPAÑOL

### ¿Qué hace?
Convierte los archivos de una voicebank de UTAU entre **romaji** e **hiragana** de forma automática. Funciona completamente sin internet como un archivo HTML normal.

### ¿Qué convierte?
- 🎵 Archivos `.wav` → `ka.wav` a `か.wav`
- 📊 Archivos `.frq` → `ka_wav.frq` a `か_wav.frq`
- 📝 `oto.ini` → convierte el nombre del archivo **y** el alias en cada línea, respetando codificación Shift-JIS

### Cómo usarlo
1. Descarga `UTAU_Converter_v2.0_final.html`
2. Ábrelo con doble clic en tu navegador
3. Selecciona el modo: `Romaji → ひらがな` o al revés
4. Arrastra tu carpeta de voicebank o haz clic para seleccionarla
5. Presiona **CONVERTIR VOICEBANK**
6. Descarga el ZIP → extráelo → reemplaza tu carpeta en `UTAU\voice\`

### ¿Qué tipos de voicebank soporta?
- ✓ CV (monosilábico)
- ✓ VCV (continuo)
- ✓ CVVC (vocal extendida)
- ✓ CVC (cerrado)
- ✓ Multi-expresión (`ka_soft.wav`)
- ✓ Multi-pitch (`ka_c4.wav`)

### Notas importantes
- Caracteres especiales como <code>カ゜</code> y <code>キ゜</code> no se convierten (no tienen equivalente en hiragana)
- Diccionario basado en el `oto.ini` real de **Defoko (uta)**
- Haz una copia de seguridad de tu voicebank antes de usarlo ⚠️

### ✨ ¿Qué hay nuevo en v2.0?
- ✅ **Audio sin corrupción** - Los archivos binarios ahora usan compresión STORE (sin pérdida)
- ✅ **Codificación Shift-JIS correcta** - oto.ini ahora siempre preserva caracteres japoneses
- ✅ **Probado con Defoko/Uta** - Verificado 100% preservación de calidad

---

## 🇬🇧 ENGLISH

### What does it do?
Automatically converts UTAU voicebank files between **romaji** and **hiragana**. Works completely offline as a plain HTML file.

### What does it convert?
- 🎵 `.wav` files → `ka.wav` to `か.wav`
- 📊 `.frq` files → `ka_wav.frq` to `か_wav.frq`
- 📝 `oto.ini` → converts both filename **and** alias on each line, preserving Shift-JIS encoding

### How to use
1. Download `UTAU_Converter_v2.0_final.html`
2. Open it by double-clicking in your browser
3. Choose mode: `Romaji → ひらがな` or reverse
4. Drag your voicebank folder into the box or click to select it
5. Press **CONVERT VOICEBANK**
6. Download the ZIP → extract it → replace your folder in `UTAU\voice\`

### What voicebank types are supported?
- ✓ CV (single note)
- ✓ VCV (continuous)
- ✓ CVVC (extended vowel)
- ✓ CVC (closed)
- ✓ Multi-expression (`ka_soft.wav`)
- ✓ Multi-pitch (`ka_c4.wav`)

### Important notes
- Special characters like <code>カ゜</code> and <code>キ゜</code> are not converted (no hiragana equivalent)
- Dictionary based on **Defoko (uta)**'s real `oto.ini`
- Make a backup of your voicebank before using ⚠️

### ✨ What's new in v2.0?
- ✅ **Audio corruption fixed** - Binary files now use STORE compression (no data loss)
- ✅ **Correct Shift-JIS encoding** - oto.ini now always preserves Japanese characters
- ✅ **Tested with Defoko/Uta** - Verified 100% quality preservation

---

## 🇯🇵 日本語

### 何をするツール？
UTAUの音源ファイルを**ローマ字**と**ひらがな**の間で自動変換するツールです。HTMLファイル一つで動作し、インターネット不要です。

### 変換できるもの
- 🎵 `.wav` ファイル → `ka.wav` → `か.wav`
- 📊 `.frq` ファイル → `ka_wav.frq` → `か_wav.frq`
- 📝 `oto.ini` → 各行のファイル名**とエイリアス**を変換（Shift-JIS対応）

### 使い方
1. `UTAU_Converter_v2.0_final.html` をダウンロード
2. ブラウザでダブルクリックして開く
3. モードを選択：`ローマ字 → ひらがな` またはその逆
4. 音源フォルダをドラッグするかクリックして選択
5. **CONVERT VOICEBANK** ボタンを押す
6. ZIPをダウンロード → 展開 → `UTAU\voice\` のフォルダと差し替え

### どの種類の音源に対応していますか？
- ✓ CV（単音）
- ✓ VCV（連続音）
- ✓ CVVC（拡張音）
- ✓ CVC（閉鎖音）
- ✓ 多表現（`ka_soft.wav`など）
- ✓ 多ピッチ（`ka_c4.wav`など）

### 注意事項
- <code>カ゜</code> や <code>キ゜</code> などの特殊文字は変換されません（ひらがなに対応する文字がないため）
- 辞書は **Defoko（uta）** の実際の `oto.ini` を基に作成
- 使用前に音源のバックアップを取ることをお勧めします ⚠️

### ✨ v2.0の新機能
- ✅ **音声破損を修正** - バイナリファイルはSTORE圧縮を使用（データ損失なし）
- ✅ **正しいShift-JIS エンコード** - oto.ini は日本語文字を常に保持
- ✅ **Defoko/Utaでテスト済み** - 100%品質保持を確認

---

## 📥 Download / Descarga / ダウンロード

👉 [UTAU_Converter_v2.0_final.html](./UTAU_Converter_v2.0_final.html)

---

## 📚 Documentation / Documentación / ドキュメント

For technical details:
- **CAMBIOS_REALIZADOS.md** - Technical changes (Español)
- **TECHNICAL_DOCUMENTATION.md** - Full technical docs (Multi-language)
- **GUIA_DE_USO.md** - User guide (4 languages)

---

## 👤 Créditos / Credits / クレジット

Made by **[@Vee_cxvi](https://twitter.com/Vee_cxvi)** · Artist & UTAU user  
Built exploring with **Claude (Anthropic)**  
Original tool by **DeepSeek**  
Licensed under **GPL-3.0** — free to use, modify and share with credit ✦

---

**Version 2.0 | 2026-03-22 | ✅ Production Ready**
