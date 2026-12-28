<p align="center">
  <img src="./somejwm.png" width="100%" alt="SomeJWM • Science, technology, trucking and logistics">
</p>

# Joseph Wyman Moore

I build software in Noblesville, Indiana. Years ago, my software helped cable crews get readings from the field in real time. Today I’m building THE at [DIST CORP](https://github.com/dist), bringing film, reading, music and software development onto one canvas.

<p>
  <a href="https://dist.net/the/"><strong>Try THE</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/dist/development">Follow the research</a> &nbsp; · &nbsp;
  <a href="https://flak.it/">Watch FLAK.it</a> &nbsp; · &nbsp;
  <a href="https://github.com/somejwm/mftd">Explore MFTD</a>
</p>

## What I’m building

### [THE · The Human Experience](https://dist.net/the/)

I want to follow a thought without losing my place. [Mark a moment in a film](https://dist.net/the/canvas/), read about the sunset, then jump back to the scene.

One test takes a few seconds. [Turn the lake right side up](https://dist.net/the/reversible/). The title and the opening time should stay exactly where you left them. That small interaction leads to a bigger question about [how software should remember an edit](https://dist.net/the/reversible/storage/).

### THE Rite Table · Live coding

Inspired by Light Table, I’m developing a Clojure workspace for THE. One of my examples draws a stained-glass rose. Change the petal count, run the code and see the pattern change beside the editor.

### [FLAK.it](https://flak.it/) · Independent video

I’m building a place to watch independent broadcasts, shorts and original films. The [codebase](https://github.com/somejwm/flak.it) pairs a JavaScript video site with a TypeScript and Next.js app for creators.

## Field engineering · Indianapolis

### [MFTD](https://github.com/somejwm/mftd) · Getting a reading to the crew

**C++ &nbsp; / &nbsp; Windows &nbsp; / &nbsp; 2014–2015 &nbsp; / &nbsp; Four releases**

In our Cumulative Leakage Index (CLI) collection program, technicians carried tablets connected to cable signal leakage meters. When a meter picked up a leak above the FCC limit, we wanted the crew to know right away. I used MFTD to relay those readings from the tablets so crews could respond quickly.

I designed MFTD as a general-purpose Windows service. Its socket tunnel and DNS redirection could carry other kinds of data, too. I bundled them with adapter monitoring and a DHCP server based on OpenDHCP. Each component could be switched off or left out of the build.

The [v0.4 executable](https://github.com/somejwm/mftd/releases/tag/v0.4) came in at **935,424 bytes**. I still like that number.

[Source files](https://github.com/somejwm/mftd/tree/master/src) · [Build file](https://github.com/somejwm/mftd/blob/master/Makefile) · [Release history](https://github.com/somejwm/mftd/releases)

### Power supply monitoring · Clojure

In a separate project, I built the front end and back end of a power supply monitoring application. The back end collected readings over SNMP on a private network. A relay on the public network used Active Directory to map users. I also worked on SharePoint integration for our cable operations.

---

[DIST Network](https://dist.net/) &nbsp; · &nbsp; [Research and education](https://dist.org/) &nbsp; · &nbsp; [Engineering and logistics](https://dist.us/)
