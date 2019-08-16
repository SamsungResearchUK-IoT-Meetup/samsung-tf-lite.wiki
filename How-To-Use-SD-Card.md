# Hot To Use SD Card
When an SD card is inserted it is auto mounted and appears in /media/SDCardA1

```bash
   $root@localhost/home/owner# cd /media/SDCardA1/
   $root@localhost:/media/SDCardA1
``

Files can be copied from and saved to in the normal way. To ensure large files are flushed to the card that may have been copied to it use the sync command:

```bash
root@localhost:/home/owner# sync
root@localhost:/home/owner
```
