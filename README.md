<div align="center">

<img src="docs/logo.png" width="96" alt="Rheadric Macro logo">

# Rheadric Macro v0.1.0-alpha

**Record your keyboard and mouse once, play it back with any key.**

Keys, mouse buttons, the wheel and every mouse movement down to the pixel, from every keyboard and mouse plugged in.
Bind each recording to a key or a mouse button: play it a set number of times, repeat it while you hold the key, or
loop it until you press again.

**English** · [Türkçe](#turkce)

<a href="https://github.com/rheadricc/RheadricMacro/releases/download/v0.1.0-alpha/Rheadric-Macro-v0.1.0-alpha-win64.zip"><img height="40" alt="Download Rheadric Macro 0.1.0-alpha for Windows" src="https://img.shields.io/badge/Download-v0.1.0--alpha%20%7C%20Windows%2010%20%2F%2011-2ea44f?style=for-the-badge"></a>

![No install](https://img.shields.io/badge/install-none%20needed-lightgrey?style=flat-square)
![No .NET needed](https://img.shields.io/badge/.NET%20runtime-not%20needed-lightgrey?style=flat-square)
![Offline](https://img.shields.io/badge/network-none-lightgrey?style=flat-square)
![Interface: Turkish](https://img.shields.io/badge/interface-T%C3%BCrk%C3%A7e-lightgrey?style=flat-square)

![Main window: a macro bound to mouse button X1, looping until pressed again](docs/screenshots/main.png)

</div>

<a name="english"></a>

## Contents

[Download](#download) · [Requirements](#requirements) · [What it does](#what-it-does) · [How to use it](#how-to-use-it) ·
[Repeat modes](#repeat-modes) · [Editor](#editor) · [Good to know](#good-to-know) · [Command line](#command-line) ·
[Uninstall](#uninstall) · [FAQ](#faq) · [Privacy](#privacy) · [License](#license)

> **Early version.** 0.1.0-alpha is the first release. The interface is in Turkish for now; this page names every
> button in Turkish with its English meaning.

---

## Download

The green **Download** button above gives
[`Rheadric-Macro-v0.1.0-alpha-win64.zip`](https://github.com/rheadricc/RheadricMacro/releases/download/v0.1.0-alpha/Rheadric-Macro-v0.1.0-alpha-win64.zip) (~13.3 MB).
The same files are right here in this repository (green **`<> Code`** button → **Download ZIP**).

1. **Extract it** (right-click → *Extract All…*) into a folder of its own and keep it somewhere permanent.
2. Double-click `RheadricMacro.exe`. Keep the four files together: the exe and the three DLLs next to it are the
   renderer (`libSkiaSharp.dll`, `libHarfBuzzSharp.dll`, `av_libglesv2.dll`).

Nothing is installed. Older versions and release notes: [Releases](https://github.com/rheadricc/RheadricMacro/releases).

> **Windows SmartScreen warning?** The exe is not digitally signed yet, so Windows shows
> *"Windows protected your PC"* on first run. Click **More info → Run anyway**.

---

## Requirements

| | |
|---|---|
| **Windows 10 or 11, 64-bit** | Required. |
| **Nothing else** | No installer, no .NET runtime, no Visual C++ redistributable: it's a native Windows program. |
| **Administrator permission** | Windows asks every time the app starts. Without it Windows doesn't let a program send keys or clicks to windows that run as administrator (Task Manager, installers, many games and launchers), and a macro would stop half-way there. |

---

## What it does

| | |
|---|---|
| ⏺️ **Records everything** | Every key on every keyboard (AltGr, numpad and media keys included), the left, right, middle and two side mouse buttons, the vertical and horizontal wheel, and mouse movement both as cursor position (physical pixels across all monitors) and as raw movement for games that lock the cursor |
| ▶️ **Plays it back** | Real input with the recorded timing, at 0.25× to 4× speed; a high-resolution timer keeps the gaps to about a millisecond |
| ⌨️ **Any key as trigger** | Each macro gets its own trigger: any keyboard key or mouse button (middle, side buttons X1 / X2), alone or with Ctrl / Alt / Shift / Win. Left and right click only with a modifier, so a normal click never starts a macro |
| 🔁 **Three repeat modes** | Press once → play N times · hold → repeat while held, with a gap you set · press once → loop until you press again ([details](#repeat-modes)) |
| ✏️ **Editor** | Every step in a list: delete, move, trim the start or the end, change the waits, thin out mouse movement; undo and redo |
| 🪶 **Small files** | Mouse movement is sampled at 250 per second by default (all, 250, 125 or 60); a click always keeps the cursor position right before it |
| ⏱️ **Long pauses** | "Uzun beklemeler" (long waits) caps every pause at playback without touching the recording |
| 🛑 **Safe stops** | Stopping releases every key and button the macro was holding; the app's own input is marked and never recorded again |
| 📌 **Tray** | Closing the window keeps it running in the tray: start/stop recording, play any macro, stop, exit |

| Settings | Editor |
|---|---|
| ![Settings: global keys, mouse sampling, beeps, tray](docs/screenshots/settings.png) | ![Editor: steps with their time and wait](docs/screenshots/editor.png) |

---

## How to use it

1. **Record**: press **F9** (or **Kaydet**, "Record", in the window). Do what you want recorded. Press **F9** again
   to stop. The recording is added to the list as "Kayıt <date time>"; click its name to rename it.
2. **Play**: select it and press **F10** (or **Oynat**, "Play"). **F10** again stops it.
3. **Give it its own key**: under **TETİK** ("trigger") click the box and press a key or a mouse button, with
   modifiers if you like. **Kaldır** removes it. The trigger is swallowed by default (the app in front doesn't get it);
   tick **Tuş öndeki uygulamaya da gitsin** to let it through too.
4. **Pick how it repeats** under **OYNATMA → Tekrar** ([Repeat modes](#repeat-modes)), and how the mouse plays:
   - **İmleç konumu** (cursor position): the cursor goes to the same pixels. For the desktop and windows.
   - **Ham hareket** (raw movement): the same mouse motion, relative. For games that lock the cursor (3D cameras).
   - **Hareket yok** (no movement): keys and clicks only, wherever the cursor is.
5. **Hız** ("speed"): 0.25× to 4×.
6. **Ayarlar** ("Settings"): the three global keys (record **F9**, play/stop **F10**, loop on/off **F8**), any of them
   can be another key or mouse button; mouse sampling; beeps; keep running in the tray; open the macro folder.

The bar at the bottom always says what's happening: ready, recording (with the time so far), playing (round n of N).

---

## Repeat modes

| **Tekrar** | What the trigger does |
|---|---|
| **Bir kez bas → belirli sayıda oynat** (press once → play N times) | One press plays the macro N times (1 – 99,999) back to back. Pressing again before it's done stops it. |
| **Basılı tuttukça tekrarla** (repeat while held) | Plays as long as you hold the trigger, with the gap you set between rounds (in ms). Let go and it finishes the round it's in, then stops. Played from the window or the tray it runs once. |
| **Bir kez bas → tekrar basana kadar döngü** (press once → loop until pressed again) | One press starts it, it loops until you press the trigger again (or **F10**, or **Durdur** in the tray). |

**F8** switches the selected macro between "N times" and "loop until pressed again"; pressed during playback it
changes the run that's going on: a loop finishes at the end of its round, a counted run keeps going until stopped.

A round lasts as long as the recording, including the pause between the last action and the moment you stopped
recording, so loops come at the same rhythm you recorded. The editor's **Tur sonu bekleme** ("pause at the end of a
round") changes it.

---

## Editor

**✎ Düzenle** ("Edit") opens the macro as a list of steps with their time and the wait before them. Mouse movement
between two actions is one row.

- **Sil** (Del): deletes the selected rows and the waits before them, so the rest moves up in time.
- **↑ / ↓**: moves a row; the waits stay where they are.
- **Öncesini kırp / Sonrasını kırp**: removes everything before / after the selection.
- **Seçilenlerden önceki bekleme**: sets the wait before every selected row at once.
- **Tur sonu bekleme**: the pause at the end of each round.
- **Fare hareketini seyrelt**: thins mouse movement to 250, 125 or 60 per second. The position before every click
  stays, and raw movement keeps its exact total.
- **↶ Geri al / ↷ Yinele** (Ctrl+Z / Ctrl+Y). **Kaydet** saves, **Vazgeç** discards.

---

## Good to know

- **Online games.** Many online games forbid macros, and anti-cheat software may block input that a program sends or
  act against the account. Rheadric Macro uses the standard Windows input APIs only, makes no attempt to hide that,
  and won't help get around anti-cheat. Check a game's rules before you use it there.
- **What gets recorded is plain text.** A recording holds every key you pressed, passwords included, in a readable file
  under `%APPDATA%\RheadricMacro\macros`. Don't type passwords while recording, and look inside a macro file before you
  share it. The app says so once, on first start.
- **Cursor positions are screen pixels.** A macro recorded with another monitor layout or resolution clicks somewhere
  else; the app warns you when the screen changed since the recording.
- **Exclusive full-screen games** may ignore position-based mouse input: use **Ham hareket** for those.
- **The trigger keys stay away from the recording.** Pressing the record key to stop, or clicking Stop in the window or
  the tray, is cut from the end of the recording.
- **Modifier keys and triggers.** When a trigger has Ctrl, Alt, Shift or Win, the app lets go of them for the macro, so
  Ctrl+F13 playing "q" types q and not Ctrl+Q.

---

## Command line

```text
RheadricMacro.exe --tepside      start in the tray (no window)
RheadricMacro.exe --cik          close the running app cleanly (also --exit)
RheadricMacro.exe --oz-test      self-test of recording and playback (presses F24, moves the cursor and puts it back);
                                 report in %APPDATA%\RheadricMacro\oz-test.txt, exit code 0 when it passed
```

Starting it again while it runs brings the window to the front.

---

## Uninstall

1. Tray icon → **Çıkış** ("Exit").
2. Delete the folder you extracted it to.
3. Delete `%APPDATA%\RheadricMacro` (your macros and settings) if you don't want them any more.

The app writes nothing else: no registry entries, services, drivers or scheduled tasks.

---

## FAQ

**Can it tell two keyboards apart?**
Not yet: it records from every keyboard and mouse, and a trigger fires from any of them.

**My mouse has more than five buttons.**
Windows sees only left, right, middle and the two side buttons. Extra buttons usually send a keyboard key, set in the
mouse's own software: assign that key as the trigger.

**Where are my macros?**
`%APPDATA%\RheadricMacro\macros`, one JSON file per macro, one step per line (**Ayarlar → Makro klasörünü aç**).
Deleting a macro in the app moves its file to the Recycle Bin.

**Does it start with Windows?**
Not in this version.

**Something went wrong.**
Errors go to `%APPDATA%\RheadricMacro\crash.log`. [Open an issue](https://github.com/rheadricc/RheadricMacro/issues) with what you
did; don't attach macro files that hold anything private.

---

## Privacy

The app makes **no network connections**: no account, no telemetry, no update check. Recordings and settings stay in
`%APPDATA%\RheadricMacro` on your PC.

## License

Free for personal, non-commercial use; see [LICENSE.txt](LICENSE.txt). Third-party components:
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). © 2026 Batuhan Çakır (Rheadric).

---

<a name="turkce"></a>

<div align="center">

# Türkçe

**Klavyeni ve fareni bir kez kaydet, istediğin tuşla oynat.**

[English](#english) · **Türkçe**

</div>

> **İlk sürüm.** 0.1.0-alpha ilk yayın; arayüz şimdilik yalnız Türkçe.

## İndirme

Yukarıdaki yeşil **Download** düğmesi
[`Rheadric-Macro-v0.1.0-alpha-win64.zip`](https://github.com/rheadricc/RheadricMacro/releases/download/v0.1.0-alpha/Rheadric-Macro-v0.1.0-alpha-win64.zip)'i
(~13.3 MB) indirir. Aynı dosyalar bu reponun kökünde de var (yeşil **`<> Code`** → **Download ZIP**).

1. Zip'i kendine ait bir klasöre **çıkar** (sağ tık → *Tümünü Ayıkla…*), kalıcı bir yerde tut.
2. `RheadricMacro.exe`'ye çift tıkla. Dört dosya bir arada kalmalı: yanındaki üç DLL çizim motoru.

Kurulum yok. Eski sürümler ve notlar: [Releases](https://github.com/rheadricc/RheadricMacro/releases).

> **SmartScreen uyarısı mı?** Exe henüz dijital imzalı değil; ilk açılışta *"Windows bilgisayarınızı korudu"* çıkar.
> **Ek bilgi → Yine de çalıştır**.

## Gereksinimler

- **Windows 10 ya da 11, 64 bit.** Başka bir şey gerekmez (.NET, Visual C++ yok).
- **Yönetici izni:** her açılışta Windows sorar. İzin olmadan Windows, yönetici olarak çalışan pencerelere (Görev
  Yöneticisi, kurulum programları, birçok oyun ve başlatıcı) başka programın tuş ve tık göndermesine izin vermez; makro
  orada yarıda kalırdı.

## Neler yapar

- **Her şeyi kaydeder:** takılı her klavyenin her tuşu (AltGr, numpad, medya tuşları dahil), sol, sağ, orta ve iki yan
  fare tuşu, dikey ve yatay tekerlek, fare hareketi hem imleç konumu (tüm ekranlarda fiziksel piksel) hem ham hareket
  olarak (imleci kilitleyen oyunlar için).
- **Aynı zamanlamayla oynatır:** gerçek girdi, 0,25× – 4× hız; yüksek çözünürlüklü zamanlayıcıyla ~1 ms hassasiyet.
- **Her makroya ayrı tetik:** herhangi bir klavye tuşu ya da fare tuşu (orta, yan tuşlar X1 / X2), tek başına ya da
  Ctrl / Alt / Shift / Win ile. Sol ve sağ tık yalnız bir değiştiriciyle atanır; normal tık makro başlatmasın.
- **Üç tekrar biçimi:** bir kez bas → N kez · basılı tuttukça tekrarla (turlar arası bekleme ms) · bir kez bas → tekrar
  basana kadar döngü.
- **Düzenleyici:** adımları sil, taşı, baştan/sondan kırp, beklemeleri değiştir, fare hareketini seyrelt; geri al/yinele.
- **Küçük dosya:** fare hareketi varsayılan saniyede 250 örnek (hepsi / 250 / 125 / 60); tıktan önceki konum hep korunur.
- **Uzun beklemeler:** oynatırken her beklemeyi bir üst sınıra indirir, kayıt değişmez.
- **Güvenli durdurma:** durdurunca makronun basılı tuttuğu her tuş bırakılır; uygulamanın kendi gönderdiği girdi
  işaretlidir, yeniden kaydedilmez.
- **Tepsi:** pencereyi kapatınca tepside çalışır: kayıt, makro oynatma, durdurma, çıkış.

## Kullanım

1. **Kayıt:** **F9** (ya da **Kaydet**). Yapacaklarını yap, bitirmek için yine **F9**. Kayıt listeye "Kayıt <tarih saat>"
   adıyla girer; adı tıklayıp değiştir.
2. **Oynat:** seç, **F10** (ya da **Oynat**). Yine **F10** durdurur.
3. **Kendi tuşu:** **TETİK** kutusuna tıkla, bir tuşa ya da fare tuşuna bas (istersen Ctrl/Alt/Shift/Win ile).
   **Kaldır** siler. Tetik varsayılan olarak yutulur (öndeki uygulamaya gitmez); **Tuş öndeki uygulamaya da gitsin**
   işaretlenirse o da alır.
4. **Tekrar** biçimini ve **Fare hareketi**ni seç: **İmleç konumu** (masaüstü, pencereler), **Ham hareket** (imleci
   kilitleyen oyunlar), **Hareket yok** (yalnız tuş ve tık).
5. **Ayarlar:** üç genel tuş (kayıt **F9**, oynat/durdur **F10**, döngü aç/kapa **F8**; hepsi başka bir tuş ya da fare
   tuşu olabilir), fare örnekleme, bip sesleri, tepside çalışma, makro klasörü.

| Tekrar | Tetik ne yapar |
|---|---|
| **Bir kez bas → belirli sayıda oynat** | Bir basış makroyu N kez (1 – 99.999) art arda oynatır. Bitmeden yine basarsan durur. |
| **Basılı tuttukça tekrarla** | Tuttuğun sürece, turlar arasında verdiğin ms kadar bekleyerek oynar. Bırakınca içindeki turu bitirip durur. Pencereden ya da tepsiden bir kez oynar. |
| **Bir kez bas → tekrar basana kadar döngü** | Bir basışla başlar, tetiğe (ya da **F10**'a, tepside **Durdur**'a) yeniden basana kadar döner. |

**F8** seçili makroyu "N kez" ile "tekrar basana kadar döngü" arasında değiştirir; oynatma sürerken basılırsa o
oynatmayı değiştirir. Bir tur kayıt kadar sürer (son hareketten kaydı bitirdiğin ana kadarki bekleme dahil); düzenleyicideki
**Tur sonu bekleme** bunu değiştirir.

## Bilmekte fayda var

- **Çevrim içi oyunlar:** birçoğu makroyu yasaklar; hile koruması program girdisini engelleyebilir ya da hesaba işlem
  yapabilir. Rheadric Macro yalnız standart Windows girdi API'lerini kullanır, bunu gizlemeye çalışmaz ve hile
  korumasını aşmaya yardım etmez. Kullanmadan önce oyunun kurallarına bak.
- **Kayıt düz metindir:** bastığın her tuş (şifreler dahil) `%APPDATA%\RheadricMacro\macros` altında okunabilir bir
  dosyada durur. Kayıt sırasında şifre yazma, makro dosyasını paylaşmadan önce içine bak.
- **İmleç konumu ekran pikselidir:** başka ekran düzeni ya da çözünürlükte kaydedilen makro başka yere tıklar; ekran
  değiştiyse uygulama uyarır.
- **Tam ekran (exclusive) oyunlar** konum tabanlı fare girdisini yok sayabilir: onlarda **Ham hareket** kullan.
- Kaydı bitiren tuş ya da pencerede/tepside bitir tıkı kayda girmez. Tetikte Ctrl/Alt/Shift/Win varsa uygulama onları
  makro için bırakır: Ctrl+F13 "q" yazan makroda q yazar, Ctrl+Q değil.

## Komut satırı

```text
RheadricMacro.exe --tepside      tepside başlat (pencere açılmaz)
RheadricMacro.exe --cik          çalışan uygulamayı düzgünce kapat (--exit de olur)
RheadricMacro.exe --oz-test      kayıt ve oynatma öz-testi (F24 basar, imleci oynatıp geri koyar);
                                 rapor %APPDATA%\RheadricMacro\oz-test.txt, geçerse çıkış kodu 0
```

## Kaldırma

Tepsi simgesi → **Çıkış**, sonra klasörü sil. Makrolar ve ayarlar `%APPDATA%\RheadricMacro`'da; istemiyorsan onu da sil.
Başka hiçbir şey yazmaz: kayıt defteri, hizmet, sürücü ya da zamanlanmış görev yok.

## SSS

- **İki klavyeyi ayırt eder mi?** Henüz hayır: her klavye ve fareden kaydeder, tetik hangisinden gelirse çalışır.
- **Faremde beşten fazla tuş var.** Windows yalnız sol, sağ, orta ve iki yan tuşu görür; fazlası genelde farenin kendi
  yazılımında bir klavye tuşuna atanır. O tuşu tetik yap.
- **Windows ile başlar mı?** Bu sürümde hayır.
- **Bir şey ters gitti.** Hatalar `%APPDATA%\RheadricMacro\crash.log`'a yazılır. [Issue aç](https://github.com/rheadricc/RheadricMacro/issues);
  özel bir şey içeren makro dosyası ekleme.

## Gizlilik

Uygulama **hiçbir ağ bağlantısı kurmaz**: hesap, telemetri, güncelleme denetimi yok. Kayıtlar ve ayarlar bilgisayarında,
`%APPDATA%\RheadricMacro` altında kalır.

## Lisans

Kişisel, ticari olmayan kullanım için ücretsiz; bkz. [LICENSE.txt](LICENSE.txt). Üçüncü taraf bileşenler:
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). © 2026 Batuhan Çakır (Rheadric).
