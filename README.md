# Subtitle Sync

**Subtitles in your language, timed to the exact video you are playing, and translated by AI when none exist.**

Subtitle Sync finds subtitles in your language and times them to the exact file you are
playing. It is a free subtitles addon for Stremio, Nuvio and
other apps that load Stremio addons ([which apps work](https://subtitlesync.stream/stremio-apps-synced-subtitles)): subtitles come
from OpenSubtitles and, for TV shows, Gestdown (Addic7ed's TV subtitles), and from Titlovi.com, SubDL, SubSource, Subs.ro, AltyaziDB, Jimaku and TheSubtitleDB if you add them, and are lined
up before the subtitle menu opens. The one that lines up goes on top of the menu. When no subtitle exists in
any of your languages, it translates one with AI, free with your own Google Gemini key (no card) or with your
own DeepL or OpenRouter key: [free AI subtitles for Stremio](https://subtitlesync.stream/stremio-ai-subtitles).

**Set it up: https://subtitlesync.stream** (English) · **https://subtitlesync.stream/sr/** (srpski) · **https://subtitlesync.stream/pt-br/** (português) · **https://subtitlesync.stream/es/** (español)

<p align="center">
  <b>Free, with no ads.</b> If it helps you, you can support it:
</p>

<p align="center">
  <a href="https://ko-fi.com/antebellum">
    <img src="pictures/donate.svg" alt="Donate" width="150">
  </a>
</p>

> **Em português:** o Subtitle Sync encontra legendas no seu idioma e as sincroniza com o
> arquivo exato que você está assistindo.
> Legenda atrasada ou adiantada? Veja [por que acontece e como sincronizar](https://subtitlesync.stream/pt-br/legenda-atrasada-stremio).
> Sem legenda em português? Ele traduz uma com IA, grátis, com a sua própria chave do Gemini (ou com o DeepL ou o OpenRouter):
> [legendas traduzidas com IA](https://subtitlesync.stream/pt-br/legendas-traduzidas-com-ia).

> **En español:** Subtitle Sync encuentra subtítulos en tu idioma y los sincroniza con el
> archivo exacto que estás viendo.
> ¿Subtítulos atrasados o adelantados? Mira [por qué pasa y cómo sincronizarlos](https://subtitlesync.stream/es/subtitulos-desincronizados-stremio).
> ¿No hay subtítulos en español? Subtitle Sync traduce unos con IA, gratis, con tu propia clave de Gemini (o con DeepL u OpenRouter):
> [subtítulos con IA](https://subtitlesync.stream/es/subtitulos-con-ia-stremio).

![Subtitle Sync](pictures/preview-en.png)

This repository holds the addon's documentation, its community rules and pictures. The addon runs
at the address above; there is nothing to install from here.

## Why subtitles run early or late

A subtitle's times were measured on one particular video file. Yours can start at a different
moment (another logo, a recap), play at another speed (25 or 23.976 frames per second: 2 min
34 s off after an hour), or be a different cut. Stremio's own subtitle delay moves every line
by the same amount, so it fixes only the first case.
More: [Stremio subtitles out of sync? Why it happens and how to fix it](https://subtitlesync.stream/stremio-subtitles-out-of-sync).

## What it does

1. Looks for subtitles in your languages on OpenSubtitles, which every install has, on Gestdown for TV shows
   (no key needed, on unless you untick it), and on Titlovi.com, SubDL, SubSource, TheSubtitleDB,
   Subs.ro (Romanian), AltyaziDB (Turkish) and Jimaku (Japanese: anime and dramas) if you add them, each with your own
   account or key.
2. Times each one to your video: a fixed gap, a different speed and most different cuts are all handled.
3. Shows in the subtitle menu how each subtitle was timed, in apps that show more than the addon's name, so you
   know what you pick.
4. When none of your languages has a subtitle, or when it finds that none of the existing subtitles fits your video,
   translates one with AI (Google Gemini with your own free key,
   DeepL or OpenRouter with your own key, or several in the order you choose).
   More: [free AI subtitles for Stremio](https://subtitlesync.stream/stremio-ai-subtitles)
   ([srpski](https://subtitlesync.stream/sr/prevod-titlova-na-srpski), [português](https://subtitlesync.stream/pt-br/legendas-traduzidas-com-ia), [español](https://subtitlesync.stream/es/subtitulos-con-ia-stremio)).

Chinese is two choices, Simplified (简体中文) and Traditional (繁體中文): each subtitle is put under the right
one, and Chinese-English ones are marked 中英双语.

Prefer a shorter menu? Under Advanced options in step 4 of the setup page, "The subtitle menu" lets you choose one
subtitle per language, the best one found, instead of all of them. If it cannot be lined up when
you pick it, the next best is tried for you, up to three more. When none can be timed, up to 3 from
each site are shown instead, best first, so you can try another by eye.

Two more questions under Advanced options:

- **Forced subtitles.** "Which lines do you want subtitled?" can be set to only the parts spoken in another
  language and the signs on screen, for watching dubbed. The forced subtitle is timed to your video,
  and shown only when that timing is sure. More: [forced subtitles in Stremio](https://subtitlesync.stream/stremio-forced-subtitles)
  ([srpski](https://subtitlesync.stream/sr/forced-titlovi), [português](https://subtitlesync.stream/pt-br/legendas-forcadas-stremio), [español](https://subtitlesync.stream/es/subtitulos-forzados-stremio)).
- **Sound descriptions (SDH).** By default, a subtitle made for the deaf and hard of hearing is shown without
  its sound notes, such as [DOOR CREAKS], and the names in front of lines. Choose "Yes (SDH, for the deaf and
  hard of hearing)" to get those
  subtitles first, as written.

![What you see in Stremio's subtitle menu](pictures/menu.png)

| Where your video is | What you get |
|---|---|
| TorBox or Torrin | The best timing. |
| Real-Debrid, AllDebrid, Premiumize, Debrid-Link | Timed for most popular films. These services forbid using your account from a server or from two places at once, so this addon never reads your file there. |
| No debrid service | Timed for most popular films. |

## What it does not do

- It never hosts, finds or links videos. It handles subtitles only.
- It never reads your files on Real-Debrid, AllDebrid, Premiumize or Debrid-Link: their rules forbid
  it. With those services subtitles are still timed for most popular films.
- It needs your own free OpenSubtitles account (an API key and your login).
- There is nothing to host or install on a computer: you add one link to Stremio, or to the app you watch in.
- It does not write subtitles of its own: it finds ones people wrote in your language and fixes their timing.
  When none exists in your languages, or none that fits your video, it also offers one translated by machine from another language
  (opt-in, on step 2 of the setup page).
- It cannot re-time a subtitle when there is nothing to go by; the menu then says so.
- It cannot help in an app that does not say which file is playing: every subtitle then comes as uploaded, and the list says so. Only that app's developers can change it. Details: [which apps get synced subtitles](https://subtitlesync.stream/stremio-apps-synced-subtitles).

## Setting it up

Setup takes 5 to 15 minutes on a guided page, in English, Spanish, Serbian or Portuguese (Brazil):

1. Say which app you watch in, and pick your subtitle languages, in order.
2. Add your OpenSubtitles account: its API key, username and password (required, free).
   Optionally add Titlovi.com (paid: a yearly supporter donation to Titlovi.com), SubDL,
   SubSource, TheSubtitleDB, Subs.ro for Romanian, AltyaziDB for Turkish or Jimaku for Japanese (free, each with its own key),
   and a free Gemini key, a DeepL key (a new DeepL account gets 1,000,000 characters once, no card) or an
   OpenRouter key (any AI model, free ones included) for machine translations; with several, choose which
   translates first. Gestdown, for TV shows, needs no key and is on unless you untick it.
3. Say whether you use a debrid service (this answer is needed; the step says what each
   answer gets). With TorBox or Torrin, paste its API key (the simplest way) or
   your stream addon's link: one of the two is needed to install.
4. Install the addon, or copy its link. Using AIOStreams? You can add it inside
   AIOStreams instead, with "Add by URL" under Addons; the step lists every click, including
   reinstalling AIOStreams afterwards. Add it in one place only, or every subtitle shows twice.
5. Set Stremio's default subtitle language, so the top subtitle turns on by itself.

![The setup page](pictures/welcome.png)

## Questions and help

- Frequently asked questions and a contact form: https://subtitlesync.stream/help
- Guides: [subtitles not showing](https://subtitlesync.stream/stremio-subtitles-not-showing),
  [every language and its sites](https://subtitlesync.stream/stremio-subtitles-any-language),
  [anime subtitles](https://subtitlesync.stream/stremio-anime-subtitles),
  [Subtitle Sync inside AIOStreams](https://subtitlesync.stream/aiostreams-subtitles).
- What is recorded about you, and for how long: https://subtitlesync.stream/privacy
- Setup help, subtitle problems, suggestions and news in public: [Discussions](https://github.com/AleksaB98/subtitle-sync/discussions) here on GitHub, or the [Subtitle Sync Discord server](https://discord.gg/x2ca3UWTzk). Stuck setting it up? Setup help (#setup-help on Discord). Installed, but the subtitles are wrong? Subtitle problems (#subtitle-problems). Add your support code to your post, and never post your install link or a key: anyone could use your accounts with it, and a post that has one is removed. [The rules](CODE_OF_CONDUCT.md) hold in both places.

## Support

The addon is free and has no ads. Its server runs on donations. Thank you for your support.

<a href="https://ko-fi.com/antebellum">
  <img src="pictures/donate.svg" alt="Donate" width="150">
</a>

---

Subtitle Sync is an independent project. It is not made by or connected to
Stremio, Titlovi.com, OpenSubtitles, Gestdown, SubDL, SubSource, Subs.ro, AltyaziDB, TheSubtitleDB, Jimaku or any stream addon.
