# SPEC.md – Endless Battle – Core Game Rules (Server‑decoupled)

> **Goal** – Extract every constant, data structure, and formula that directly affects game balance, strip away MySQL/SQL queries, PHP sessions, CGI output and cron‑job scaffolding, and present the essential rules in a portable, implementation‑agnostic format.  
> **Scope** – All files under `src/` (PHP) and `init/` (SQL).  Only the logic that can be expressed without a live database connection is included.  Where a value is read from the database or rendered in HTML, the source location is noted.

---  

## 1.  Global Constants (balance‑relevant)

| Category | Constant | Value | Meaning / Use |
|----------|----------|-------|---------------|
| **Session / time** | `MAX_PLAYERS` | `500` | Upper limit of concurrent players (0 = disabled) |
| | `TIME_OUT_TIME` | `3600` | Session timeout in seconds |
| | `OFFLINE_TIME` | `600` | Seconds a player must be idle to be marked “offline” |
| | `Btl_Intv` | `3` | Seconds the battle engine waits between rounds (throttling) |
| | `Move_Intv` | `15` | Seconds between map‑move checks (larger maps can lower) |
| **Bank / finance** | `BankRqLv` | `30` | Minimum level to open a bank account |
| | `BankRqMoney` | `1500000` | Minimum cash required to open a bank account |
| | `BankFee` | `100000` | One‑time fee for opening a bank account |
| **Organisation** | `OrganizingCost` | `5000000` | Cost to create an organisation |
| | `OrganizingFame` | `5` | Required fame (positive) |
| | `OrganizingNotor` | `-5` | Required notoriety (negative) |
| | `Org_War_Cost` | `200000` | War‑hour cost for an organisation |
| **Military power (Tickets)** | `ticketMax` | `50000` | Upper bound of a player’s ticket total |
| | `dailyTicketLim` | `2500` | Daily ticket‑investment cap |
| | `ticketCost` | `2000` | Price of one ticket point (cash → tickets) |
| **Weapon / equipment caps** | `Max_Wep_Exp` | `25000` | Upper limit of weapon experience (state + 100 %) |
| | `Min_Wep_Exp` | `-10000` | Lower limit (state ‑ 100 %) |
| **Unit stats** | `Max_HP` | `10` | HP multiplier – higher values make %‑recovery weaker |
| | `Max_EN` | `10` | EN multiplier – same logic as HP |
| **Modification (blue‑print) costs** | `Mod_HP_Cost` | `50000` | Base price to increase a unit’s HP |
| | `Mod_HP_UCost` | `250000` | Up‑grade price for high‑HP units |
| | `Mod_EN_Cost` | `50000` | Base price to increase a unit’s EN |
| | `Mod_EN_UCost` | `250000` | Up‑grade price for high‑EN units |
| | `Mod_MS_base_success` | `0` | Base success‑rate for modification (0‑100) |
| | `Mod_MS_cpt_cost` | `250000` | Cost per modification point |
| | `Mod_MS_vpt_cost` | `10` | Victory‑point cost per modification point |
| | `Mod_MS_cpt_penalty` | `0.25` | Success‑rate penalty per point (percentage) |
| | `Mod_MS_cpt_bonus` | `0.25` | Success‑rate bonus per point (percentage) |
| | `Mod_MS_pequip_c` | `2.5` | Success‑coefficient for equipment synthesis: `((100‑MS_lvl)*coeff/100)*100%` |
| **Hangar** | `Hangar_Price` | `100000` | Storage fee per hangar entry |
| | `Hangar_Limit` | `25` | Maximum Hangar slots per player (resource heavy) |
| **Repair** | `RepairHPCost` | `5` | Cash to restore 1 HP at a factory |
| | `RepairENCost` | `5` | Cash to restore 1 EN at a factory |
| | `EmergencyCost` | `50` | Cost of an emergency sortie (multiplied by unit level) |
| | `RepairEqCondCost` | `500` | Cash to restore 0.01 % equipment condition |
| | `RepairEqCondMax` | `0` | Cap on equipment‑condition recovery (0 = ±0 %, –1000 = ‑10 %, +1000 = +10 %) |
| **Alloy conversion** | `VPt2AlloyReq` | `1000` | Victory points required for one alloy |
| | `AlloyID` | `'800690'` | Database ID for alloy weapons |
| | `AlloyPoints` | `50` | Conversion points per alloy |
| **TFD (method) cost coefficient** | `TFDCostCons` | `5000` | Formula: `[2^(level)] * cost coefficient` |
| **Notoriety ignore** | `NotoriousIgnore` | `-25` | Attacks against players whose notoriety ≤ this value are silently suppressed |
| **Race change** | `ModChType_Cost` | `1000000` | Cost to change a race |
| **Chat / UI** | `SpeakIntv` | `5` | Minimum seconds between player messages |
| | `ChatShow` | `30` | Number of chat lines displayed on screen |
| | `ChatAutoRefresh` | `60` | Seconds between automatic chat refreshes |
| **Battle system coefficients** (from `config.php`) | `Damage_MS_Bias` | `1` | When attacker = defender, weapon attack power is used as‑is |
| | `Damage_MS_Sense` | `40` | Sensitivity: extra damage per +X attacker‑defender difference |
| | `Damage_Pi_Bias` | `1` | Pilot‑level bias (same pattern as MS) |
| | `Damage_Pi_Sense` | `100` | Pilot‑level sensitivity |
| | `Acc_MS_Bias` | `1` | Accuracy bias for MS |
| | `Acc_MS_Sense` | `40` | Accuracy sensitivity for MS |
| | `Acc_Pi_Bias` | `0.8` | Accuracy bias for pilot |
| | `Acc_Pi_Sense` | `100` | Accuracy sensitivity for pilot |
| | `Eq_Damage_Co` | `1` | Equipment condition‑damage coefficient |
| | `Eq_Damage_On_Co` | `25` | Online‑battle condition‑damage multiplier (suggested 50) |
| | `Eq_Damage_Off_lim` | `1000` | Maximum condition loss when offline; 1000 → at most +10 % condition |
| | `Eq_Damage_Ex` | `20` | Extra condition points subtracted when a unit is destroyed |
| | `Eq_Cond_Bonus_Basic` | `5` | Base equipment‑condition growth per battle |
| | `Eq_Cond_Bonus_ExCo` | `5` | Multiplicative bonus on condition growth when winning |
| | `Eq_Damage_IgnoreLv` | `50` | LV‑protect: characters below this LV have condition ignored |
| | `Eq_Damage_ReduceLvGap` | `20` | If attacker LV > defender LV + 20, condition loss is halved |
| | `Exp_Multiplier` | `1` | Global multiplier for experience & money gains; `VPt2AlloyReq` is divided by this value |

> **Note** – All constants above live in `src/config.php` (see the `global` declarations).  They are pure numbers; no DB row is required to read them.

---  

## 2.  Core Data Structures (tables / in‑memory objects)

| Structure | Fields (most balance‑relevant) | Source |
|-----------|--------------------------------|--------|
| **Player (general info)** | `username`, `cash`, `tickets`, `level`, `hp`, `en`, `hpmax`, `enmax`, `fame`, `notoriety`, `coordinates`, `organization`, `rights`, `btltime` (last battle timestamp) | `v2a_phpeb_user_general_info` (SQL) |
| **Player map tile** | `map_id`, `type`, `occprice`, `hpmax`, `at`, `de`, `ta`, `max_at`, `max_de`, `max_ta`, `wepa`, `movement` (encoded path), `area` (e.g. “A1N”) | `v2a_phpeb_sys_map` (SQL) |
| **Unit (MS)** | `sp_id`, `msname`, `needlv`, `cost`, `area_req`, `local_ticket`, `global_ticket`, `ticket_cost`, `s_hpmax`, `s_enmax`, `atf`, `def`, `ref`, `taf`, `hprec`, `enrec`, `image`, `wepa/wepb/wepc/eqwep/p_equip` (weapon/equip details) | `phpeb_sys_ms` / `phpeb_sys_ms_setinf` / `phpeb_sys_ms_setpreq` (SQL) |
| **Equipment** | `exp` (condition), `complexity`, `atk`, `hit`, `rd`, `enc` (EN cost), `range`, `attrb`, `spec` | Stored as “<!>”‑separated strings in MS rows |
| **Organisation** | `id`, `name`, `color`, `funds`, `license`, `request_list`, `groupa/b/c`, `operation`, `optmissioni` | `v2a_phpeb_organization` (SQL) |
| **War (conflict)** | `war_id`, `t_start`, `t_end`, `a_org`, `b_org`, `ticket_a`, `ticket_b`, `mission`, `victory` | `v2a_phpeb_user_war` (SQL) |
| **Hangar slot** | `h_user`, `h_msuit`, `hp`, `hpmax`, `en`, `enmax`, `s_ms_custom`, `wepa`, `wepb`, `wepc`, `eqwep`, `p_equip` | `v2a_phpeb_user_hangar` (SQL) |
| **Ticket loss computation (battle)** | See **Formulas** section – derived from MS `needlv`, `price`, equipment `complexity`, player `level`, `hpmax`, `enmax`. | `src/battle-2.php` lines 409‑418 |

> **Decoupling** – All fields listed can be materialised in any language or in‑memory structure; the SQL‑specific “ENGINE=MyISAM” and session handling have been omitted.

---  

## 3.  Critical Formulas (balance‑impacting, session‑free)

### 3.1  Ticket‑loss on battle (per unit)

```
ticketLoss_i = ( MS.needlv * 4 )
               + ( log( MS.price ) )² * 0.5
               + ( Eq.A.complexity )² * 2
               + Player.level
               + Player.hpmax * 0.002
               + Player.enmax * 0.04
```

* If the player is defending and in the `Defenders` list → `ticketLoss_i *= 0.5`.
* If `VictoryFlag == 0` (draw) → `ticketLoss_i *= 0.05`.
* If (`VictoryFlag == 1 && i == 'Pl') or (`VictoryFlag == 2 && i == 'Op'`) → `ticketLoss_i = 0`.
* Finally: `ticketLoss_i = ceil( ticketLoss_i / 15 )`.

*Source*: `src/battle-2.php` lines 409‑418.

### 3.2  Area defensive power (used in `battle.php`)

```
Area_Pi = ceil( User.tickets * 0.0025 )
```

*Result* is the “Pi” (defence‑power) value that influences hit chance.

*Source*: `src/battle.php` line 56.

### 3.3  Equipment condition damage (per attack)

Base impact:

```
Eq_Impact = 5 * Eq_Damage_Co * Eq_Damage_On_Co      (online)   // or 5 * Eq_Damage_Co (offline)
```

Modifications:

* If `VictoryFlag` includes a win/lose flag, add `Eq_Damage_Ex`.
* If attacker level > defender level + `Eq_Damage_ReduceLvGap` → halve the impact.
* If defender LV < `Eq_Damage_IgnoreLv` → set impact to 0.

*Source*: `src/battle-2.php` lines 501‑518, 617‑624.

### 3.4  Upgrade / purchase cost (machine‑body)

* **Cash cost** = `setMS.cost` (stored in `phpeb_sys_ms_setinf`).
* **Ticket cost** = `setMS.ticket_cost` (same row).
* **Area requirement** = number of occupied map tiles the organisation controls (`area_req`).
* **Local ticket check** = tickets currently present at the player’s coordinates.
* **Global ticket check** = sum of tickets across all tiles owned by the organisation.

All three checks (`localTickets`, `globalTickets`, `occupiedAreas`) are performed in `src/buysetms.php` lines 271‑273, but the *numeric* rules are the three constants above.

### 3.5  Modification success chance

```
baseSuccess = Mod_MS_base_success   // 0‑100 (as set)
perPointPenalty = Mod_MS_cpt_penalty   // 0.25 % per point
perPointBonus = Mod_MS_cpt_bonus      // 0.25 % per point
adjustedSuccess = baseSuccess
                   - (modPoints * perPointPenalty)
                   + (modPoints * perPointBonus)
```

If `Mod_MS_pequip_c` is involved (equipment synthesis) the formula becomes:

```
successRate = ((100 - MS_level) * Mod_MS_pequip_c / 100) * 100%
```

*Source*: `src/config.php` lines ?? (the constants) and `src/buysetms.php` modification logic.

### 3.6  Experience / money multiplier

All XP and cash gains are multiplied by `Exp_Multiplier` (default 1).  
The alloy conversion rate is adjusted:

```
VPt2AlloyReq_adj = floor( VPt2AlloyReq / Exp_Multiplier )
```

*Source*: `src/config.php` line 138‑139 (auto‑adjust after the multiplier is set).

---  

## 4.  Round / Time‑Progress Logic (what drives the “game tick”)

| Trigger | Description | Single‑player conversion |
|---------|-------------|--------------------------|
| **Session timeout** | If `current_time - player.btltime > TIME_OUT_TIME (3600 s)` the player is forced to re‑authenticate. | In a single‑player mode the check can be replaced by “if no action for 3600 s, end the turn”. |
| **Offline status** | If `current_time - player.last_activity > OFFLINE_TIME (600 s)` the player is marked “resting” and some battle penalties apply (e.g., reduced ticket loss). | Replace with a turn‑based condition: “if the player has not moved/attacked for 10 turns, treat as offline”. |
| **Battle interval** | `Btl_Intv = 3 s` minimum wait between battle resolutions (throttles CPU). | In single‑player, simply allow one battle per player turn; no artificial delay needed. |
| **Move interval** | `Move_Intv = 15 s` between map‑move checks. | Per‑turn movement; no hard‑coded seconds. |
| **Daily ticket limit** | `dailyTicketLim = 2500` caps total tickets a player may invest per real‑world day. | In a turn‑based setting, reset the counter at the start of each “day” turn. |
| **War timing** | Wars have `t_start` / `t_end` timestamps; missions can be active only within that window. | Replace with turn numbers: war active while `turn >= warStartTurn && turn <= warEndTurn`. |
| **Chat auto‑refresh** | `ChatAutoRefresh = 60 s` pushes new messages every minute. | In single‑player, fetch new messages at the beginning of each turn. |

> **Unclear / hard‑coded in UI** – The following places contain formulas that are *written directly into HTML* or are tightly coupled to the PHP output layer.  Their exact line numbers are given so you can locate the source if you need to refactor them later.

| File | Line(s) | What’s hard‑coded |
|------|----------|-------------------|
| `src/battle.php` | **56** | `Area_Pi = ceil($Area["User"]["tickets"] * 0.0025);` |
| `src/battle-2.php` | **409‑418** | Ticket‑loss arithmetic (see Formula 3.1) |
| `src/battle-2.php` | **501‑518** | Equipment damage impact (Formula 3.3) |
| `src/battle-2.php` | **617‑624** | LV‑ignore & reduction logic |
| `src/buysetms.php` | **271‑273** | Local / global ticket validation messages |
| `src/buysetms.php` | **179‑182** | UI display of `ticket_cost`, `local_ticket`, `global_ticket` (pure output) |
| `src/battle.php` | **1040‑1043** | Ticket numbers rendered in HTML (`<font id=ticket_pl>…</font>`) |
| `src/organization.php` | **1001‑1002** | Capping `ticket_a` between 1 and `ticketMax` (business rule, not pure formula) |
| `src/config.php` | **131‑138** | All battle‑coefficents (these are *config* values, not hard‑coded in HTML, but they are read at runtime; keep them in a constants file for decoupling). |

> **How to use this info** – When you re‑implement the game without PHP/MySQL, copy the constant values into a constants module, replace the SQL‑driven structures with plain arrays/objects, and apply the formulas exactly as written.  The “hard‑coded in HTML” rows are UI‑only; you may ignore them or move the displayed numbers to your own UI layer.

---  

## 5.  How to turn the game into a *single‑machine, turn‑based* version

1. **Initialize constants** – Load the table above into a `config.php`-like file (no DB required).  
2. **Materialise the player state** – Create an object/struct with: `cash, tickets, level, hp, en, hpmax, enmax, coordinates, organization, rights`.  
3. **Map tiles** – Store a simple 2‑D grid (`map_id → {type, hpmax, at, de, ta, occupiedBy, tickets}`).  The `area_req` for an upgrade is just “how many tiles does the organisation control?”.  
4. **Turn sequence**  
   * **Start of turn** – Reset any per‑day counters, check offline status (if > OFFLINE_TIME → “resting”).  
   * **Player actions** – Move, modify, buy a unit, start a battle.  
   * **Battle resolution** – Use Formulas 3.1‑3.3 to compute ticket loss and equipment damage; update the involved units’ HP/EN and tickets.  
   * **End of turn** – Apply HP/EN natural recovery (base rates from `config.php`: `HP_BASE_RECOVERY = 0.0033` of max HP per turn, `EN_BASE_RECOVERY = 0`).  
5. **Win condition** – When a player’s tickets reach 0 or all units are destroyed, the game ends (or the player is “offline”/eliminated).

---  

### TL;DR

* **Constants** – `config.php` + SQL table prefixes – listed in section 1.  
* **Data structures** – Player, map tile, unit/MS, equipment, organisation, war, hangar – section 2.  
* **Formulas** – Ticket loss (3.1), area defence (3.2), equipment damage (3.3), upgrade costs (3.4), modification success (3.5), experience multiplier (3.6) – section 3.  
* **Round logic** – session timeout, offline detection, battle/move intervals, daily ticket limit, war windows – section 4.  
* **HTML‑hard‑coded bits** – listed in section 5 with file + line numbers, to be moved out if you need a pure‑logic implementation.

Feel free to copy the tables above into your own specification document; they contain everything needed to rebuild the balance‑critical parts of *Endless Battle* without any server‑side coupling.
