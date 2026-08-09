# CTF-writeup-14


CTF Writeup: Big Zip
Same core idea as First Find, just scaled up dramatically — this one throws a genuinely massive nested folder structure at you instead of a moderate one.

How I Approached It
Unzipped the archive and immediately saw a top-level folder branching out into a huge number of subfolders, each of which had more subfolders inside, going several levels deep, all with random, computer-generated-looking names the whole way down. Just running ls on the top level alone produced way more entries than I'd want to scroll through, let alone dig into individually.

What Was Actually Going On
With that volume of nested folders and files, there was genuinely no realistic way to manually browse to find anything — clicking or cd-ing through it by hand could've taken the better part of an hour with no guarantee of actually spotting the right file along the way. The scale here was clearly intentional: the challenge is forcing you toward a recursive search tool instead of manual exploration, because manual exploration simply doesn't scale to a folder structure this size.

How I Solved It
I ran grep -r -i "picoCTF" . from the top of the extracted folder — the -r flag makes grep search recursively through every subfolder automatically, and -i makes the match case-insensitive just in case the casing wasn't exactly right. It chewed through the entire tree in a few seconds and printed out the exact file path (several folders deep) along with the matching line containing the flag, all in one shot.

What I Took Away From It
When a challenge throws a massive, deeply nested pile of files at you, don't even attempt manual browsing — go straight for a recursive grep (or find, depending on whether you're searching filenames or file contents). It searches the entire structure in seconds instead of costing you real time clicking through folder after folder by hand, and it scales to structures way bigger than this one without any extra effort.
