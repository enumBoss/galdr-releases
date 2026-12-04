# Galdr

**A music player for the collection you already own.** Galdr turns the music files on your PC, a
network drive or a server into something as pleasant to use as a streaming service — a front page,
daily mixes, radio, artist pages with photos and biographies — built entirely out of your own music,
and played back exactly as it was recorded.

Windows 10 and 11, 64-bit. Free. No account, no subscription, nothing uploaded anywhere.

**[→ Download the latest release](../../releases/latest)**

[![Galdr's Home page](screenshots/home.png)](screenshots/home.png)
<sub>Home: mixes made from your own library, today's Daily Mixes, and where you left off.</sub>

## What makes it different

- **It sounds like the file.** Bit-perfect playback through Windows' exclusive mode, gapless albums,
  and every adjustment — loudness levelling, the equaliser, a limiter that stops a loud track clipping —
  applied on the way to your speakers, never written back to your files.
- **It learns your taste from what you play.** Daily Mixes every morning, artist radio stations,
  Rediscover and Heavy Rotation, a Discover page — all made from your own plays, loves and skips, never
  from a catalogue you don't own. A skip means *not now*, not *never*.
- **It fills in what your tags don't say.** Artist photos, biographies, genres, similar artists and
  missing covers come from open databases (Wikipedia, MusicBrainz, ListenBrainz), and Galdr checks
  they are really about your artist before it shows them.
- **You can correct anything.** Names, years, genres, an artist split in two — fix it in Galdr and it
  stays fixed. Your files are never edited.
- **Your library stays yours.** Everything works offline. Galdr keeps its own backups, tells you
  what it sends and to whom, and never moves your music.

<table>
  <tr>
    <td width="50%"><a href="screenshots/artist.png"><img src="screenshots/artist.png" alt="An artist page in Galdr"></a><br>
      <sub>An artist page: their photo, biography and your most-played tracks.</sub></td>
    <td width="50%"><a href="screenshots/discover.png"><img src="screenshots/discover.png" alt="Galdr's Discover page"></a><br>
      <sub>Discover: radio stations for you, and your records by genre, label and decade.</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="screenshots/library.png"><img src="screenshots/library.png" alt="Galdr's library, filtered"></a><br>
      <sub>The library, filtered with <code>genre:metal year:2010..2019 -loved:yes</code>.</sub></td>
    <td width="50%"><a href="screenshots/now-playing.png"><img src="screenshots/now-playing.png" alt="Galdr's full-screen Now Playing with the spectrum analyser"></a><br>
      <sub>Full-screen Now Playing, with the spectrum analyser and the file's format.</sub></td>
  </tr>
</table>

## What's inside

- **Home and Discover**: where you left off, your Daily Mixes, and your own records by decade, label
  and genre to rediscover.
- **Mixes and radio**: Daily Mixes, mixes of a genre or an artist, your own mixes, and endless artist
  stations — each remembering what it gave you, so you hear something new.
- **The library**: albums, artists, genres, labels and every track, fast at fifty thousand tracks,
  with a filter language (`genre:metal year:2010..2019 -loved:yes`) and smart playlists.
- **Playlists**: your own, smart ones that keep themselves up to date, and `.m3u` import.
- **Now Playing**: the queue, what comes next, a full-screen view with a spectrum analyser, and a
  sleep timer.
- **Stats**: what you play, when, and a year in review.
- **Playback**: exclusive mode, gapless, a ten-band equaliser, loudness levelling (EBU R128), and
  everything controllable from the keyboard.

## Last.fm and ListenBrainz are optional

Galdr needs neither. Connect one in Settings › Services to send what you play there, and to bring in
the listening history you already have, so the parts of Galdr that are about *you* start full rather
than filling as you play.

- **Last.fm**: sign in with your Last.fm account; there is no key to make or type. Scrobbling works
  as it always has. Since 1 December 2026 Last.fm lets an app *read* from it (your listening history
  and loves, biographies, similar artists) only if the app's developer pays for Last.fm Pro, so for
  now Galdr scrobbles to Last.fm and fills the rest in from ListenBrainz, MusicBrainz and Wikipedia.
  If Last.fm lets Galdr read again, your loves and Last.fm history sync again by themselves.
- **ListenBrainz**: paste your token. It takes your listens and loves and brings your listening
  history in. Its open listening data is also where similar artists and popularity come from, for
  every install, connected or not.

## Installing

Download `Galdr_<version>_x64-setup.exe` from the **[latest release](../../releases/latest)** and run it.
You can install it for everyone on the computer or just for yourself. Updating is the same: run the
new installer over the old one; your library, history and settings are kept.

The installer is **not code-signed**, so the first time Windows SmartScreen says *"Windows protected
your PC"*: choose **More info → Run anyway**. Each release has a `.sha256` file beside the installer
if you want to check the download.

## About this repository

Galdr is developed in a private repository. This one holds only the releases and this page. GitHub
adds *Source code (zip/tar.gz)* to every release and that cannot be switched off; those archives
contain this README and nothing else.

The full notes for each version are on its **[release page](../../releases)**.
