# Kemal Eren Sivrikaya

I’m a Unity developer and game designer in Istanbul. At Biotech Gameworks, I started with the UI and audio for [Idle Smith](https://store.steampowered.com/app/5327050/) and took over development of the whole game. I also implement audio for [Totally Safe Railway Co.](https://store.steampowered.com/app/4916200/).

[Portfolio](https://kemaleren-dev.netlify.app/) · [CV (PDF)](https://kemaleren-dev.netlify.app/Eren_Sivrikaya_CV_2026.pdf) · [LinkedIn](https://www.linkedin.com/in/kemal-eren-sivrikaya/) · [Email](mailto:erensivrikaya01@gmail.com)

## Revolver · Unity and C#

I wanted to give the wheel one more turn without changing the odds of hitting a bomb. In [Revolver](https://github.com/KemalErenSivrikaya/Card-Mini-Game), I [resolve the spin](https://github.com/KemalErenSivrikaya/Card-Mini-Game/blob/27add9106c5ba4cda354d78e3f6edae64a7a260c/Assets/Scripts/Runtime/Game/GameSessionController.cs#L131-L154) before the wheel moves. The [wheel animation](https://github.com/KemalErenSivrikaya/Card-Mini-Game/blob/27add9106c5ba4cda354d78e3f6edae64a7a260c/Assets/Scripts/Runtime/UI/WheelSpinAnimator.cs#L13-L31) takes the selected slice as an input. The [FMOD event](https://github.com/KemalErenSivrikaya/Card-Mini-Game/blob/27add9106c5ba4cda354d78e3f6edae64a7a260c/Assets/Scripts/Runtime/Game/GameFeedbackAudio.cs#L26-L58) depends on the reward’s type and rarity.

## Copy, Right Now!

In this prototype, you run a game studio. Three clicks teach a robot its job. It remembers the pauses between your clicks, too. If you hesitate, so does the robot.

<a href="https://kemaleren-dev.netlify.app/#copy-right-now">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./studio.png">
    <img src="./two-teams.gif" width="768" alt="Artist robots on the left and programmers on the right send finished work down two cables.">
  </picture>
</a>

The artists send their work down the left cable and the programmers use the right. When the last piece lands in the box, the game sells.

[See the whole studio](https://kemaleren-dev.netlify.app/#copy-right-now) · [Explore the mining UI I built for Gemmy Gems](https://kemaleren-dev.netlify.app/#gemmy-gems)
