## How stable/reliable is osbx?
As reliable as the author expects from a backup software - the author uses it for practically all local backups.

That also means there should be no "gotchas" when you use osbx with any combination of flags/options for all commands.

## Is osbx compatible with the official SeqBox(denoted as official-sbx)?
Yes.

#### For encoding and decoding
If file is encoded in either osbx or official-sbx, then the resulting sbx container is fully decodable in both osbx and official-osbx.

Osbx employs more complicated logic for decoding and can decode sbx container with randomly ordered and/or repeated sbx blocks. Official-sbx requires the sbx container to contain only sequential and non-repeating sbx blocks to successfully decode.

#### For encoding and rescuing
If file is encoded in either osbx or official-sbx, then both osbx or official-sbx can rescue the file from the disk image.

Note that rescuing is a one stage process in osbx(just ```osbx rescue ...```), while a two stage process in official-sbx(invoke ```sbxscan.py``` then ```sbxreco.py```).