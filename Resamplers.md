## Fully compatible
- worldline (OpenUtau builtin on all platforms)
- [[bkh01.exe|http://z-server.game.coocan.jp/utau/utautop.html#bkh01]]
- [[doppeltler32.exe|http://utau2008.xrea.jp/2020/engine/]]
- [[doppeltler64.exe|http://utau2008.xrea.jp/2020/engine/]]
- [[f2resamp32.exe|http://utau2008.xrea.jp/2020/engine/f2resamp004.zip]]
- [[f2resamp64.exe|http://utau2008.xrea.jp/2020/engine/f2resamp004.zip]]
- [[fresamp11.exe|http://utau2008.xrea.jp/downloads/fresamp011.zip]]
- fresamp12.exe
- [[fresamp14.exe|http://utau2008.xrea.jp/downloads/fresamp014.zip]]
- [[phavoco.exe|http://utau2008.xrea.jp/downloads/phavoco010.zip]]
- [[phaavoco.exe|http://utau2008.xrea.jp/2020/engine/phaavoco001.zip]]
- [[macres.exe|https://github.com/titinko/macres/releases]]
- model4.exe
- resampler.exe
- [[TIPS.exe|http://scientistb.web.fc2.com/program/]]
- [[tn_fnds.exe|http://z-server.game.coocan.jp/utau/utautop.html#tn_fnds]]
- [[w4u.exe|http://utau2008.xrea.jp/downloads/w4u001.zip]]
- [[young3.exe|https://bowlroll.net/file/203018]]
- [[vs4u.exe|http://ackiesound.ifdef.jp/download.html#vs4u]]
- [[WARP.exe|http://custom-made.seesaa.net/article/312530509.html]]
- [[EFB-GT.exe|http://custom-made.seesaa.net/article/312529786.html]]
- EFB-PB.exe
- [[RUCE.exe|http://rocaloid.github.io/resources/binaries/RUCE-1.0.0-alpha2.zip]] (Not compatible for Utau and OpenUtau)

## Compatible with adjustments

- moresampler.exe
  - Need to edit the following lines in moreconfig.txt:
    - Line 6 "resampler-compatibility" to on.
    - Line 16 "auto-update-llsm-mrq" to off.
  - The wavtool mode is not supported, but using it as a pure resampler works.
  - Generating llsm files with multiple processes can easily overload your computer. Please turn down threads to 1 or 2.
    - You can also set Line 15 "multithread-synthesis" to off in moreconfig.txt to avoid this problem.
- [[SpaceWorld_win64.exe|https://github.com/LovelyA72/SpaceWorld/releases]] and [[wn4u.exe|https://utaforum.net/threads/world4utau-update.20035/]]
    - May experience issues if the voicebank doesn't have frq files generated beforehand

