<p align="center">
  <img src="images/icon.png" width="160" alt="Candybars icon: four party bars in tank blue, healer green, and DPS red, one running low" />
</p>

<h1 align="center">Candybars</h1>

<p align="center">
  <a href="https://github.com/ShadowstarIO/Umbra.Candybars/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ShadowstarIO/Umbra.Candybars?style=flat-square&color=blue"></a>
  <a href="https://github.com/ShadowstarIO/Umbra.Candybars/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/ShadowstarIO/Umbra.Candybars/total?style=flat-square&color=blue&cacheSeconds=300"></a>
  <a href="https://github.com/ShadowstarIO/Umbra.Candybars/actions/workflows/build.yml"><img alt="Build" src="https://img.shields.io/github/actions/workflow/status/ShadowstarIO/Umbra.Candybars/build.yml?style=flat-square"></a>
  <img alt="Umbra toolbar plugin" src="https://img.shields.io/badge/Umbra-toolbar%20plugin-2bb3b0?style=flat-square">
</p>

<p align="center">
  <em>One bar per person. Stack them into a party, target, or raid HUD. Built on Umbra.</em>
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="#widgets">Widgets</a> ·
  <a href="https://github.com/ShadowstarIO/xiv">All Shadowstar plugins</a>
</p>

---

Build a party and target HUD out of Umbra bars. Each widget is one person. Stack copies on a vertical aux bar and use Umbra's Separator between raid groups.

## Widgets

| Widget | What it shows |
|---|---|
| Candybar | Name, job, HP, MP, shield, cast, buffs, debuffs |
| Candy Name | Name only, larger text |
| Candy Job | Job icon only, larger |
| Candy Vitals | HP, MP, and shield, taller bars |
| Candy Cast | Name and cast bar |
| Candy Buffs | Buff icons |
| Candy Debuffs | Debuff icons, green border if cleansable |
| Candy Status | Buffs and debuffs, buffs smaller and on top |

Height 0 matches the toolbar, so a Candybar can sit next to the weather widget without stretching it. Pieces can use negative X and Y and hang off that slot. Set Height above 0 only when you want the widget to reserve that much vertical space.

Layout on a Candybar starts as Compact. Choose Stacked if you want the old tall arrangement. After a layout is applied, the setting returns to Custom and your own X and Y edits stay.

Who can also be Chocobo or Pet. Pet uses the battle pet, then a beast owned by you.

Every widget can follow:

- Me, Chocobo, Pet
- Target, Target of Target, Focus Target
- Party 1–8
- Alliance A1–A8, B1–B8, C1–C8

Width, bar height, text size, and icon size are settings. Width applies on a vertical aux bar. Turn **Background** off for a bare bar. Click a bar to target that person. Empty slots hide, so the stack closes up.

A dead person goes grey and reads DEAD. A cleansable debuff turns the border green. Casts, shields, and status icons only update while that character is loaded. There is no stamina stat on the party list, so the third vitals bar is shield.

Party 1 and your own alliance slot are the same person. Don't place both.

## Install

Umbra → Settings → Plugins:

- Owner: `ShadowstarIO`
- Repository: `Umbra.Candybars`

Repository: https://github.com/ShadowstarIO/Umbra.Candybars
