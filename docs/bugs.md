# Known Bugs / Issues

## Open
1. **Upgrade stats are partially unused**
   - `unitHpMult` / `unitDmgMult` are tracked but not consistently applied to spawned unit combat stats.
   - Impact: reward progression feels weaker than expected.

3. **Territory modifiers mostly cosmetic**
   - Modifier strings display on map but are not systematically translated into runtime battle effects.
   - Impact: campaign choices feel less distinct.


## Resolved
1. **Units rendered as generic blocks with weak readability**
   - Replaced block-only bodies with class-specific silhouettes and commander portrait chips.
   - Added attack/heal/hit visuals so combat intent is readable at a glance.


2. **Units could pass through enemy base instead of sieging**
   - Units now stop at base assault distance and continue attacking until blocked, dead, or base destruction.

3. **Units could appear to attack enemy base without reducing base HP**
   - Root cause fixed in combat sequencing: base-contact state is now computed after movement/clamping so base attacks can fire reliably each cooldown tick and HP/UI/result states update correctly.
   - Follow-up fix: base-contact attacks now ignore stale target references after the target has already died, so dead blockers cannot suppress base damage.

4. **Learning battle enemy base health bar could overflow above 100%**
   - Ashen Ford adds bonus enemy base HP for onboarding, but the UI health-bar denominator only used base HP plus difficulty HP.
   - Battle state now stores `enemyMaxBase` when the battle is created, and the enemy health bar uses that same max value.

5. **Balance harness could softlock/timeout forever**
   - The harness autoplay could stall around hero/base blocking and continue fighting without exposing either base.
   - Harness combat now mirrors delayed hero respawns, shrine income, tactical enemy spawning, and post-move base-contact checks; current runs resolve with zero softlocks/timeouts, but target checks show tuning is player-favored.

6. **Enemy AI was mostly random**
   - Enemy spawns now inspect player front pressure, base danger, player unit composition, shrine control, and commander strengths before selecting an affordable response.

