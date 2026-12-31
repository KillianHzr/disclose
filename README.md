<p>
<a href="https://apps.apple.com/fr/app/disclose-capture-reveal/id6760270318">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="img/week-phone.svg#still">
    <source media="(prefers-reduced-motion: reduce)" srcset="img/week.svg#still">
    <source media="(max-width: 600px)" srcset="img/week-phone.svg">
    <img src="img/week.svg" width="100%" alt="Disclose. Six colored squares land from Monday to Saturday, each one sealed with a dark shape. On Sunday the shapes open and the photos appear.">
  </picture>
</a>
</p>

**An iPhone app for the few people you are really close to. You capture your week, nobody sees it, and on Sunday at 8 PM it opens for the whole group at once.**

**[Get it on the App Store](https://apps.apple.com/fr/app/disclose-capture-reveal/id6760270318)**. Free, in English and French, iOS 15.1 or later. More on [disclose-app.com](https://disclose-app.com).

## Monday. Something happens

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="img/shapes-phone.svg">
    <img src="img/shapes.svg" width="100%" alt="Photo, video, drawing, voice, text: each kind of moment has its own shape and its own color">
  </picture>
</p>

A photo, a video or a drawing. Then your voice or a few words on top, if the picture does not say it all. Each kind of moment has its own shape, and you meet these shapes everywhere in the app, from the shutter button to the capsule.

## Until Saturday. Nobody sees a thing

<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="img/seal-and-open-still.webp">
    <img src="img/seal-and-open.webp" width="100%" alt="Two short loops. On the left, a photo is sent and folds into a small flower shape. On the right, a sealed capsule in someone's hands opens on the word Reveal.">
  </picture>
</p>

What you send folds into its shape and drops into the **capsule** of the group. It is sealed for you too. All you can see is how many moments are waiting, and a countdown.

<p>
  <img src="img/capture-wait-reveal.webp" width="100%" alt="Three screens of the app in French, titled Capture, Patiente and Découvre: the camera, the sealed capsule with six moments and its countdown, and a moment revealed on Sunday evening">
</p>

## Sunday, 8 PM. The Reveal

Everyone discovers the same week at the same time, moment after moment. You comment, and you stick words on the photos, with your own stickers.

<p>
  <img src="img/sunday.webp" width="100%" alt="Three screens in French: a photo by a river covered with stickers and its comments, a challenge asking which animal Marco would be, and a red pepper drawn as an answer for Léo">
</p>

In between, the group plays **"If I were…"**. If Marco were an animal? If Léo were a vegetable? Some challenges ask for a photo, others leave room for a drawing and a voice note.

## What is underneath

The code is private. Here is what it is made of.

- **React Native and Expo**, with Skia for the drawing, Reanimated and Lottie for the motion.
- **Two native modules, written in Swift and Kotlin**: one records video without a gap when you switch between the front and back cameras, the other joins the clips on the phone.
- **Supabase** for the accounts, the groups and the moments, **Cloudflare R2** for the media.

## Who made it

- **Brand, interface and motion:** [Théo Langlade](https://www.theo-langlade.com/work/disclose), who also made most of the images on this page
- **Design:** Mélisse Clivaz, Hugo Pinna
- **Development:** [Killian Herzer](https://killianherzer.com), Axel Genin

<p>
  <img src="img/pattern.webp" width="100%" alt="The shapes of Disclose, cut out of overlapping colored squares">
</p>

<sub>Images and brand © the Disclose team. All rights reserved.</sub>
