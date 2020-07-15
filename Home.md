C:\warsim_16\create\boardos홈피\dsh\stdownloader>stdownloader_v0.8
------------------------------------------------------
STM32F1xx,STM32F2xx,STM32F4xx Downloader ver 0.8
dasuhyun.com(c) BOS support:boardos.co.kr
------------------------------------------------------

Wrong Options
stdownloader [comport] [file] [-options]
-f1:STM32F10X family(Default.)
-f2:STM32F20X family
-f4:STM32F40X family
-verify: write & verify.
-wrp: disable write protection.(STM32F20X,STM32F40X default)
-rop: disabel read-out protection.(STM32F20X,STM32F40X default)
-er [Page/Sector]: Erase Page/Sector form startaddr~[Page/Sector]count
 STM32F1xx Family, 4/8/B is 1KPage, C/D/E is 2Kpage
 STM32F2xx,F4xx 16K,16K,16K,16K,64K,128K,128K,  ...128K
   (count)        1,  2,  3,  4,  5,   6,   7,  ...  12
ex>stmdownloader 8 test.bin -f1 -verify -wrp -rop -er 8
test.bin COM8 Download, STM32F1xx MCU, Disable Write/Read Protection. Erase 8 Sectors

 