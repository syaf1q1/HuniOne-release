# HuniOne

HuniOne helps the management office of a condominium or housing area handle residents' complaints. Residents report a
problem in a Telegram chat (text, photo or voice, in Malay, English, Mandarin or Tamil). AI sorts the complaint, joins
reports of the same problem into one ticket and drafts a reply. Staff check it, send a contractor, approve the cost and
close the job on a website. This is an academic capstone project and uses mock data.

This page has only the compiled application. The source code is not included.

## Install

1. Install Docker Desktop.
2. Download `HuniOne-1.0.0.zip` and extract it.
3. Follow `START_HERE.txt` inside the folder.

## Check the download

In Git Bash, in the folder with the downloaded files:

```
sha256sum -c CHECKSUM.txt
gpg --import hunione-release-public.asc
gpg --verify HuniOne-1.0.0.zip.asc HuniOne-1.0.0.zip
```

The results must be `HuniOne-1.0.0.zip: OK` and `Good signature from "HuniOne Release"`. The signing key is self-made for
academic use, so GPG may warn that it is not certified. HuniOne also checks its own files at every start and stops if one
was changed.

## Licence

Free to use, but not to copy, change or redistribute. See [EULA.txt](EULA.txt).
