Preserving a copy from an external source.

User: https://winraid.level1techs.com/u/cocus/profile-hidden

Original link: https://winraid.level1techs.com/t/problem-bricked-asus-x570-tuf-gaming-plus-wifi-bios/38038/9

Will be going through this process in the coming weeks and document details, shopping list, etc. here to make it work.


### Original from the user `cocus`
#############

Hello everyone. I bought a new x570 PLUS WiFi and a new Ryzen 7 5800XT. It was a shock for me to figure that the bios on the motherboard was version 1405, and the CPU compatibility guide states it’s compatible, but after version 4403. Great, I bought a brick. Since I live in Argentina, there’s no chance of buying a “bootkit”. I could’ve used a friend’s computer with an old CPU that worked with the decrepit bios revision I had, but no dice.

I thought it was my DDR4 ram, which is old (G.Skill Ripjaws V, mixed 2x8 2666MHz CL19, and 2x4 2133MHz CL15) because the dreaded yellow DRAM led was on.

I de-soldered the 25Q256JW chip, placed it on my T76 using an adapter for SOIC (used kapton tape to not short the underside pad that’s ground). Took a good dump for reference, as this is critical in these circumstances.

The bios comes in a CAP as everyone knows (UEFI capsules). I followed a tutorial on how to get a bin dump out of said CAP file, but for some reason, I extracted something wrong out of it, because I soldered the chip with this binary, but nothing happened. In fact, I de-soldered the flash chip again, and tried to boot the machine, and it still showed the DRAM yellow led. So that indicator is completely bogus. DRAM errors could be more broad than expected.

So I ended up flashing a bios from here. I was in such rush to get this working that I didn’t see that it wasn’t for this motherboard, but rather the PRO version.

The machine misbehaved a lot, for instance, if I rebooted from the OS, the VGA card wouldn’t display anything. I have two old RX580s and I thought this setup had something to do. In fact, the BIOS told me that the VGA card didn’t support UEFI so it switched CSM so the card works (this was completely bogus, as my previous setup was UEFI-only, but Intel, and worked fine).

I tried endless ways to get back to the “PLUS” bios, by tricking either the BIOS (EZ Flash on the UEFI setup), or the AI Suite EZ Flash, or even running AFUDOS (never worked, complained about failure to allocate memory), AFUEFIX64 or AFUWINX64 (both hang the machine hard), or even the older AFUWINX64 with /GAN support (didn’t find the driver/chip).

In the end, I didn’t want to de-solder the chip again, so I tested the SPI_TPM header with a multimeter. I figured that ALL the pins of the flash chip are connected there. It was a matter of creating a cable that connects to my T76. I did that, by following this connection scheme (sorry, I didn’t even lay down a schematic, this was a dirty hack):

<img width="1559" height="1197" alt="image" src="https://github.com/user-attachments/assets/9c6a420f-78ac-48e8-aa35-34b48dc0ddda" />

The motherboard uses 3v3 for this, so I assume you should also use 3v3? I have no idea what power the Xgpro programmer used. With the power of the machine removed, the T76 can read/write the flash just fine.

In any case, I took my time to figure out how to extract the proper binary out of the UEFI capsule. Using UEFITool (even with the latest releases that don’t let you modify the binaries) I was able to do so. The trick is actually paying attention. After opening the X570 PLUS cap file (I’ve used the TUF-GAMING-X570-PLUS-WIFI-ASUS-5021.CAP), you have to right click “AMI Aptio capsule” and select extract body.

The extracted image can be flashed directly to the Flash chip. However, by doing so, the original MAC address of the GbE, the system UUID and the serial number won’t be respected.

I know there’s a tool for this (FD44Editor), but that tool won’t work with this image. I ended up extracting these values out of the original dump into this new image.

It’s pretty easy, using HxD, you can look for the section where those values are stored. In this case, just look for “BSA_” on the new image binary file.

As it’s clearly visible, after the “BSA_” string, there are a lot of 0xFF bytes. This means these values are empty.

Now, it’s trivial to open up the dump of the original BIOS, and look for the exact same thing.

As you can see, this one has information. The FD44 tool would read up these values fine (but not write them back okay, it screws up the entire binary).

So it’s just a matter of selecting the entire block from the original dump, copying it (Ctrl+C): (sorry can’t add more than one image, per forum rules, but you’ll select something like this, until a few 0xFF show up, just in case)

08 10 00 19 42 53 41 5F F8 0F 00 00 02 07 00 80 09 10 00 02 00 32 30 30 31 39 33 35 37 33 38 31 30 39 34 35 00 01 08 00 80 09 10 00 01 00 4D 32 36 90 85 FD EB 91 C0 7A D4 5D 69 42 55 99 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF

Selecting the same area on the new image, and “copy inserting” (Ctrl+V) it there.

Save the new image, flash it, et voila!

I ended up going for the “beta” BIOS 5044, and those reboot hiccups don’t occur.

So in short, you don’t need to pay anyone for a good dump of a bios, you can create your own one. The SPI_TPM header is enough to flash the chip. And even if FD44 doesn’t work, you can easily recover those values from your own dump (or steal mine :slight_smile: ).
