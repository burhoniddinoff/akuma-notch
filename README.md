# Akuma Notch

A notch, a dock and desktop widgets for Windows in one program: music with synced lyrics, a Today page, clipboard history, text read from pictures, window snapping, drawing on screenshots, weather and wallpapers.

<p><img src="docs/demo.webp" width="100%" alt="Short recording: the notch opens on the Today page, then music, calendar and files; the lyrics line in the closed notch; wallpapers; the desktop with a large date and widgets; the dock"></p>

<p align="center">
<a href="https://github.com/burhoniddinoff/akuma-notch/raw/main/docs/akuma-notch.mp4">Full video, 50 s</a> &nbsp;·&nbsp;
<a href="#what-goes-to-the-internet">What goes to the internet</a> &nbsp;·&nbsp;
<a href="#ozbekcha">O'zbekcha</a>
</p>

Windows 10 (2004) or later, 64-bit. The interface is in Uzbek. The program is still in development and is not available for download yet. This repository holds its description, pictures and a video, without the source code. All pictures use sample data.

## Notch

A small black island at the top centre of the screen. It shows the weather and the clock, or the cover and an equalizer while music plays. Push the mouse against the top edge or press `Ctrl + Alt + N` and it opens.

<p><img src="docs/today.png" width="632" alt="The Today page: the current song, a running timer, today's events and notes, the last five copies"></p>

| Page | What it is for |
|---|---|
| **Today** | The current song, a timer, today's events and notes, the last five copies |
| **Music** | Whatever is playing on the computer, with lyrics in time with the song |
| **Calendar** | Events from an iCal link, a button to join the online meeting, a timer and a stopwatch |
| **Quick settings** | Volume of every app and the device it plays on, brightness, Wi-Fi, Bluetooth, keep awake |
| **Shelf** | Files, text and pictures dropped on the notch wait here. Also recent downloads, zip, sending to a phone that has LocalSend |
| **Clipboard** | The last 30 copies, with search. A pinned text stays after a restart. A picture can be turned into text or drawn on |
| **Notes** | A short list with reminders |
| **Claude Code** | What each session is doing and how much of the limit is left |
| **Wallpapers** | Pictures from a folder you choose: one click to change, or a new one every morning |

<p><img src="docs/lyrics.png" width="662" alt="Above, the closed notch with the current line of the song. Below, the Music page with the current and the next line"></p>

<p><img src="docs/wallpapers.webp" width="662" alt="Recording: a picture is clicked on the Wallpapers page and the desktop behind it changes"></p>

## Text from the screen, pictures and PDFs

Press `Ctrl + Alt + M` and select a part of the screen, or right click a picture or a PDF on the shelf. A table goes to Excel with its columns. Sums are checked, and cells that do not add up or were hard to read turn yellow. It reads Russian, English and Uzbek in Latin script. Everything happens on the computer itself, with the recognition built into Windows, so Windows needs its Russian or English language installed.

<p><img src="docs/pdf.png" width="820" alt="Three steps: a two-page PDF, the menu item that reads its text, one table in Excel made from both pages"></p>

## Dock

Pinned and open apps, folders with previews of their newest files, the Recycle Bin, tray icons, keyboard language, network, sound and the clock. A file dropped on an icon opens in that app. The dock is off at first. While it is on, the Windows taskbar hides, and it comes back when the dock is turned off. It has four sizes, can hide by itself and opens a full-screen grid of all apps.

<p><img src="docs/dock.webp" width="820" alt="Recording: icons grow under the mouse"></p>

<p><img src="docs/dock-folder.png" width="820" alt="The Downloads folder opened above the dock: the 12 newest files with previews"></p>

Pull the preview of a window from the dock onto the screen and it takes its place: a half, a quarter, the whole screen, the centre at its own size, or another monitor. A frame shows where it will land.

<p><img src="docs/snap.jpg" width="820" alt="The preview of a window is dragged to the right, a frame with the words Right half shows where it will land"></p>

The dock can also split into separate pieces, with the weather and the current song next to the clock.

<p><img src="docs/dock-pieces.jpg" width="820" alt="The dock split into pieces: apps, tray, weather with the clock, the current song"></p>

## Desktop

A large date finds the empty part of the wallpaper and a colour that fits it, in ten styles. Glass widgets show the clock, the month, the weather for five days with air quality, and the load of the computer.

<p><img src="docs/desktop.jpg" width="820" alt="The whole desktop: a large weekday and date, the dock below, widgets on the right"></p>

<p><img src="docs/date.jpg" width="820" alt="The large date on six wallpapers in different styles"></p>

Every widget can have its own place, and there are six ready looks.

<p><img src="docs/widgets.jpg" width="820" alt="Widgets placed separately around the screen, below them the six ready looks"></p>

The lock screen can follow the wallpaper too, in five looks. The mouse cursor comes in black, white or a colour from the wallpaper, in three sizes, and your own cursor returns when the program closes.

<p><img src="docs/lock-screen.jpg" width="820" alt="Five looks of the lock screen on a light and on a dark picture"></p>

## Short messages

Volume, Caps Lock, a new song, headphones and their battery, a finished download, a lost connection. A new screenshot stays in the notch for five seconds and can be dragged straight into a chat. The pen on it opens a window for drawing: an arrow, a frame, a freehand line, and a blur that cannot be read back.

<p><img src="docs/messages.webp" width="500" alt="Recording: volume, Caps Lock, a new song and headphones appear in the notch one after another"></p>

<p><img src="docs/screenshot.webp" width="640" alt="Recording: a screenshot is taken, its small picture appears in the notch and is dragged into a chat"></p>

<p><img src="docs/markup.jpg" width="640" alt="Drawing on a screenshot: a frame around a row, an arrow, a blurred sum and a green line"></p>

## Settings

Seven sections and a search over all of them. Every change applies at once.

<p><img src="docs/settings.png" width="784" alt="Settings window: search and seven sections on the left, the Desktop section on the right"></p>

## What goes to the internet

| What | Where | When |
|---|---|---|
| Coordinates of the city you choose | [Open-Meteo](https://open-meteo.com), weather and air quality | Every half hour while the weather is on |
| Title and artist of the song | [LRCLIB](https://lrclib.net), lyrics | Only if lyrics are turned on, they are off at first |
| A request for the calendar | The iCal link you add | Every 15 minutes while a calendar is connected |
| The file, text or link you pick | Your own phone, inside the local network | Only when you send it |

Nothing else is sent. There is no account. Clipboard history, notifications, text from pictures and the count of used features stay on the computer.

## Built with

C#, WPF and .NET 10, without third-party packages. Weather data by [Open-Meteo](https://open-meteo.com).

## O'zbekcha

Windows uchun notch, dock va ish stoli vidjetlari bitta dasturda. Oynalari o'zbekcha. Dastur ustida ish davom etyapti, hozircha yuklab olishga qo'yilmagan: bu yerda faqat ta'rifi, rasmlari va videosi turibdi.

Notchni ochish: sichqonchani ekranning tepa chetiga tirang yoki `Ctrl + Alt + N`. Ekrandan matn olish: `Ctrl + Alt + M`. Dockdagi oyna rasmini ekranga tortsangiz, oyna ekranning yarmiga, choragiga yoki butun ekranga joylashadi. Skrinshot xabaridagi qalam bilan rasmga strelka va ramka chizasiz, kerakmas joyini xiralashtirasiz. Dock va katta sana boshida o'chiq turadi, sozlamalardan yoqiladi.
