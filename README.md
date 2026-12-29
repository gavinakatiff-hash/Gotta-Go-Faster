# Gotta Go Faster 3D — 8-Heist Police Chase Getaway

A 3D WebGL (Three.js) open-city heist getaway game with procedural Web Audio. Pull up outside the robbery location in 3D, wait for your **3-person crew** (Vinnie, Roxy, and Tank) to sprint out with the loot and pile into your car, then drift through 90° city intersections and roadblocks to reach the safehouse before the police catch you!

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
- **Open 2D City Grid & 90° Turns (Pick Your Own Route!)**: Drive freely through city blocks and right-angle intersections—you control all steering, gas, braking, and reversing yourself! A glowing green compass arrow and live city minimap point toward the safehouse endpoint so you choose which streets and 90° corners to take.
- **Handbrake Drifting & Drift Boosts**: Hold `Shift` while turning into a 90° corner to kick the rear end out into a real 2D power slide, leave twin tire skid marks through intersections, recharge Nitro, and release for a **Drift Boost**!
- **Rear-Pursuit Police Chase**: All police cruisers and SWAT vans pursue strictly from behind along your trail through 90° corners with flashing sirens—never ambushing head-on. If they catch up to your car before you reach the safehouse, you're **BUSTED!**
- **Win Screen & Coin Rewards**: Reach the target safehouse to celebrate with your crew, earn heist loot + road coins + speed bonuses, and spend your stash in the **Getaway Garage** on upgrades and faster rides.

## Controls

- **Gas / Brake & Reverse**: `↑ / W` (gas), `↓ / S` (brake / reverse)
- **Steer 90° Corners**: `← / →` or `A / D` (100% manual steering!)
- **Handbrake Drift**: Hold `Shift` while turning (charges a **Drift Boost** & Nitro!)
- **Nitro Boost**: `Space`
- **Switch 3D Camera**: `C` (3D Chase Cam, Low Action Cam, High Overhead 3D)
- **Pause / Mute / Music**: `P` (or `Esc`) / `M` / `N`

## Running Locally

Open `index.html` in a browser or serve statically:

```bash
python3 -m http.server 8000
```
