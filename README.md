# JustBeLocal

Handwritten notes from a Neo smartpen, on your own phone and computer and nowhere else. No account, no cloud.

**[Download the newest version](https://github.com/plpetkov-tech/JustBeLocal-releases/releases/latest)** for Android, Linux and macOS. For Windows, take [version 0.2.1](https://github.com/plpetkov-tech/JustBeLocal-releases/releases/tag/v0.2.1); see [what works where](#what-works-where).

![The phone app: notebooks, a printed page with notes on it, and copying to a computer](pictures/phone.png)

You write on Ncode paper. Your phone or your computer receives the ink over Bluetooth and keeps it encrypted. If you use both, they share the same notes over your own Wi-Fi. On either you can rename, export and send pages, and turn handwriting into text without internet.

## Contents

- [What you need](#what-you-need), [what works where](#what-works-where)
- [Where your notes live](#where-your-notes-live): **read this before you use the pen with two devices**
- [Start in ten minutes](#start-in-ten-minutes)
- [Install](#install): [phone](#phone), [Linux](#linux), [macOS](#macos), [Windows](#windows), [updates](#updates)
- [Use it](#use-it): [write](#write), [what the pen keeps](#what-the-pen-keeps), [one pen, two devices](#one-pen-phone-and-computer), [send pages](#send-or-save-pages), [handwriting to text](#handwriting-to-text), [search and sort](#search-and-sort), [Wi-Fi sync](#wi-fi-sync), [second copy](#keep-a-second-copy), [print paper](#paper-for-the-pen)
- [When something does not work](#when-something-does-not-work)
- [What it protects, and what it does not](#what-it-protects-and-what-it-does-not)

## What you need

| | |
|---|---|
| Pen | **LAMY safari all black ncode** (`NWP-F80`). Tested. Other Neo smartpens that use protocol 2 over Bluetooth LE may work, but nobody has tried them |
| A phone, a computer, or both | Android 12 or later, `arm64`. x86_64 Linux with `bubblewrap`, a Mac with Apple silicon and macOS 11 or later, or x86_64 Windows 10 or 11. For the pen, the computer needs Bluetooth 4.0 or newer; a USB adapter is enough |
| Paper | A notebook with Ncode dots, or [paper that you print](#paper-for-the-pen) |

### What works where

| | Android | Linux | macOS | Windows |
|---|---|---|---|---|
| Newest version | 0.4.0 | 0.4.0 | 0.4.0 | [0.2.1](https://github.com/plpetkov-tech/JustBeLocal-releases/releases/tag/v0.2.1) |
| Read, export, rename, handwriting to text | yes | yes | yes | yes |
| Notes from the phone over Wi-Fi | sends them | yes | yes | yes |
| Pen connected to the device itself | yes | yes | yes, new | not yet |
| Same notes, pen on either device | yes, new | yes, new | yes, new | not yet |
| Print paper for the pen | no | yes | yes | no |

**What has been tried with real devices:** the pen with a Pixel 9, and the pen with a Linux laptop: writing live, fetching stored pages, connecting again and emptying the pen. **Using one pen in turns with a phone and a computer for the same notes** passes its tests with a simulated pen and phone, but nobody has done it with real ones yet. The macOS version is in use on a Mac with an M1 chip, with notes from the phone. **Connecting the pen straight to a Mac** passes its tests there, but nobody has done it with a real pen yet. The Windows version passes its tests on GitHub's machines, and nobody has used it on a real computer yet.

## Where your notes live

Every set of notes has **one home**: the phone or the computer. You choose it when you start.

| You choose | Home of the notes | The pen can be with | The other device |
|---|---|---|---|
| Notes on the **phone**, no computer | phone | the phone | - |
| Notes on the **phone**, and the [computer connected](#wi-fi-sync) to it | phone | the phone **or** the computer | has the same notes |
| **With this computer** | computer | the computer | **does not have these notes** |

**With this computer means without a phone.** What you write into those notes never appears on your phone, even if the same phone and the same pen are beside you. If you want your notes on both devices, start on the phone and connect the computer to it.

**Which notes am I in?** On the first screen of the computer app, notes that live there say **Kept on this computer**. All others come from a phone, and what you write into those goes to the phone. **Close** on the left brings you back to that screen.

### Move notes to the other device

| From | To | How |
|---|---|---|
| Phone | Computer only | On the computer, **Make notes on this computer**, then **Start with a copy of my phone's notes**. From then on the two are separate |
| Computer | A phone without notes | On the computer, **Settings**, **Save a copy…**. Copy the file to the phone, and choose **Restore from file** at the first start of the app. Then [connect the phone](#wi-fi-sync). The computer asks who should keep the notes: choose **The phone** |
| Computer | Another computer | **Save a copy…** there, then **Continue from a saved copy…** on the new one. Stop using the old one, or the two will differ |

Two separate sets of notes cannot be joined into one. To put single pages where you need them, [export them](#send-or-save-pages).

## Start in ten minutes

**With a phone**

1. [Install the app on the phone](#phone), open it, choose **Create new** and set a passphrase. **If you lose both the phone and the passphrase, nobody can recover your notes.**
2. If your pen is connected to another app, disconnect it there first. Then turn the pen on.
3. Choose **Pen**, then **Find pen**, and pick yours. The LAMY pen does not encrypt its connection, so the app asks once. Choose **Allow for this pen**.
4. Write on your notebook. The ink appears on the phone while you write.
5. If you want your notes on a computer too, [install the computer app](#install) and [connect the phone](#wi-fi-sync).

**With a computer and no phone** (Linux or macOS)

1. [Install the computer app](#install), open it, choose **With this computer** and set a passphrase. **If you lose the passphrase, nobody can recover your notes.**
2. If your pen is connected to a phone or another app, disconnect it there first. Then turn the pen on.
3. Choose **Pen** and click yours in the list. If the pen has a password, the app asks for it once.
4. Write on your notebook. The ink appears while you write, and **Notes** follows you to the page that you write on.
5. Your notes are now on one disk only. Open **Settings**, **Keep a second copy in…** and choose a folder on a USB stick or another disk.

## Install

All files are on the [download page](https://github.com/plpetkov-tech/JustBeLocal-releases/releases/latest). `<version>` stands for the number in their names.

### Phone

1. Open `justbelocal-<version>.apk` on the phone and allow your browser or file manager to install it.
2. Open JustBeLocal.

Uninstalling the app deletes the notes on the phone, so make an encrypted copy first: **Copy**, **Make encrypted copy**. On a new phone, choose **Restore from file** at the first start.

### Linux

```
tar xf justbelocal-viewer-<version>-linux-x86_64.tar.gz
cd justbelocal-viewer-<version>-linux-x86_64
./install.sh
```

This installs into `~/.local` and needs no root. Start **JustBeLocal** from the menu, or run `justbelocal`. To get your notes, choose **Phone** and connect it, or copy the `.penvault` file from the phone into `~/PenVault`. To remove the app, run `~/.local/lib/justbelocal/install.sh --uninstall`; your notes stay.

**Ubuntu 24.04** and later block the sandbox that the viewer runs in. Allow it for `bubblewrap` only, with the profile that Ubuntu provides:

```
sudo apt install bubblewrap apparmor-profiles
sudo cp /usr/share/apparmor/extra-profiles/bwrap-userns-restrict /etc/apparmor.d/
sudo apparmor_parser --replace /etc/apparmor.d/bwrap-userns-restrict
```

On Linux the viewer never starts without its sandbox.

### macOS

1. Open `justbelocal-viewer-<version>-macos-arm64.dmg` and drag **JustBeLocal** to **Applications**. Background sync works only from there.
2. Open it from Applications. macOS refuses, because the app is not signed with a paid Apple account. Close the message.
3. Open **System Settings**, **Privacy & Security**, scroll down to the message about JustBeLocal and click **Open Anyway**. This is needed once.

Copy the `.penvault` file from the phone into the folder `PenVault` in your home folder. To remove the app, first choose **Phone**, **Forget phone** and close the window, then move the app to the Trash; your notes stay.

### Windows

1. Unpack `justbelocal-viewer-<version>-windows-x86_64.zip` into a folder that you keep, and open `JustBeLocal.exe` in it.
2. Windows warns about an unknown program, because the app is not signed. Click **More info**, then **Run anyway**.

Copy the `.penvault` file from the phone into the folder `PenVault` in your user folder. To remove the app, delete its folder; your notes stay.

**On macOS and Windows the app runs without a sandbox**, with the same access to your files and network as any other program you start. The part that shows your notes contains no code that opens a network connection, but there the system does not enforce it.

### Updates

JustBeLocal looks for a new version once a day, on every system, and asks before it downloads anything. You can also choose **Settings**, **Updates**, **Check now**, and switch the daily check off there. Android asks once whether JustBeLocal may install apps. On a computer, the new version is installed when you close the window. Your notes stay.

Every new version must carry the signature of the release key. Otherwise it is not installed.

**Version 0.1.0 cannot update itself.** Install the next one by hand, over the old one.

## Use it

### Write

- **With the pen connected,** ink appears while you write.
- **Without a connection,** the pen stores it and hands it over the next time it connects. Nothing need be near.
- **The pen connects by itself** once you have chosen it: on the phone while JustBeLocal is open, on the computer while your notes are open.
- **Colours and line widths:** tap a colour or a width on the card that came with your notebook, then write.
- **Rename and delete:** on the phone, open the menu beside a notebook or in a page. On the computer, right-click a notebook or a page.

![The computer app](pictures/computer.png)

![Choosing the pen on the computer](pictures/pen.png)

### What the pen keeps

| You wrote | Where the ink is |
|---|---|
| while the pen was connected | on that device only. **The pen keeps no copy** |
| without a connection | in the pen, and on every device that has copied it since |

- **Copying does not empty the pen.** When it is half full, JustBeLocal asks **Empty the pen?** It then removes only pages that the device has saved and read back. After **Not now** it waits at least a day before it asks again; until then, **Empty the pen** stays under **Pen**.
- **It also asks when the pen has more pages than it can list,** 128 in one notebook, because new ones might not arrive then.
- **Empty the pen by itself**, under **Pen**, does it without asking when the pen is half full. It is off until you turn it on.
- **Do you keep separate notes on two devices?** Copy from the pen to both before you empty it. What is gone from the pen cannot reach the second one.
- **Set a pen password** under **Pen** if you carry the pen around. Without one, whoever finds it could read what it still stores. If you forget the password, the pen can only be reset, and what only the pen had is lost.

![The question before the pen is emptied](pictures/empty.png)

### One pen, phone and computer

For notes that live on the phone. New in 0.3.0, and [not yet tried with real devices](#what-works-where): keep to one of the two for notes that you cannot afford to lose.

1. Install 0.3.0 or later on both, and [connect the phone](#wi-fi-sync).
2. On the computer, open the notes that came from the phone, with the passphrase of the phone. They do not say **Kept on this computer**.
3. Choose **Pen** and click yours. Everything you write now goes to the phone too.

- **The pen talks to one device at a time.** The first one that finds it gets it. The phone looks for it while JustBeLocal is open there, the computer while your notes are open.
- **Use it here**, on the phone, takes the pen over when the computer has it.
- **What you write at the computer waits there, encrypted, until the phone has it.** That takes seconds if JustBeLocal is open and unlocked on the phone in the same Wi-Fi. Without the phone near, it waits as long as needed, and the window says how much waits.
- **The phone needs version 0.3.0 or later too.** With an older one, the computer shows your notes but takes no ink for them.
- **No phone any more?** **Make notes on this computer** begins with everything that the computer has, also with what still waited for the phone. From then on these are notes of their own.

### Send or save pages

- **Phone:** hold a page, tap others that you want, and choose the share symbol. Pick **PDF** or **Pictures**, then **Send** or **Save**.
- **Computer:** tick pages in the list, then choose **Export**.

These files are not encrypted. Anyone who gets one can read it.

### Handwriting to text

Open a page and choose **Read handwriting**. The first time, the app asks whether it may download the model that reads, 1.6 GB, from Hugging Face. After that it works without internet, and your notes stay on the device. Expect about a minute for a page on a phone and half a minute on a computer.

It reads several languages, also mixed on one page. Check names and numbers: it does make mistakes, more of them on crowded pages. You can correct the text.

The device needs 8 GB of memory. **Settings** shows the model, and **Remove** deletes it.

![Handwriting with its text beside it](pictures/text.png)

### Search and sort

**Search:** the magnifier on the phone, **Find** or `Ctrl F` on the computer. It looks at the names of notebooks, the titles of pages and the text from your handwriting. Capitals and accents do not matter, and several words can stand in any order. Open a result to see the page with the words marked.

A typo is fine too: it still finds the page. Numbers have to match exactly.

It can only look into pages whose handwriting has been read. If some are missing, the search says how many, and **Read them** does all of them one after the other, the newest first. That takes as long as reading each page by itself, so many pages are quicker on the computer. You can stop at any time and go on later. If phone and computer share their notes, both get the texts.

**Sort:** the button above your notebooks changes between **Last edited** and **Name**. It is there as soon as you have two notebooks.

### Wi-Fi sync

Optional. Without it, copy the file over USB.

1. On the computer, open JustBeLocal, choose **Phone** and click **Connect a phone**. It shows three words, valid for two minutes.
2. On the phone, open **Copy**, choose **Connect computer** and type the words.

From then on, the encrypted file arrives in `~/PenVault/phone` while both are on the same network. On macOS, and on Linux with systemd, this also works after you close the window. On Windows, and on Linux without systemd, keep the window open. **Phone**, **Forget phone** ends it. Received files are kept for 31 days, and after that the last one of each month. Files you copied yourself are never touched.

macOS asks whether JustBeLocal may find devices on your local network, and Windows asks about its firewall. Allow both, on Windows for private networks only. You can change the answer later: on macOS in **System Settings**, **Privacy & Security**, **Local Network**, on Windows under **Allow an app through Windows Firewall**.

You can also rename and delete on the computer: right-click a notebook or a page. The phone does the same within seconds if JustBeLocal is open there on the same Wi-Fi, otherwise the next time it is.

**Close** in the bar on the left closes your notes, and the passphrase is needed again. **Delete these notes…**, on the first screen and in **Settings**, removes every copy of them from the computer. The phone keeps its notes, and sends them again while it is connected: use **Phone**, **Forget phone** first if you do not want that.

If the phone does not find a Linux computer, a firewall may be the reason. Allow port **47474**, TCP and UDP, from your own network only. With `ufw`, and your own network range in place of the example:

```
sudo ufw allow from 192.168.1.0/24 to any port 47474
```

With `firewalld`, for the zone that `firewall-cmd --get-active-zones` shows for your Wi-Fi:

```
sudo firewall-cmd --permanent --zone=ZONE --add-port=47474/tcp --add-port=47474/udp
sudo firewall-cmd --reload
```

Guest Wi-Fi often keeps devices apart, and sync cannot work there.

### Keep a second copy

**Notes on the phone:** [connect a computer](#wi-fi-sync), or make a file with **Copy**, **Make encrypted copy** and copy it away over USB.

**Notes on the computer** are on one disk only, until you do one of these in **Settings**:

- **Keep a second copy in…** asks for a folder once, for example on a USB stick, and copies your notes there by itself. If the stick is missing, it waits for it.
- **Save a copy…** writes one file now, where you want it.

All copies are encrypted and open with your passphrase, on every phone and computer with JustBeLocal. Do not let a cloud or sync program share the folder `~/PenVault` between two computers. Give it the folder of the second copy instead.

### Paper for the pen

With an **Epson inkjet printer** on Linux or macOS you can print paper that the pen reads. It was measured with one printer, an L3270, and one pen, a LAMY safari ncode, which reads it nearly as well as a bought notebook. Other printers are untested.

1. Open JustBeLocal, choose **Print** and click a design. There are 15: lined, grid, dots, music, meeting minutes and more. You see every sheet before it is printed.
2. Choose how much, and click **Print**. Let the ink dry for a minute.

**Write on your own document.** You can print a PDF, a JPEG or a PNG on such paper, for example the first page of a newspaper. What you write on it appears on the original page in your notes, in its own colours and without the dots, ready to export or send.

1. Open your notes, then **Print** and **Choose a file**. Or run `justbelocal print FILE`, or open the file with JustBeLocal from your file manager.
2. Look at the preview, and click **Print**. The paper shows the document in light grey, because the pen must see the dots through the ink.
3. Open the app on your phone in the same Wi-Fi, so that it knows the page, and write.

JustBeLocal keeps a copy of each document in `~/PenVault/documents`, which is not encrypted. **Remove from this list** deletes it. The paper for documents has 50 different pages. After that, the oldest ones are used again.

NeoLAB also offers the designs as [PDFs](https://neolab.net/en/customer/ncode-pdf). Do not print those with another program on an inkjet printer: the pen could not read those sheets in our tests. NeoLAB recommends a colour laser printer for that. Other Ncode PDFs appear in **Print** when you put them into the folder `PenVault/paper` in your home folder.

Each PDF has 50 different pages. When you print a page a second time, choose **New copy** for it on the phone before you write on the new sheet. Otherwise both sheets end up on one page.

![A document before it is printed on pen paper](pictures/print.png)

## When something does not work

| What you see | What helps |
|---|---|
| The pen is not found | Turn it off and on. Disconnect it in other apps and on your other device, also in Neo Studio, because it talks to one app at a time |
| The pen's light is red | Its battery is at 20% or less. Charge it |
| What I wrote on the computer is not on the phone | The first screen of the computer app says where those notes live. **Kept on this computer** never goes to a phone: see [Where your notes live](#where-your-notes-live). With notes that came from the phone, open JustBeLocal on the phone, unlock it, and be in the same Wi-Fi |
| What I wrote is not on the second device, and the pen is empty | Ink that was written while connected, or removed from the pen, is only where it was copied first |
| The pen is connected to the wrong device | On the computer, **Pen**, **Disconnect**. On the phone, close JustBeLocal, or take the pen over with **Use it here** |
| **Update the app on your phone first** | The phone has a version before 0.3.0. Choose **Settings**, **Check now** there, and open the app once in the same Wi-Fi after the update |
| **This computer has no Bluetooth** | A USB adapter with Bluetooth 4.0 or newer is enough |
| The pen asks for a password | It is the one of the pen, not the passphrase of your notes. Each device asks once |
| **Some of your writing may not have reached this computer** | Compare your last pages with the paper. The link was lost or the computer was too busy for a moment |
| Nothing appears while you write | The paper needs Ncode dots. Paper from another program or printer may be unreadable for the pen |
| The phone does not find the computer | Both must be in the same Wi-Fi, not a guest network. See the firewall commands under [Wi-Fi sync](#wi-fi-sync) |
| Android does not install the file | Allow installing for the app that you opened it with, in Android's settings under **Install unknown apps** |

Anything else: [open an issue](https://github.com/plpetkov-tech/JustBeLocal-releases/issues). It is public, so **never attach notes, `.penvault` files or logs**.

### Check a download

Optional. `SHA256SUMS` shows that the files arrived whole:

```
sha256sum --ignore-missing -c SHA256SUMS
```

On macOS, use `shasum -a 256 <file>`, on Windows `certutil -hashfile <file> SHA256`, and compare the result with the line in `SHA256SUMS`.

## What it protects, and what it does not

| Threat | Protection |
|---|---|
| NeoLAB or another cloud receives notes | No account, server or cloud address exists in the code. The phone app has network permission only for Wi-Fi sync, which sends only the encrypted file, only to the computer you connected, only inside your own network, for the one download that you agree to before handwriting can be read as text, and for updates. This is a rule of our code; Android does not enforce it. The viewer opens no network connection; on Linux its sandbox enforces that, and a separate program without access to your notes does the download. |
| Someone on the same Wi-Fi | TLS 1.3 with keys that both sides remember from connecting. They can see that this phone looks for its computer, which it also does on other Wi-Fi networks while the app is open, and that a transfer happens, when, and about how large it is. While the three words are on the screen, they can also see the computer's name. |
| Phone lost while locked | The database is encrypted. Its key needs your fingerprint or screen lock. |
| Someone copies the encrypted file | They need the passphrase. Argon2id slows down guessing, so choose a long one. |
| Someone knew an old passphrase | Changing it does not protect against someone who has an older file and the old passphrase: they can also open newer files. Delete all older files then. |
| The file is altered or cut short | Every block is authenticated. The viewer refuses the whole file. |
| Someone nearby records Bluetooth | **Not protected with the LAMY pen,** because it does not encrypt its Bluetooth connection, neither with the phone nor with a computer. Someone with the right equipment within a few metres could record what you write, while you write it. The app says so before you connect the pen for the first time. |
| The pen is lost with ink still in it | Only the pen password protects it. How the pen stores ink is unknown. |
| Malware with full control of an unlocked phone or computer | **Not protected.** |

Files you export from the viewer, or send or save from the phone, are not encrypted. For an hour, the phone keeps a copy of what you sent in the app's private storage, so that the other app can finish reading it. It is removed the next time you open JustBeLocal after that. This project does not make any device approved for classified information.

## Licence

JustBeLocal is free software under the [GNU General Public License, version 3](LICENSE), without any warranty. To get the source code of a version, [open an issue](https://github.com/plpetkov-tech/JustBeLocal-releases/issues).

The paper designs in **Print** are made by NeoLAB, remain its property and are used with its permission. They are not covered by the licence of JustBeLocal.

The pen protocol was ported to Kotlin from [NeoLAB's published SDKs](https://github.com/NeoSmartpen), Copyright (c) NeoLAB Convergence Inc., GPL-3.0. The passphrase word list is the [EFF large word list](https://www.eff.org/dice), CC BY 3.0 US. Handwriting is read with [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) and the model [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) (Apache-2.0).

This is an independent project. It is not made, endorsed or supported by NeoLAB Convergence or LAMY. Neo smartpen, Ncode, LAMY and safari are names or trademarks of their owners, used here only to say which products the app works with.
