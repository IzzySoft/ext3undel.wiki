<!-- Name: gabi -->
<!-- Version: 1 -->
<!-- Last-Modified: 2008/06/13 21:41:45 -->
<!-- Author: izzy -->


# G.A.B.I.
## Overview
As already described on the project page of _ext3undel,_ there are two programs handling the recovery of lost files used by _ext3undel:_ _PhotoRec_ and _foremost_. While _PhotoRec_ can be used interactively itself, foremost requires some configuration and/or command line parameters. In both cases, specifying the correct "drive" can be problematic – since you have to figure out yourself (completely for _foremost,_ menu-driven by _PhotoRec)._ Even _PhotoRec_ misses to tell the mount points (which are part of the path) – G.A.B.I. does, so this decision may be a bit easier.

Though, in opposite to [R.A.L.F.](ralf), G.A.B.I. is not intended to recover a specific file – but all recoverable files from a given partition.

## Steps
So which steps are to be done – or, in other words, how does G.A.B.I. work?

1. First, it offers you a list of mounted local partitions, so you can chose where you want to recover the files from.
1. Next, it will ask you for a different partition to restore to. This is necessary (and essential), so we don't overwrite files not yet recovered.
1. G.A.B.I. will also ask you whether you really want to recover all files found – or only a specific file type (for the latter to work with PhotoRec, you need to have at least PhotoRec v6.9 or higher installed – otherwise _all_ files, including the specified file type, will be restored)
1. Last, either _PhotoRec_ or _foremost_ will be invoked to do the real recovery.

Remember, the complete information about the file is gone at the moment of deletion – so we cannot tell the real file names anymore. All recovered files wil have fantasy names – only the file extension will be (probably) correct.

## Problems
So we can lean back – deleting of a file is no problem, since we always can restore it? NO! Not at all. There are moments a file cannot be recovered – even if you just deleted it only a second before:

* parts of the files data could already be overwritten
* the file itself may have been fragmented – so we probably only find the first fragment
* file system corruption could prevent us from having success
* R.A.L.F. itself could be nothing but a collection of bugs (oops :))
* the other tools used may also have some bugs

So don't be too relaxed about the issue. Though G.A.B.I. and the tools it is utilizing is there to help you in case of, there is no guarantee ever!