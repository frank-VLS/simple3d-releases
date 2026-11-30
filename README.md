<p align="center">
  <img src="images/logo.png" width="96" alt="Simple3D logo">
</p>

<h1 align="center">Simple3D</h1>

<p align="center">
  Free and fast 3D design for 3D printing.<br>
  Runs on your computer, works offline, no account needed.
</p>

<p align="center">
  <a href="https://github.com/frank-VLS/simple3d-releases/releases/latest/download/simple3d-windows-x86_64.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-0969da?style=for-the-badge" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://github.com/frank-VLS/simple3d-releases/releases/latest/download/simple3d-linux-x86_64"><img src="https://img.shields.io/badge/Download%20for%20Linux-555?style=for-the-badge" alt="Download for Linux"></a>
</p>

![Simple3D with a few shapes on the workplane](images/main.png)

## Why Simple3D

- **Fast.** Grouping shapes never freezes the app: the result is computed in the background while you keep working.
- **No quality loss.** Shapes keep their full detail when you group them, so curves stay smooth in the STL you print.
- **Yours.** No account, no internet connection needed, and your designs stay on your computer.
- **Free.** It also keeps itself up to date.

## What you can do

- Build with basic shapes: box, cylinder, sphere, cone, pyramid, wedge and torus.
- Make any shape a **solid** or a **hole**, then group them into one part.
- Draw an outline and extrude it, or draw a profile and spin it into a round part.
- **Round** or **chamfer** any edge.
- **Push or pull** any flat face to make a part thicker, taller or deeper.
- Line objects up with **Align**, and space them evenly in a row or around a circle with **Distribute**.
- Import STL models and SVG drawings, then export an STL for your slicer.
- Undo and redo, and save your designs as project files to reopen later.

![Rounding and chamfering the edges of a box](images/edges.png)

![Pulling the top face of a part up by 6 mm](images/push-pull.png)

## Get started on Windows

There is nothing to install: Simple3D is a single program file.

1. Click **Download for Windows** above.
2. Your browser may say the file "isn't commonly downloaded". It warns about every new program that few people have downloaded yet. Keep the file:
   - **Edge:** open the downloads list (Ctrl+J), click **⋯** next to the file, then **Keep**, then **Show more** and **Keep anyway**.
   - **Chrome:** open the downloads list (Ctrl+J) and click **Keep** (or **Download unverified file**).
   - **Firefox:** right-click the file in the downloads list and choose **Allow download**.
3. Move the file out of Downloads to a place you will keep it, such as your Desktop or a folder in Documents. Don't put it in Program Files: Simple3D could no longer update itself there.
4. Double-click it. The first time, Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.

Tip: right-click the file and choose **Pin to taskbar** to open it in one click.

## Get started on Linux

Download the Linux version, then in a terminal, from the folder you downloaded it to:

```sh
chmod +x simple3d-linux-x86_64
./simple3d-linux-x86_64 --install
```

Simple3D is now in your applications menu, and the downloaded file can be deleted. `simple3d --uninstall` removes it again; your designs are kept.

## Updates

Each time Simple3D opens, it checks whether a newer version exists. If one does, it tells you what changed and asks before installing anything. Click **Install**, then **Restart now**, or **Later** to keep working. This check is the only thing Simple3D does online.

## Requirements

- Windows 10 or 11 (64-bit), or 64-bit Linux.
- A graphics driver that is reasonably up to date.

Earlier versions are listed on the [Releases](https://github.com/frank-VLS/simple3d-releases/releases) page.
