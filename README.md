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

<p align="center"><sub>
  Not affiliated with, endorsed by or connected to DeepCharts or MotiveWave. All trademarks belong to their owners.<br>
  Trading futures and other leveraged products involves substantial risk. Test on a simulated account first.
</sub></p>

<p align="center">
  <a href="#-install">Install</a> ·
  <a href="#-before-you-trade">Before you trade</a> ·
  <a href="#-how-to-use-it">How to use it</a> ·
  <a href="#-motivewave-limitations">MotiveWave limitations</a> ·
  <a href="#-troubleshooting">Troubleshooting</a> ·
  <a href="#-whats-new">What's new</a> ·
  <a href="#-español">Español</a>
</p>

---

## 🚀 Install

1. **Download** [`TradePanelDeepCharts.jar`](https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest/download/TradePanelDeepCharts.jar).
2. **Copy** it to `%USERPROFILE%\MotiveWave Extensions` and restart MotiveWave.
3. **Add** the strategy **Trade Panel (DeepCharts)** to a chart (menu *MotiveWave Custom*).
4. Press **Activate**. The **DEEPCHARTS** button at the bottom right of the chart shows or hides the panel.

**To update:** close your positions and MotiveWave, replace the file, open MotiveWave and press **Activate** again on each chart.

## ✅ Before you trade

The panel needs these to work properly:

- [ ] **The strategy is activated.** MotiveWave never activates it by itself, so press **Activate** after every restart.
- [ ] **The instrument and the account in the panel are the right ones.** BUY and SELL trade what the panel shows.
- [ ] **Server mode is selected**, so the stop of an LMT entry is at the broker before the entry fills.
- [ ] **Max. contracts is set** to your account's limit (strategy settings → *Protections*).
- [ ] **The PC won't go to sleep.** While it sleeps the panel can't react: no OCO, BE or trailing.
- [ ] **You know how to close from your broker's platform**, in case MotiveWave freezes or disconnects.
- [ ] **You have tried a full trade on a simulated account:** entry, stop, target and close.

## 🎮 How to use it

If you know DeepCharts, you already know this panel.

<table>
<tr>
<td width="66%" valign="top">

| To | Do this |
|---|---|
| Enter now | **MKT**, or **BID / ASK** with a tick offset |
| Enter at a price | Press **LMT**, **STP** or **STP LMT** and click the chart. Esc cancels |
| Move an order | Drag its label |
| Add a stop or target | Drag the **SL** or **TP** button of the label |
| Protect every entry | Turn on **OCO Strategy**: ticks, points, money, R:R or % of balance |
| Use several stops and targets | Create an **exit strategy** (⚙ next to *Mode*) |
| Size by risk | Change **Qty** to **Risk**: mark the stop and it works out the contracts |
| Add to a position | **Averaging**: with a total risk budget or part of the locked-in profit |
| Move the stop to the entry | **BE**, or the automatic **BE.** and **Trail.** |
| Split merged exits | Click a number of the badge (`2•3•1`), then **#N** |
| Cancel pending orders | **Cancel** |
| Close everything | **Cancel and Flat**, or the **X** of the position |

The panel also shows the daily P/L of the account and instrument (gross, without commissions). Language (English / Spanish), labels and order options are in the strategy settings.

</td>
<td width="34%" valign="top" align="center">
<img src="docs/img/panel.png" alt="Trade Panel" width="220">
</td>
</tr>
</table>

<p align="center"><img src="docs/img/chart.png" alt="Order labels on the chart" width="80%"></p>

<details>
<summary><b>See the exit strategy editor</b></summary>

Each step has its % of the quantity, a stop (Stop / Trail / MIT) and a target (Limit / MIT).

<p align="center"><img src="docs/img/exit-strategy.png" alt="Exit strategy editor" width="70%"></p>

</details>

### 🪟 Several charts and instruments

- **Several charts of one instrument:** add the panel to all of them, but **activate only one** (🟢 green dot). The others are mirrors (🔵 blue dot): you see the same orders and can trade from them too.
- **Several instruments:** activate one chart of each. There is a single panel window, and it follows the chart you click.
- Quantity, SL / TP and the other values are saved **per instrument**, not per account. If your accounts have different sizes, check the quantity when you switch.

### 👥 Several accounts

You can trade all your accounts from one chart, but each one has to be unlocked first:

1. Activate your usual chart with your first account.
2. For each extra account, open another tab with the same instrument, add the panel and activate it with that account. Leave that tab open in the background.
3. Pick the account in the panel's **Account** field. Every chart of that instrument switches to it.

| You trade | Activated charts |
|---|---|
| NQ on 1 account | 1 |
| NQ on 3 accounts | 3 |
| NQ and ES on 3 accounts | 6 |

The accounts you are not looking at keep their stops, targets, BE and trailing running.

**Copy trading:** MotiveWave rejects strategy orders on its *Trade Copier* accounts. Trade your lead account with the panel and copy it with an external copier. If the copier reads every account, filter it to the one you want.

### 🛑 Maximum contracts

Set it in the strategy settings → *Protections* (0 = no limit). Each activated chart has its own. The panel counts the **open position plus the pending entries of that side** and doesn't place, change or trigger anything that goes over it.

Your broker's own check is different: it also counts the stops and targets that are working. With a limit of 10, a long of 10 with its stop and target is accepted, but one more sell order can be rejected.

The panel can't stop orders sent from outside it, and it doesn't close a position that is already over the maximum.

### 🚪 Closing a position

- The panel cancels the targets, **keeps the stop**, and sends a market order for what the account really has.
- If the broker rejects the close, or doesn't answer in 5 seconds, you get a **red message**. Check the position and press again.
- If you close from **outside the panel**, it notices in about 5 seconds and removes the exits left over. Don't close from both places at once: the two orders can cross.

## 🚧 MotiveWave limitations

These rules come from MotiveWave and apply to every strategy. The panel can't change them.

| Limitation | What it means for you |
|---|---|
| **One activation = one instrument + one account** | You need an activated chart for each combination you trade. |
| **Deactivating, removing the strategy or changing the account of its chart cancels all its orders**, stops included | Close or cancel first. An open position is closed or left **without a stop**, depending on *Close on Deactivate*. |
| **No OCO, BE, trailing, STP LMT or MIT at the broker** | The panel does all of that, so **MotiveWave must stay open and connected**. Once the entry fills, the stop and a normal target are at the broker, but **if one fills while MotiveWave is down, the other stays working** and could open a new position: cancel it from the broker. |
| **No activation after a restart** | Press **Activate** on each chart. |
| **An extension can't change the symbol of a chart** | If you change it, the panel keeps trading the old one until you press **Deactivate** and **Activate**. |
| **A position closed outside is still counted by the strategy** | After that, don't use *Close on Deactivate*: it could send a second close. |
| **Strategy orders are rejected on *Trade Copier* accounts** | Use an external copier. |

**Server or Client?** It only changes the stop of **LMT** and **BID / ASK** entries:

| | Server (recommended) | Client |
|---|---|---|
| When the stop is sent | With the entry | When the entry fills |
| MotiveWave fails while the entry is pending | The position has its stop | The entry can fill **without a stop** |
| Watch out for | If you cancel the entry from outside while MotiveWave is closed, cancel its stop too | MotiveWave has to be running when it fills |

## 🩺 Troubleshooting

| Problem | What to do |
|---|---|
| The title says **"inactive: press Activate"** | Press **Activate** on a chart of that instrument. |
| My orders don't show | Check the instrument and the **Account** field: a chart only shows the account picked. |
| An account isn't in the list | Activate a chart with it: see [Several accounts](#-several-accounts). |
| **"Rejected by the broker"** | Usually the contract limit, the margin or the market hours. Check the working orders. |
| A red message says contracts have **no stop** | Place a stop or close **right away**, from the broker if needed. |
| MotiveWave is frozen or closed with a position open | Manage the position from your broker's platform, and cancel the stop and target left over. Don't keep clicking in MotiveWave. |
| Anything else | Send the latest file of `%APPDATA%\MotiveWave\output` on [Discord](https://discord.gg/VeEJzJRCRb) **by private message**: it contains your account numbers and username. |

## 🆕 What's new

**v1.0.13**, with everything since v1.0.3:

- **Safer closes:** they work near the contract limit, check the real account so they don't open the opposite position, and no longer freeze the panel when rejected.
- **Safer stops:** a rejected stop is sent again, partial fills are protected, and exits never cover more than the position.
- **Several accounts** from one chart, with a **maximum of contracts** for each.
- **Settings saved per instrument.**
- **Clicks** always go to the chart you see, at the right price.

Earlier versions and all the details are in [Releases](https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases).

## 🛠️ Build from source

You need Windows, PowerShell and MotiveWave in `C:\Program Files (x86)\MotiveWave`. The script downloads a portable JDK 26 if it can't find one.

```powershell
.\build.ps1             # compile, test, and install
.\build.ps1 -NoTest     # skip the tests
.\build.ps1 -NoInstall  # only build the jar
```

The 550+ checks run the order engine against a **simulated broker**, without MotiveWave.

<details>
<summary><b>Project layout</b></summary>

| File | What it does |
|---|---|
| `TradePanelStrategy.java` | Link with the MotiveWave SDK: settings, order events, mouse, drawing |
| `TradeEngine.java` | Order engine: entries, exits, BE, trailing, closing |
| `PanelWindow.java` | The panel and the exit strategy editor |
| `LineFigure.java` / `LineModel.java` | Order labels on the chart |
| `Config.java` | Saved values |
| `T.java` | English / Spanish texts |

</details>

---

## 🇪🇸 Español

<details>
<summary><b>Guía rápida en español</b></summary>

### Instalar

1. Descarga [`TradePanelDeepCharts.jar`](https://github.com/Dinamq/deepcharts-trade-panel-motivewave/releases/latest/download/TradePanelDeepCharts.jar) y cópialo en `%USERPROFILE%\MotiveWave Extensions`.
2. Reinicia MotiveWave y añade la estrategia **Trade Panel (DeepCharts)** a un gráfico (menú *MotiveWave Custom*).
3. Pulsa **Activate**. El idioma se cambia en los ajustes de la estrategia (*Idioma / Language*).

### Antes de operar

- Pulsa **Activate** cada vez que reinicies MotiveWave: no se activa solo.
- Comprueba el activo y la cuenta que muestra el panel.
- Usa el modo **Server**: el stop de una entrada LMT llega al bróker junto con ella.
- Pon el máximo de contratos de tu cuenta en los ajustes → *Protecciones*.
- Evita que el PC entre en suspensión.
- Ten a mano la plataforma de tu bróker por si MotiveWave se congela.
- Prueba una operación completa en una cuenta simulada.

### Limitaciones de MotiveWave

- **Cada gráfico activado sirve para un activo y una cuenta.** Para NQ en 3 cuentas necesitas 3 gráficos activados; después operas todas desde uno, eligiendo la cuenta en el campo **Cuenta**.
- **Desactivar, quitar la estrategia o cambiar la cuenta de su gráfico cancela todas sus órdenes**, también los stops. Cierra o cancela antes.
- **MotiveWave tiene que seguir abierto y conectado.** El OCO, el BE, el trailing y las STP LMT los gestiona el panel. Con la entrada ejecutada, el stop y el objetivo normales están en el bróker, pero **si salta uno con MotiveWave caído, el otro sigue puesto** y podría abrir otra posición: cancélalo desde el bróker.
- **Si cambias el símbolo de un gráfico activado**, sigue operando el anterior hasta que pulses **Deactivate** y **Activate**.
- **Si cierras fuera del panel**, tarda unos 5 segundos en enterarse. No cierres desde los dos sitios a la vez ni uses después *Close on Deactivate*.
- **No admite órdenes de estrategias en cuentas *Trade Copier*.** Usa un copiador externo.

</details>

---

<p align="center">
  Questions, ideas or bugs? Join <a href="https://discord.gg/VeEJzJRCRb"><b>TRADERPATH on Discord</b></a>.<br>
  Made by <b>Dinamq</b> (Gonzaliito) · <a href="LICENSE">MIT License</a>
</p>
