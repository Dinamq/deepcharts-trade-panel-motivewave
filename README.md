<p align="center">
  <img src="docs/img/banner.png" alt="DeepCharts Trade Panel in MotiveWave" width="100%">
</p>

<h1 align="center">DeepCharts Trade Panel in MotiveWave</h1>

<p align="center">
  <b>The DeepCharts trading panel, inside MotiveWave: same buttons, same order labels, same workflow.</b>
</p>

<p align="center">
  <a href="https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest"><img src="https://img.shields.io/github/v/release/Dinamq/deepcharts-trade-panel-motivewave?style=flat-square&color=2ea043&label=release" alt="Release"></a>
  <a href="https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases"><img src="https://img.shields.io/github/downloads/Dinamq/deepcharts-trade-panel-motivewave/total?style=flat-square&color=2ea043" alt="Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Dinamq/deepcharts-trade-panel-motivewave?style=flat-square&color=6a25b3" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/MotiveWave-SDK-6a25b3?style=flat-square" alt="MotiveWave SDK">
  <img src="https://img.shields.io/badge/Java-JavaFX-ff7f0e?style=flat-square" alt="Java / JavaFX">
  <img src="https://img.shields.io/badge/language-EN%20%7C%20ES-555?style=flat-square" alt="English / Spanish">
</p>

<p align="center">
  <a href="https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest/download/TradePanelDeepCharts.jar"><img src="https://img.shields.io/badge/%E2%AC%87%20Download-TradePanelDeepCharts.jar-2ea043?style=for-the-badge" alt="Download TradePanelDeepCharts.jar"></a>
  &nbsp;
  <a href="https://discord.gg/VeEJzJRCRb"><img src="https://img.shields.io/badge/Discord-Join%20TRADERPATH-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the TRADERPATH Discord"></a>
</p>

<p align="center">
  💬 <b>Questions, ideas or bugs?</b> Join the <a href="https://discord.gg/VeEJzJRCRb"><b>TRADERPATH community on Discord</b></a>: support, updates and other traders using the panel.
</p>

<p align="center"><sub>
  Not affiliated with, endorsed by or connected to DeepCharts or MotiveWave. All trademarks belong to their owners.<br>
  Trading futures and other leveraged products involves substantial risk. Test on a simulated account first.
</sub></p>

---

## 🆕 What's new in v1.0.13

- 🚨 **Closing works when you are near the account's maximum contracts.** Brokers count a new order as if **everything already working on that side filled too**. With 8 contracts, a stop of 8 and a target of 8, a close of 8 counted as 16 the other way, and an account limited to 10 rejected it. Now the panel removes the targets first, keeps the stop, and then sends the close. If the close is still rejected, it removes the pending entries in the way and tries once more; otherwise the targets come back and you get a red message. See [Closing a position](#-closing-a-position).
- 🧹 **Cancel and Flat ends flat.** An entry that fills while it is being cancelled is closed too. No new orders are sent while a close is in progress.
- 🛡️ **Stops first.** If the broker rejects a stop, the targets are removed to make room and the stop is sent again. If it still can't be placed, a red message says how many contracts have no stop.
- ⚖️ **Exits never cover more than the position.** If you reduce the position with a separate order, its stop and target are adjusted, so they can't reverse it.
- 👀 **Contracts the panel doesn't manage are reported** in red, for example when an outside close and a panel close cross.

**From v1.0.12:**

- 🚨 **Closing can no longer open an opposite position.** If you closed the position outside the panel (MotiveWave's own button, the DOM, another app), the panel didn't find out, and its **X** / **Cancel and Flat** sent a second close: a new position the other way, without a stop. Now every close is checked against the real account, and the panel goes flat by itself a few seconds after an outside close. See [Closing a position](#-closing-a-position).
- 🧊 **No more frozen panel after a rejected close.** If the broker rejected a close or didn't answer, the panel stopped working for up to 30 seconds and then ran every click made in the meantime. Now you get a red message at once, repeated clicks don't send a second close, and the stop stays in place until the close is confirmed.
- 🧩 **Partially filled orders are protected.** MotiveWave only reports an order once it is completely filled. A half-filled entry now gets its stop for the contracts you already have, and a half-filled target reduces the stop.
- 🖱️ **Clicks always go to the chart you are looking at.** MotiveWave keeps the charts of the other tabs loaded, stacked behind the visible one. A chart in a hidden tab could take the click: the order went out at a wrong price ("sell limit below the bid"), or the preview didn't show and nothing seemed to happen until the strategy was removed and added again. Now only the chart under the mouse reacts.
- 🎯 **Correct click price with other indicators on the chart.** An indicator that draws on the chart in a certain way could shift the price of the click by many points. The panel now reads the chart's real scale.
- 💾 **Settings per instrument.** Quantity, SL / TP, OCO, Server / Client, BE and trailing are saved for each instrument (NQ, ES, MNQ...). A 40-tick stop on NQ no longer becomes a 40-tick stop on ES after a restart. Exit strategies are shared; the one selected is per instrument. The first time, every instrument starts with the settings you already had.
- 👥 **All your accounts from one chart:** the dropdown at the top picks the **instrument**, and the **Account** field picks the **account**. Pick another account and the chart switches to it: its orders, its position and your clicks. See [Several accounts](#-several-accounts).
- 🛑 **Maximum contracts per account.** Set it in the strategy settings (*Protections*). An order that would go over it is not placed, a quantity change that would go over it is refused, and a STP LMT that would go over it doesn't trigger. If the position grows from outside the panel (DOM, broker), the pending entries that no longer fit are cancelled. See [Maximum contracts](#-maximum-contracts).
- 🏷️ Every captured click is written to the MotiveWave log with its price, to find any remaining problem.

<details>
<summary><b>What's new in v1.0.3</b></summary>

Bug fixes for order placement and the daily P/L:

- 🖱️ **No more lost clicks when placing an order.** Sometimes LMT / STP was pressed, the chart was clicked and nothing was placed, and only removing and re-adding the strategy seemed to help. The causes are fixed:
  - the label of the dotted preview line, which follows the mouse, was taking the click;
  - clicking on the label of an order already on the chart did nothing: now it places the new order at that price (its X / SL / TP / #N buttons still work as before);
  - a chart inside tabs or a split screen could ignore the click, and a chart in a hidden tab could take it from the visible one;
  - the click was lost if the mouse moved a pixel or two: now up to 6 px is accepted.
- 📅 **Daily P/L that matches your broker.** With some brokers (Rithmic, for example) MotiveWave stores each fill with a P/L of 0, so the daily P/L still went back to 0 after re-activating. It is now rebuilt from the price and quantity of today's fills, per account and instrument, gross (without commissions). A position opened yesterday and closed today counts today.
- 🏷️ The MotiveWave log now says why a click was ignored while an order was armed, to find any remaining case.

</details>

<details>
<summary><b>What's new in v1.0.2</b></summary>

- 🔀 **Switch instruments from the panel:** the instrument dropdown now works. Activate the Trade Panel once on each instrument's chart and switch between them from the dropdown, or just click on a chart: the panel follows it, as in DeepCharts.
- 🎯 **Exact risk in Risk mode:** the stop snaps to the price where the calculated contracts risk exactly your SL amount (for example 1500 $ instead of 1360 $). It can be turned off in the settings.
- 📅 **Daily P/L that survives a restart:** it comes from the account's trade history for today, so it no longer goes back to 0 when you deactivate and activate the strategy.
- ✂️ **Easier splitting of merged exits:** click a number of the badge (`2•3•1`) to choose which exit the #N button takes out. Dropping it back on the group merges it again.
- 🛡️ **BE button offset, easier to find:** the setting that places the BE a few ticks in profit is now called *BE button: ticks in favor from the entry (BE offset)* (settings → Orders).
- 🖱️ **Dropdowns react on the first click,** even when another menu is open.
- 💾 **Qty / Risk / Averaging is remembered** when you change the mode.
- 🔵 **Split-screen charts** of the same instrument show up as mirrors (blue dot). A chart activated on another account says so on the chart.
- 🏷️ **Version** shown in the strategy settings (*About*).

</details>

## 🧭 Works like DeepCharts

If you trade with DeepCharts, you already know how to use it. The panel and the chart behave like the original DeepCharts trading panel:

- **Same panel:** BUY / SELL columns with MKT, BID / ASK, LMT, STP and STP LMT, Cancel, BE, Cancel and Flat, OCO Strategy with Mode, SL. / TP., BE. / Trail. and Server / Client.
- **Same order placement:** press LMT, STP or STP LMT and click the price on the chart. Esc or a right click cancels.
- **Same order labels:** `Subm | -3 LMT | ⚯C | 600.00 $` with the SL / TP / X buttons and the price tag on the axis. Drag a label to move the order; drag its SL or TP button to place an exit.
- **Same OCO logic:** internal (`Int`) exits are sent when the entry fills, and when one exit fills the other is cancelled. In Server mode the stop of an LMT entry goes to the broker with it.
- **Partial exits** like DeepCharts' Multi mode: exit strategies with several stops and targets, organised like MotiveWave's Exit Strategies.

## 🚀 Quick start

1. **Download** [`TradePanelDeepCharts.jar`](https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest/download/TradePanelDeepCharts.jar).
2. **Copy** it to `%USERPROFILE%\MotiveWave Extensions` and restart MotiveWave.
3. **Add** the strategy **Trade Panel (DeepCharts)** to a chart (menu *MotiveWave Custom*) and press **Activate**. The panel appears; the **DEEPCHARTS** button at the bottom right of the chart shows or hides it.

The language (English by default, or Spanish) and the label options are in the strategy settings.

> ⚠️ **Before trading live, read [Good to know](#-good-to-know-rules-that-come-from-motivewave):** removing the strategy or changing its account cancels your orders, and some exits only work while MotiveWave is open.

### 🪟 Several charts of the same instrument

Add the Trade Panel to every chart where you want to see and manage your orders, but press **Activate** on **one** of them only.

- The chart you activated places and manages the orders: its **DEEPCHARTS** button shows a 🟢 green dot.
- The other charts of the same instrument become mirrors (🔵 blue dot). They show the same order lines, and you can place, drag and cancel orders from them, all through the activated chart.
- This also works with Cross Trade: for example, a chart of NQ that trades MNQ.
- With several accounts on the instrument, every chart of it shows and trades the account picked in the panel (see [Several accounts](#-several-accounts)).
- If the panel title shows **"inactive: press Activate"**, the strategy is not active on any chart.

### 🔀 Several instruments

Activate the Trade Panel once on a chart of each instrument (for example NQ and ES). There is one panel window for all of them:

- **Click on a chart** and the panel switches to that instrument, as in DeepCharts.
- Or pick the instrument in the panel's **instrument dropdown**.
- Deactivating one instrument switches the panel to another one that is still active.
- MotiveWave doesn't let an extension change a chart's instrument. If you change the symbol of a chart where the Trade Panel is active, it keeps trading the previous one and shows a notice: press **Deactivate** and **Activate** to trade the new one.

### 👥 Several accounts

Trade every account from **one chart**, switching the account in the panel, as in DeepCharts.

**Setup (once per session):**
1. Trade from your usual chart, activated with your first account.
2. For each extra account, open another tab with a chart of the same instrument, add the Trade Panel and press **Activate** with that account. MotiveWave only lets a strategy trade an account it was activated with ([rule 1](#-good-to-know-rules-that-come-from-motivewave)), so this tab is what "unlocks" the account. Then leave it in the background.

**Trading:**
- Click the panel's **Account** field (it shows a ▾ arrow when there is more than one account) and pick the account.
- **Every chart of that instrument switches to that account:** you see its orders and position, and clicks on the chart place orders on it. Clicking on the chart doesn't change the account.
- With several accounts, the account a chart is trading is written on the chart, next to the **DEEPCHARTS** button.
- A chart only shows the orders of the account picked. The other accounts keep managing their stops, targets, BE and trailing in the background; pick them again to see their orders.
- The dropdown at the top lists each instrument once (`MNQZ6 · 3 accounts`). Picking an instrument brings back the last account you used with it.
- Don't close the account tabs or remove the Trade Panel from them: that cancels the orders of that account ([rule 2](#-good-to-know-rules-that-come-from-motivewave)).
- If you also use an MT5 copier, filter it to the account you want to copy, or every account will be copied.

### 🛑 Maximum contracts

In the strategy settings, *Protections* → **Max. contracts of the account on this instrument** (0 = no limit). Each activated chart has its own settings, so each account can have its own maximum (for example the one of your prop firm).

It counts, for each side, **the open position plus every pending entry of that side**, as if they all filled. With a maximum of 3:

| You have | You try | Result |
|---|---|---|
| nothing | +2 LMT | ✅ placed (2) |
| a pending +2 LMT | +2 LMT | ❌ not placed (2 + 2 = 4) |
| a pending +2 LMT | change it to 4 | ❌ quantity not changed |
| long 3 | -2 LMT (to sell) | ✅ placed: it reduces the position |
| long 3 | +1 STP LMT | ❌ not placed |

- A refused order shows the reason in the red box on the chart, with the maximum and how many contracts there already are.
- A STP LMT is emulated by the panel: when its stop is touched, it is checked again. If it no longer fits, it is cancelled instead of triggering.
- If the position grows from outside the panel (an order from the DOM, the broker or another platform), the pending entries that no longer fit are cancelled, the newest first.
- Contracts opened outside the panel count too: the panel uses the position of the account.
- Leave it at 0 and only your broker checks the limit: the order goes out and comes back rejected.
- Your broker may be stricter than this count: it looks at where you would end up if **every** working order of one side filled. With a limit of 10, a 10-contract long with its stop and its target is fine (10 − 20 = 10 short at worst), but one more sell order on top can be rejected, even if it is meant to close. That is why the panel removes the targets before it closes.
- It can't stop orders sent outside the panel, and it doesn't close a position that is already over the maximum.

### 🚪 Closing a position

**X** on the position line and **Cancel and Flat** send a market order for the contracts the account really has, never more.

- **The targets go first, then the close.** Brokers check the account's maximum as if every working order filled. A long 8 with a stop of 8 and a target of 8 leaves no room for a close of 8 in an account limited to 10, so the panel cancels the targets, waits for the broker to confirm (2 seconds at most) and then closes. If the close is rejected, the targets come back.
- **The stop stays until the close is confirmed.** If the broker rejects the close, the position is still protected, and a red message tells you.
- **One close at a time.** While one is on its way, more clicks don't send another, and new orders are refused until it finishes.
- **No answer from the broker in 5 seconds:** a red message asks you to check the position at the broker, and you can press again.
- **Closed outside the panel** (MotiveWave's button, DOM, phone): after about 5 seconds the panel goes flat and removes the exit orders left. If you closed only a part, it adjusts the stops and targets to what is left.

⚠️ After closing a position outside the panel, don't use MotiveWave's *Close on Deactivate* option for that strategy: MotiveWave still counts the old position and could send its own close. The panel can't prevent that one.

### 🔁 Copy trading

MotiveWave rejects orders from strategies on *Trade Copier* accounts. Instead, activate the Trade Panel on your **lead account** and copy it to the other accounts with an external copier, such as your broker's or Rithmic's.

## 📌 Good to know: rules that come from MotiveWave

Some things don't depend on the panel: MotiveWave decides them for every strategy. They are easy to miss, so here they are in one place.

**1. One activated Trade Panel = one instrument + one account.**
To trade an account, the Trade Panel must be **activated** with that account on a chart of that instrument. You need one activated chart for each instrument and account you trade:

| You trade | Activated charts you need |
|---|---|
| NQ on 1 account | 1 |
| NQ on 3 accounts | 3 (one tab per account; you trade all of them from one chart) |
| NQ and ES on 3 accounts | 6 |

A Trade Panel that is added but **not activated** cannot send orders to any account. It works as a mirror (🔵) of the account picked in the panel for that instrument, whatever account its settings show.

**2. Removing, deactivating or changing the account cancels the orders.**
Closing the strategy (the **X**), pressing **Deactivate** or switching it to another account makes MotiveWave cancel **all** the orders of that strategy: entries, stops and targets, in Server and in Client mode. An open position is closed or left without protection, depending on the strategy's *Close on Deactivate* option.
👉 Leave the charts of your accounts open (they can stay in background tabs) and don't change the account of a chart with orders on it. Before changing it, use **Cancel** or **Flat** first.

**3. MotiveWave must stay open.**
MotiveWave can't leave a target, an OCO, a break even or a trailing stop at the broker. The panel manages them, so they only work while MotiveWave is running:

| | Server | Client |
|---|---|---|
| Stop of an **LMT** or **BID / ASK** entry | Sent to the broker **with** the entry, before it fills | Sent when the entry fills |
| If MotiveWave freezes, crashes or loses its connection with the entry pending | The position is born with its stop | The entry can fill **without a stop** |
| Target, OCO, BE, trailing, STP LMT, MIT | Managed by the panel | Managed by the panel |

MKT, STP and STP LMT entries work the same in both modes. **Server** is the safer choice. Its only catch: if you cancel the entry from outside the panel (phone, broker website) while MotiveWave is closed, its stop stays at the broker and could open a position later.

**4. Other MotiveWave rules**
- After a restart the Trade Panel is still on your charts, but MotiveWave **never activates strategies by itself**: press **Activate** again.
- An extension can't change a chart's instrument. If you change the symbol of a chart where the Trade Panel is active, it keeps trading the old one: press **Deactivate** and **Activate**.
- MotiveWave rejects strategy orders on *Trade Copier* accounts (see [Copy trading](#-copy-trading)).

**5. One panel window for everything.**
There is a single panel. It trades the instrument shown at the top and the account shown in its **Account** field, and so do the charts of that instrument: check them before pressing BUY or SELL. It switches instrument when you click on a chart of another instrument (unless an order is armed) or pick one at the top, and it switches account only in the **Account** field.

**6. Settings are per instrument, not per account.**
Two accounts trading NQ use the same saved NQ settings (each keeps its own changes until MotiveWave restarts). If your accounts have different sizes, check the quantity when you switch.

## ✨ Features

<table>
<tr>
<td width="62%" valign="top">

| | |
|---|---|
| 🟢 **Entries** | MKT, BID / ASK with a tick offset, LMT, STP and STP LMT (emulated on the client). Click-to-place on the chart. |
| 🎯 **OCO exits** | Stop and target in ticks, points, money, R:R or % of the initial / current balance. |
| 🧩 **Exit strategies** | Named strategies with steps. Each step has its % of the quantity, a stop (Stop / Trail / MIT) and a target (Limit / MIT). Optional risk sizing and break even. |
| ⚖️ **Risk sizing** | **Risk** mode: mark the stop and the quantity comes from your risk. The stop then snaps to the price where exactly that amount is at risk (optional). **Averaging** mode: add with a total-risk budget or a % of the locked-in profit. |
| 🛡️ **Breakeven & trailing** | BE button, auto BE, and a trailing stop with a draggable *Trail. Trigger* line. |
| 🛑 **Maximum contracts** | Per account: nothing that would go over it is placed, changed or triggered. |
| 🔗 **Order management** | Link pending orders, turn loose exits into an OCO, Cancel all, Cancel and Flat. |
| 🔀 **Several instruments** | One panel for all your charts: it follows the chart you click, or pick the instrument in its dropdown. Settings are saved per instrument. |
| 📅 **Daily P/L** | Today's realized P/L for the account and instrument, rebuilt from MotiveWave's trade history (gross, without commissions). |
| 🏷️ **Chart labels** | Entry numbers shared with their SL / TP. Exits at the same price are merged into one line and split again with #N. Optional R multiple and risk in money, %, ticks or points. |
| 🚨 **Errors on the chart** | Orders not sent and broker rejections appear for a few seconds in a red box. |
| 🌐 **Languages** | English and Spanish. |

</td>
<td width="38%" valign="top" align="center">
<img src="docs/img/panel.png" alt="Trade Panel" width="236">
</td>
</tr>
</table>

### 🏷️ Order labels on the chart

<p align="center"><img src="docs/img/chart.png" alt="Order labels on the chart" width="90%"></p>

### 🧩 Exit strategies

<p align="center"><img src="docs/img/exit-strategy.png" alt="Exit strategy editor" width="70%"></p>

## 🛠️ Building from source

Requirements:
- Windows with MotiveWave in `C:\Program Files (x86)\MotiveWave`. The SDK and JavaFX jars are taken from there.
- PowerShell. `build.ps1` downloads a portable JDK 26 the first time if it can't find one.

```powershell
.\build.ps1             # compile + engine tests + jar + install into %USERPROFILE%\MotiveWave Extensions
.\build.ps1 -NoTest     # skip the tests
.\build.ps1 -NoInstall  # only build the jar
```

The tests (`test/java/com/tradepanel/EngineTest.java`, 400+ checks) run the order engine against a simulated broker, without MotiveWave.

<details>
<summary><b>Project layout</b></summary>

| File | What it does |
|---|---|
| `TradePanelStrategy.java` | Link with the MotiveWave SDK: settings, order events, mouse, drawing |
| `TradeEngine.java` | Order engine (single thread): entries, OCO exits, exit strategies, BE, trailing, chart lines |
| `PanelWindow.java` | The floating JavaFX panel and the exit strategy editor |
| `LineFigure.java` / `LineModel.java` | Order labels on the chart |
| `Config.java` | Panel values (saved per instrument) and exit strategies (shared), in the user preferences |
| `T.java` | English / Spanish texts |

</details>

## ⚠️ Limitations

- The MotiveWave SDK has no native stop-limit, MIT or server-side OCO orders. STP LMT entries, MIT targets, trailing and the OCO between stop and target are managed by the panel, so MotiveWave must stay open.
- Activating, deactivating, accounts and restarts follow MotiveWave's rules: see [Good to know](#-good-to-know-rules-that-come-from-motivewave).
- Tested offline against a simulated broker. Check it on a simulated account with your broker before trading live.

## 💬 Community

Support, new versions and feedback in the **TRADERPATH** Discord:

<a href="https://discord.gg/VeEJzJRCRb"><img src="https://img.shields.io/badge/Discord-discord.gg%2FVeEJzJRCRb-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="discord.gg/VeEJzJRCRb"></a>

## 👤 Author

Made by **Dinamq** (Gonzaliito). Released under the [MIT License](LICENSE).

---

<details>
<summary><b>🇪🇸 Español</b></summary>

**DeepCharts Trade Panel in MotiveWave**: el panel de trading de DeepCharts dentro de MotiveWave, con los mismos botones, las mismas etiquetas de órdenes y la misma forma de trabajar.

1. Descarga [`TradePanelDeepCharts.jar`](https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest/download/TradePanelDeepCharts.jar).
2. Cópialo en `%USERPROFILE%\MotiveWave Extensions` y reinicia MotiveWave.
3. Añade la estrategia **Trade Panel (DeepCharts)** a un gráfico y pulsa **Activate**.

Novedades de la v1.0.13: los cierres ya funcionan cerca del máximo de contratos de la cuenta (el bróker cuenta también el stop y el objetivo que ya están puestos, así que el panel quita primero los objetivos, mantiene el stop y después cierra), **Cancel and Flat** cierra también las entradas que se ejecutan mientras se cancelan, un stop rechazado se reenvía haciéndole sitio y, si no entra, avisa en rojo, y las salidas nunca suman más que la posición. Desde la v1.0.3 también: un cierre ya no puede abrir una posición contraria, los clics van siempre al gráfico que estás viendo, los ajustes se guardan por activo, se puede cambiar de cuenta desde el mismo gráfico y se puede poner un máximo de contratos.

Novedades de la v1.0.3: ya no se pierden clics al colocar una orden (la etiqueta de la vista previa se quedaba con el clic, un clic sobre la etiqueta de otra orden no colocaba nada, los gráficos en pestañas o con la pantalla dividida podían ignorarlo y bastaba con mover un poco el ratón), y el P/L diario se calcula con el precio y la cantidad de las ejecuciones del día, así que cuadra con el del bróker (sin comisiones) y no vuelve a 0 al reactivar.

Novedades de la v1.0.2: el desplegable del activo cambia entre los gráficos con el Trade Panel activado (y el panel sigue al gráfico en el que pulsas), el modo Risk pone el stop donde se arriesga justo el importe, el P/L diario sale del historial de la cuenta y no se pierde al reactivar, se elige qué salida separar pulsando su número, el ajuste para desplazar el BE unos ticks a favor tiene un nombre más claro y los desplegables responden al primer clic.

El idioma se cambia en los ajustes de la estrategia (*Idioma / Language*). No está afiliado a DeepCharts ni a MotiveWave. Operar con productos apalancados conlleva un riesgo importante: pruébalo antes en una cuenta simulada.

Comunidad en Discord (soporte, novedades y otros traders): [TRADERPATH](https://discord.gg/VeEJzJRCRb).

Autor: **Dinamq** (Gonzaliito).

</details>
