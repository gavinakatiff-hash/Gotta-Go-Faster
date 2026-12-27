# Gotta Go Faster — 8-Heist Police Chase Getaway

A top-down arcade heist getaway game built with HTML5 Canvas and procedural Web Audio. Pull up outside the robbery location, wait for your **3-person crew** (Vinnie, Roxy, and Tank) to sprint out with the loot and pile into your car, then outrun the pursuing police to reach the safehouse before they catch you!

## Features

- **3-Person Crew Pickup Cutscene**: Watch all 3 crew members dash out of each robbed location with loot bags and dive into your car before flooring it.
- **8 Unique Robberies with Scaling Difficulty**:
  1. Corner Donut & Deli → Alley Garage (`EASY`, +150 coins)
  2. Quick-Mart Gas Station → Rail Yard (`EASY+`, +250 coins)
  3. Pawn & Gold Shop → River Docks (`MEDIUM`, +400 coins)
  4. Downtown Jewelry Vault → Subway Tunnel (`MEDIUM+`, +600 coins)
  5. Neon Arcade & Casino → Old Warehouse (`HARD`, +850 coins)
  6. Grand Art Museum → Harbor Ferry (`HARD+`, +1,150 coins, Helicopter spotlight)
  7. Central City Bank → Airstrip Hangar (`VERY HARD`, +1,550 coins, SWAT + Helicopter)
  8. Federal Gold Reserve → Secret Helipad (`EXTREME`, +2,500 coins, Full SWAT fleet + Helicopter)
- **Winding Corners & Arcade Drifting**: Every heist features custom sweeping curves, S-bends, and sharp turns with red/white apex rumble strips, corner chevron signs, and live turn warnings. Hold `↓ / S` or `Shift` while steering to power-slide around corners, leave tire skid marks, recharge Nitro, and release for a **Drift Mini-Turbo Boost**!
- **Active Police Pursuit**: Cruisers weave and drift through corners with flashing red/blue sirens trying to intercept your car. If the police reach you before you hit the safehouse, you're **BUSTED!**
- **Win Screen & Coin Rewards**: Reach the target safehouse to celebrate with your crew, earn heist loot + road coins + speed bonuses, and spend your stash in the **Getaway Garage** on upgrades and faster rides.

## Controls

- **Steer**: `← / →` or `A / D`
- **Drift Corners**: Hold `↓ / S` or `Shift` while steering (charges a **Drift Boost** & Nitro!)
- **Gas / Brake**: `↑ / W` (extra gas), `↓ / S` without steering (brake)
- **Nitro Boost**: `Space`
- **Pause / Mute / Music**: `P` (or `Esc`) / `M` / `N`

## Running Locally

Open `index.html` in a browser or serve statically:

```bash
python3 -m http.server 8000
```
