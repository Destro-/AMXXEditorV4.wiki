<table>
  <thead>
    <tr>
      <th>Var Name</th>
      <th>Value Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pev_classname</td>
      <td>String</td>
      <td>

Type of entity *(Value of this controls what code handles the entity's think at `pev_nextthink`)*.
      </td>
    </tr>
    <tr>
      <td>pev_globalname</td>
      <td>String</td>
      <td>

This is the name of the global variable *(set by an `env_global entity`)* that can be used to control the state of the entity.
<br><br>
See [Tutorial: Globals](https://twhl.info/wiki/page/Tutorial%3A_Globals)
      </td>
    </tr>
    <tr>
      <td>pev_model</td>
      <td>String</td>
      <td>

The model of the entity.
      </td>
    </tr>
    <tr>
      <td>pev_target</td>
      <td>String</td>
      <td>

Entity that this entity is handling.
      </td>
    </tr>
    <tr>
      <td>pev_targetname</td>
      <td>String</td>
      <td>

The name given to this entity that another entity searches for to handle it.
      </td>
    </tr>
    <tr>
      <td>pev_netname</td>
      <td>String</td>
      <td>

Player or NPC name. _(only read for players)_
      </td>
    </tr>
    <tr>
      <td>pev_message</td>
      <td>String</td>
      <td>

Text triggered by the entity.
      </td>
    </tr>
    <tr>
      <td>pev_noise</td>
      <td>String</td>
      <td>

Noise variables do different things for different ents.
      </td>
    </tr>
    <tr>
      <td>pev_noise1</td>
      <td>String</td>
      <td>

Reserved for game mod. _(This is the move sound for doors)_.
      </td>
    </tr>
    <tr>
      <td>pev_noise2</td>
      <td>String</td>
      <td>

Reserved for game mod. _(This is the stop sound for doors)_.
      </td>
    </tr>
    <tr>
      <td>pev_noise3</td>
      <td>String</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_viewmodel2</td>
      <td>String</td>
      <td>

The weapon model displayed to the character in first person *(`v_` models)*.
      </td>
    </tr>
    <tr>
      <td>pev_weaponmodel2</td>
      <td>String</td>
      <td>

The weapon model other players see as the weapon being carried by the player *(`p_` models)*.
      </td>
    </tr>
    <tr>
      <td>pev_viewmodel</td>
      <td>*String<br>(AllocString)</td>
      <td>

> [!CAUTION]
> **Use pev_viewmodel2.**<br>
> The weapon model displayed to the character in first person *(`v_` models)*.
      </td>
    </tr>
    <tr>
      <td>pev_weaponmodel</td>
      <td>*String<br>(AllocString)</td>
      <td>

> [!CAUTION]
> **Use pev_weaponmodel2.**<br>
> The weapon model other players see as the weapon being carried by the player *(`p_` models)*.
      </td>
    </tr>
    <tr>
      <td>pev_chain</td>
      <td>Entity</td>
      <td>

Chain searches for [EngFunc_EntitiesInPVS](FakeMeta-Functions#engfunc_entitiesinpvs).
      </td>
    </tr>
    <tr>
      <td>pev_dmg_inflictor</td>
      <td>Entity</td>
      <td>

The entity that dealt damage to this entity. _(If a gun deals the damage the gun's pev_owner is the entity who dealt the damage)_.
      </td>
    </tr>
    <tr>
      <td>pev_enemy</td>
      <td>Entity</td>
      <td>

Enemy, used for NPCs.
      </td>
    </tr>
    <tr>
      <td>pev_aiment</td>
      <td>Entity</td>
      <td>

Entity pointer when `MOVETYPE_FOLLOW`.
<br><br>
**Example:**
```c
set_pev(ent,pev_movetype,MOVETYPE_FOLLOW);
set_pev(ent,pev_aiment,index);
```
<br>
      </td>
    </tr>
    <tr>
      <td>pev_owner</td>
      <td>Entity</td>
      <td>

Parent of this entity. For weapons, this entity is the player _(the entity state is not sent to the owner)_.
      </td>
    </tr>
    <tr>
      <td>pev_groundentity</td>
      <td>Entity</td>
      <td>

The index of the entity we're standing on.
      </td>
    </tr>
    <tr>
      <td>pev_euser1</td>
      <td>Entity</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_euser2</td>
      <td>Entity</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_euser3</td>
      <td>Entity</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_euser4</td>
      <td>Entity</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_impacttime</td>
      <td>Float</td>
      <td>

See [Parametric Move](Parametric-Move)
      </td>
    </tr>
    <tr>
      <td>pev_starttime</td>
      <td>Float</td>
      <td>

See [Parametric Move](Parametric-Move)
      </td>
    </tr>
    <tr>
      <td>pev_idealpitch</td>
      <td>Float</td>
      <td>

See [EngFunc_ChangePitch](FakeMeta-Functions#engfunc_changepitch).
      </td>
    </tr>
    <tr>
      <td>pev_ideal_yaw</td>
      <td>Float</td>
      <td>

See [EngFunc_ChangeYaw](FakeMeta-Functions#engfunc_changeyaw).
      </td>
    </tr>
    <tr>
      <td>pev_pitch_speed</td>
      <td>Float</td>
      <td>

See [EngFunc_ChangePitch](FakeMeta-Functions#engfunc_changepitch).
      </td>
    </tr>
    <tr>
      <td>pev_yaw_speed</td>
      <td>Float</td>
      <td>

See [EngFunc_ChangeYaw](FakeMeta-Functions#engfunc_changeyaw).
      </td>
    </tr>
    <tr>
      <td>pev_ltime</td>
      <td>Float</td>
      <td>

Internal use for `MOVETYPE_PUSH` physics _(SV_Physics_Pusher() ReHLDS)_.
      </td>
    </tr>
    <tr>
      <td>pev_nextthink</td>
      <td>Float</td>
      <td>

The time _(in relevance to get_gametime())_ of the next time this entity's think will be called.
      </td>
    </tr>
    <tr>
      <td>pev_gravity</td>
      <td>Float</td>
      <td>

**0.0** = No gravity
<br>
**1.0** = Normal Gravity
<br><br>
Values are not limited to **0.0** through **1.0**
      </td>
    </tr>
    <tr>
      <td>pev_friction</td>
      <td>Float</td>
      <td>

&nbsp; **0.0** = No Friction (0 Acceleration)
<br>
&nbsp; **1.0** = Normal Friction
<br>
&gt;**1.0** = Faster Acceleration + Faster Halt
<br>
&lt;**0.0** = Constant Acceleration in backwards direction
      </td>
    </tr>
    <tr>
      <td>pev_frame</td>
      <td>Float</td>
      <td>

The frame of the current sequence of the current model _(0..255)_.
      </td>
    </tr>
    <tr>
      <td>pev_animtime</td>
      <td>Float</td>
      <td>

The time to start the animation of the sequence _(if sequence is running this is set to get_gametime())_.
      </td>
    </tr>
    <tr>
      <td>pev_framerate</td>
      <td>Float</td>
      <td>

The frames per second _(FPS)_ the current sequence is playing at _(-8.0x to 8.0x)_.
      </td>
    </tr>
    <tr>
      <td>pev_scale</td>
      <td>Float</td>
      <td>

Scale sprite size _(1.0 normal size)_.
      </td>
    </tr>
    <tr>
      <td>pev_renderamt</td>
      <td>Float</td>
      <td>

The intensity of the render effects _(**0** = no effect, **255** = full effect)_.

See [Render Mode](Render-Mode-Fx#render-mode).
      </td>
    </tr>
    <tr>
      <td>pev_health</td>
      <td>Float</td>
      <td>

Health of the entity. When it reaches 0 it is destroyed.
      </td>
    </tr>
    <tr>
      <td>pev_frags</td>
      <td>Float</td>
      <td>
Score Frags _(scoreInfo message is sender in next clientupdate)_.
      </td>
    </tr>
    <tr>
      <td>pev_takedamage</td>
      <td>Float</td>
      <td>

Damage multiplier:
<br>
**0.0** = Invincible
<br>
**2.0** = Normal Damage
      </td>
    </tr>
    <tr>
      <td>pev_max_health</td>
      <td>Float</td>
      <td>

**Monsters:** Counts the blood decals the corpse can create upon death.
<br>
**Hostage:** To calculate % of health.
<br>
**Players:** Ensuring healing does not exceed this value.
      </td>
    </tr>
    <tr>
      <td>pev_teleport_time</td>
      <td>Float</td>
      <td>

Backup of `pmove->waterjumptime`
      </td>
    </tr>
    <tr>
      <td>pev_armortype</td>
      <td>Float</td>
      <td>

Type of armor the entity has _(In CS this is the CsArmorType constants)_.
      </td>
    </tr>
    <tr>
      <td>pev_armorvalue</td>
      <td>Float</td>
      <td>

Amount of armor the entity has.
      </td>
    </tr>
    <tr>
      <td>pev_dmg_take</td>
      <td>Float</td>
      <td>

Amount of damage entity was hit for.
      </td>
    </tr>
    <tr>
      <td>pev_dmg_save</td>
      <td>Float</td>
      <td>

Stored damage value.
      </td>
    </tr>
    <tr>
      <td>pev_dmg</td>
      <td>Float</td>
      <td>

Damage type that this entity got hit by _(DMG_ constants)_.
      </td>
    </tr>
    <tr>
      <td>pev_dmgtime</td>
      <td>Float</td>
      <td>

**Player:** Time until next tick of lava and toxic slime damage.
<br>
**Grenades:** Time until detonation.
<br>
**Lasermine/Trigger Hurt**: Time until the next damage tick is applied.
<br><br>
`get_gametime() + next`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_speed</td>
      <td>Float</td>
      <td>

Not for players. Effects change from entity to entity _(IE: used for door swing speed)_
      </td>
    </tr>
    <tr>
      <td>pev_air_finished</td>
      <td>Float</td>
      <td>

Last time the player "breathed"; used to inflict drowning damage while swimming.
<br><br>
**Default:** `get_gametime() + 12.0`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_pain_finished</td>
      <td>Float</td>
      <td>

The interval for inflicting the next tick of damage. For damages such as poisoning, drowning, radiation, HurtTouch, etc _(like `pev_dmgtime`)_.
<br><br>
`get_gametime() + next`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_radsuit_finished</td>
      <td>Float</td>
      <td>

Duration of the oxygen in the radiation suit _(prevent damage from radiation, drowning and toxic air)_.
<br><br>
`get_gametime() + duration`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_maxspeed</td>
      <td>Float</td>
      <td>

Uses this to determine the max speed a player or monster can move at when fully accelerated.
      </td>
    </tr>
    <tr>
      <td>pev_fov</td>
      <td>Float</td>
      <td>

**Field of View**
<br>
Determines how many degrees of view fit on the screen.
<br><br>
**Default for players:** 90.0 _(smaller numbers are used for scoping)_
      </td>
    </tr>
    <tr>
      <td>pev_flFallVelocity</td>
      <td>Float</td>
      <td>

Opposite of Z velocity (Falling Speed)
<br>
velocity[2] *= -1.0
<br>

GameDll uses `m_flFallVelocity`.
      </td>
    </tr>
    <tr>
      <td>pev_fuser1</td>
      <td>Float</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_fuser2</td>
      <td>Float</td>
      <td>

Reserved for game mod.
<br><br>
**[In CS] Jump penalty:**
<br>
When the jump button is pressed, this variable is set to 1320.0 and decreases to 0.0 rapidly.
If it has a positive value, it is used to decelerate the player while jumping.
      </td>
    </tr>
    <tr>
      <td>pev_fuser3</td>
      <td>Float</td>
      <td>

Reserved for game mod.
<br><br>
**[In RegameDLL CS]** Used for noclip with air acceleration.
      </td>
    </tr>
    <tr>
      <td>pev_fuser4</td>
      <td>Float</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_fixangle</td>
      <td>Number</td>
      <td>

**0:** Nothing.
<br>
**1:** Force view angles.
<br>
**2:** Add avelocity.
      </td>
    </tr>
    <tr>
      <td>pev_modelindex</td>
      <td>Number</td>
      <td>

Model index returned by `precache_model()` or `EngFunc_ModelIndex`.
      </td>
    </tr>
    <tr>
      <td>pev_movetype</td>
      <td>Number</td>
      <td>

Move type. See `MOVETYPE_` constants from `hlsdk_const.inc`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_solid</td>
      <td>Number</td>
      <td>

Solid type. See `SOLID_` constants from `hlsdk_const.inc`
<br>
      </td>
    </tr>
    <tr>
      <td>pev_skin</td>
      <td>Number</td>
      <td>

**MODEL**:<br>
 **-** Selects the skin the model displays. Most models only have 1 skin _(skin 0)_.<br>
<br>
**SPRITE:**<br>
 **-** `pev_body`: Attachment Index.<br>
 **-** `pev_skin`: Index of attachet entity.<br>
     </td>
    </tr>
    <tr>
      <td>pev_body</td>
      <td>Number</td>
      <td>

**MODEL:**<br>
 **-** Sub-model selection.<br>
 **-** **[In CS]** `pev_body=1`: Shows backpack.<br>
<br>
**SPRITE:**<br>
 **-** `pev_body`: Attachment Index.<br>
 **-** `pev_skin`: Index of attachet entity.<br>
      </td>
    </tr>
    <tr>
      <td>pev_effects</td>
      <td>Number</td>
      <td>
Bitsum of preset draw effects for an entity _(`EF_` constants in `hlsdk_const.inc`/`cssdk_const.inc`)_.
<br><br>
```cpp
#define EF_BRIGHTFIELD          1    // Swirling cloud of particles
#define EF_MUZZLEFLASH          2    // Single frame ELIGHT on entity attachment 0
#define EF_BRIGHTLIGHT          4    // DLIGHT centered at entity origin
#define EF_DIMLIGHT             8    // Player flashlight
#define EF_INVLIGHT             16   // Get lighting from ceiling
#define EF_NOINTERP             32   // Don't interpolate the next frame
#define EF_LIGHT                64   // Rocket flare glow sprite
#define EF_NODRAW               128  // Don't draw entity
// CSSDK
#define EF_FORCEVISIBILITY      2048 // force visibility
#define EF_OWNER_VISIBILITY     4096 // visibility for owner
#define EF_OWNER_NO_VISIBILITY  8192 // no visibility for owner
#define EF_NOSLERP              16384 // no slerp flag for this entity
#define EF_FOLLOWKEEPRENDER     32768 // the entity following will not copy the render
```
</td>
    </tr>
    <tr>
      <td>pev_light_level</td>
      <td>Number</td>
      <td>

Amount of light shining on the entity. _(0=No light, 180=Fully Lit)_
> [!NOTE]
> Only Players.<br>
> Read only, calculated on client-side and sent to server.<br>
      </td>
    </tr>
    <tr>
      <td>pev_sequence</td>
      <td>Number</td>
      <td>

Current animation sequence.
      </td>
    </tr>
    <tr>
      <td>pev_gaitsequence</td>
      <td>Number</td>
      <td>

Movement animation sequence for player. _(0 for none)_
      </td>
    </tr>
    <tr>
      <td>pev_rendermode</td>
      <td>Number</td>
      <td>

The mode of texture rendering.

See [Render Mode](Render-Mode-Fx#render-mode).
      </td>
    </tr>
    <tr>
      <td>pev_renderfx</td>
      <td>Number</td>
      <td>

The effects added to the entity rendering.

See [Render Fx](Render-Mode-Fx#render-fx).
      </td>
    </tr>
    <tr>
      <td>pev_weapons</td>
      <td>Number</td>
      <td>

Bitsum of all currently carried weapons for a player.
      </td>
    </tr>
    <tr>
      <td>pev_deadflag</td>
      <td>Number</td>
      <td>

Flags dealing with player's death status:
<br>
**0** - Alive
<br>
**1** - Dead
<br>
**2** - Respawning
<br>
      </td>
    </tr>
    <tr>
      <td>pev_button</td>
      <td>Number</td>
      <td>

Bit flag for what buttons are currently being held by the player *(`IN_` constants in `hlsdk_const.inc`)*.
      </td>
    </tr>
    <tr>
      <td>pev_impulse</td>
      <td>Number</td>
      <td>

When set it activates impulse commands during think _(Resets to 0.0 after impulse occurs)_
<br>
_(Impulses can be found in player.cpp)_.
<br><br>
**Non-Mod specific impulses:**
<br>
**99** - Valve/Sierra Logo
<br>
**100** - Flashlight
<br>
**201** - Logo Spray
<br>
      </td>
    </tr>
    <tr>
      <td>pev_spawnflags</td>
      <td>Number</td>
      <td>

Bit flag of entity's spawn flags *(`SF_` constants in `hlsdk_const.inc`)*.
      </td>
    </tr>
    <tr>
      <td>pev_flags</td>
      <td>Number</td>
      <td>

Bit flag of entity flags *(`FL_` constants  in `hlsdk_const.inc`)*.
```cpp
#define FL_FLY                          (1<<0)  // Changes the SV_Movestep() behavior to not need to be on ground
#define FL_SWIM                         (1<<1)  // Changes the SV_Movestep() behavior to not need to be on ground (but stay in water)
#define FL_CONVEYOR                     (1<<2)
#define FL_CLIENT                       (1<<3)
#define FL_INWATER                      (1<<4)
#define FL_MONSTER                      (1<<5)
#define FL_GODMODE                      (1<<6)
#define FL_NOTARGET                     (1<<7)
#define FL_SKIPLOCALHOST                (1<<8)  // Don't send entity to local host, it's predicting this entity itself
#define FL_ONGROUND                     (1<<9)  // At rest / on the ground
#define FL_PARTIALGROUND                (1<<10) // Not all corners are valid
#define FL_WATERJUMP                    (1<<11) // Player jumping out of water
#define FL_FROZEN                       (1<<12) // Player is frozen for 3rd person camera
#define FL_FAKECLIENT                   (1<<13) // JAC: fake client, simulated server side; don't send network messages to them
#define FL_DUCKING                      (1<<14) // Player flag -- Player is fully crouched
#define FL_FLOAT                        (1<<15) // Apply floating force to this entity when in water
#define FL_GRAPHED                      (1<<16) // Worldgraph has this ent listed as something that blocks a connection
#define FL_IMMUNE_WATER                 (1<<17)
#define FL_IMMUNE_SLIME                 (1<<18)
#define FL_IMMUNE_LAVA                  (1<<19)
#define FL_PROXY                        (1<<20) // This is a spectator proxy
#define FL_ALWAYSTHINK                  (1<<21) // Brush model flag -- call think every frame regardless of nextthink - ltime (for constantly changing velocity/path)
#define FL_BASEVELOCITY                 (1<<22) // Base velocity has been applied this frame (used to convert base velocity into momentum)
#define FL_MONSTERCLIP                  (1<<23) // Only collide in with monsters who have FL_MONSTERCLIP set
#define FL_ONTRAIN                      (1<<24) // Player is _controlling_ a train, so movement commands should be ignored on client during prediction.
#define FL_WORLDBRUSH                   (1<<25) // Not moveable/removeable brush entity (really part of the world, but represented as an entity for transparency or something)
#define FL_SPECTATOR                    (1<<26) // This client is a spectator, don't run touch functions, etc.
#define FL_CUSTOMENTITY                 (1<<29) // This is a custom entity
#define FL_KILLME                       (1<<30) // This entity is marked for death -- This allows the engine to kill ents at the appropriate time
#define FL_DORMANT                      (1<<31) // Entity is dormant, no updates to client
```
<br>
      </td>
    </tr>
    <tr>
      <td>pev_colormap</td>
      <td>Number</td>
      <td>

Modifying model color _(requires a compatible texture)_.
<br>
```c
stock colormap(top, bottom)
    return (top & 0xFF) << 8 | (bottom & 0xFF);
```
<br>
      </td>
    </tr>
    <tr>
      <td>pev_team</td>
      <td>Number</td>
      <td>

Not used in CS
<br>
      </td>
    </tr>
    <tr>
      <td>pev_waterlevel</td>
      <td>Number</td>
      <td>
**0** - Not in water.
<br>
**1** - Waiding.
<br>
**2** - Mostly submerged.
<br>
**3** - Completely submerged.
<br>
      </td>
    </tr>
    <tr>
      <td>pev_watertype</td>
      <td>Number</td>
      <td>

**CONTENTS_EMPTY**: _(-1)_ No water.
<br>
**CONTENTS_WATER**: _(-3)_ Water.
<br>
**CONTENTS_SLIME**: _(-4)_ Slim.
<br>
**CONTENTS_LAVA**: _(-5)_ Lava.
<br>
      </td>
    </tr>
    <tr>
      <td>pev_playerclass</td>
      <td>Number</td>
      <td>

Class constant in other games _(IE: `DODC_GARAND` / `TFC_PC_SCOUT`)_.
<br><br>
**Note:** Not used in CS.
      </td>
    </tr>
    <tr>
      <td>pev_weaponanim</td>
      <td>Number</td>
      <td>

Sequence of the `v_` model.
      </td>
    </tr>
    <tr>
      <td>pev_pushmsec</td>
      <td>Number</td>
      <td>

Used to prevent an ugly "un-duck" effect when the level changes _(smoothing)_.

Set client-side `ref->smoothing`.

**Default:** 0 <br>
_(Any other value disables smoothing)_
      </td>
    </tr>
    <tr>
      <td>pev_bInDuck</td>
      <td>Number</td>
      <td>

**0** - Not in the process of ducking.
<br>
**1** - In the process of ducking.
<br>
**Note:** If fully crouched this returns 0.
<br>
      </td>
    </tr>
    <tr>
      <td>pev_flTimeStepSound</td>
      <td>Number</td>
      <td>

Starts at 400.0 and decreases to 0.0 then resets to 400.0 and repeats constantly.
      </td>
    </tr>
    <tr>
      <td>pev_flSwimTime</td>
      <td>Number</td>
      <td>

Time remaining until next sound when swimming _(1000.0 = 1sec)_.<br>
_(Similar to `pev_flTimeStepSound` but when swimming)._
      </td>
    </tr>
    <tr>
      <td>pev_flDuckTime</td>
      <td>Number</td>
      <td>

When crouch button is pressed this variable is set to 1000.0 and decreaments to 0.0. If crouch button is released variable is instantly reset to 0.0.
      </td>
    </tr>
    <tr>
      <td>pev_iStepLeft</td>
      <td>Number</td>
      <td>

Seems to control which footstep sound is played. Toggles between 1.0 and 0.0 every time a footstep sound occurs for the player.
      </td>
    </tr>
    <tr>
      <td>pev_gamestate</td>
      <td>Number</td>
      <td>

**[In CS]:**
<br>
**1** = No Shield.
<br>
**0** = Shield _(Bug NPC hitbox)_.
<br>
      </td>
    </tr>
    <tr>
      <td>pev_oldbuttons</td>
      <td>Number</td>
      <td>

Bit flag of the buttons that the player was pressing during the last think *(`IN_` constants  in `hlsdk_const.inc`)*.
      </td>
    </tr>
    <tr>
      <td>pev_groupinfo</td>
      <td>Number</td>
      <td>

Determines visibility and collision between entities.

See [EngFunc_SetGroupMask](https://github.com/Destro-/AMXXEditorV4/wiki/FakeMeta-Functions#engfunc_setgroupmask).
      </td>
    </tr>
    <tr>
      <td>pev_iuser1</td>
      <td>Number</td>
      <td>

Reserved for game mod.
<br><br>
**[In CS]** Spectator mode.
      </td>
    </tr>
    <tr>
      <td>pev_iuser2</td>
      <td>Number</td>
      <td>
	  
Reserved for game mod.
<br><br>
**[In CS]** Index of the player being spectated.
      </td>
    </tr>
    <tr>
      <td>pev_iuser3</td>
      <td>Number</td>
      <td>

Reserved for game mod.
<br><br>
**[In CS]** Extra Player Flags<br>

> **PLAYER_CAN_SHOOT**                (1<<0)<br>
> **PLAYER_FREEZE_TIME_OVER**         (1<<1)<br>
> **PLAYER_IN_BOMB_ZONE**             (1<<2)<br>
> **PLAYER_HOLDING_SHIELD**           (1<<3)<br>
> **PLAYER_PREVENT_DUCK**             (1<<4)<br>
> **PLAYER_PREVENT_CLIMB**            (1<<5)  _(The player can't climb ladder)_<br>
> **PLAYER_PREVENT_JUMP**             (1<<6)<br>
      </td>
    </tr>
    <tr>
      <td>pev_iuser4</td>
      <td>Number</td>
      <td>

Reserved for game mod.
<br><br>
**[In CS]** Determine if a player is on a train or not _(0/1)_.
      </td>
    </tr>
    <tr>
      <td>pev_controller_0</td>
      <td>Byte (0-255)</td>
      <td>

Bone controller setting.
      </td>
    </tr>
    <tr>
      <td>pev_controller_1</td>
      <td>Byte (0-255)</td>
      <td>

Bone controller setting.
      </td>
    </tr>
    <tr>
      <td>pev_controller_2</td>
      <td>Byte (0-255)</td>
      <td>

Bone controller setting.
      </td>
    </tr>
    <tr>
      <td>pev_controller_3</td>
      <td>Byte (0-255)</td>
      <td>

Bone controller setting.
      </td>
    </tr>
    <tr>
      <td>pev_blending_0</td>
      <td>Byte (0-255)</td>
      <td>

Blending amount between sub-sequences.
      </td>
    </tr>
    <tr>
      <td>pev_blending_1</td>
      <td>Byte (0-255)</td>
      <td>

Blending amount between sub-sequences.
      </td>
    </tr>
    <tr>
      <td>pev_controller</td>
      <td>Array[]</td>
      <td>

[4] Bone controller setting.
      </td>
    </tr>
    <tr>
      <td>pev_blending</td>
      <td>Array[]</td>
      <td>

[2] Blending amount between sub-sequences.
      </td>
    </tr>
    <tr>
      <td>pev_origin</td>
      <td>Float:[3]</td>
      <td>

Location of the entity in the map.
      </td>
    </tr>
    <tr>
      <td>pev_oldorigin</td>
      <td>Float:[3]</td>
      <td>

Doesn't seem to be used anymore.
      </td>
    </tr>
    <tr>
      <td>pev_velocity</td>
      <td>Float:[3]</td>
      <td>

Vector speed of entity.
      </td>
    </tr>
    <tr>
      <td>pev_basevelocity</td>
      <td>Float:[3]</td>
      <td>

Velocity of the conveyor we are standing.
      </td>
    </tr>
    <tr>
      <td>pev_clbasevelocity</td>
      <td>Float:[3]</td>
      <td>

Base velocity that was passed in to server physics so client can predict conveyors correctly. Server zeroes it, so we need to it store here, too.
      </td>
    </tr>
    <tr>
      <td>pev_movedir</td>
      <td>Float:[3]</td>
      <td>

For waterjumping, a forced forward velocity so we can fly over lip of ledge.
      </td>
    </tr>
    <tr>
      <td>pev_angles</td>
      <td>Float:[3]</td>
      <td>

Angles for model rendering.<br>[0] = Verticle (90=Looking down | -90=Looking up)<br>[1] = Horizontal (-180/180 = Looking backward | 90 = Looking Left | -90 = Looking Right | 0 = Looking Straight)
      </td>
    </tr>
    <tr>
      <td>pev_avelocity</td>
      <td>Float:[3]</td>
      <td>

Rotating Velocity _(angular velocity)_.
<br>
>avelocity[0] = pitch;<br>
>avelocity[1] = yaw;<br>
>avelocity[2] = roll;<br>
      </td>
    </tr>
    <tr>
      <td>pev_v_angle</td>
      <td>Float:[3]</td>
      <td>

Viewing angle _(player only)_.
      </td>
    </tr>
    <tr>
      <td>pev_endpos</td>
      <td>Float:[3]</td>
      <td>

See [Parametric Move](Parametric-Move)
      </td>
    </tr>
    <tr>
      <td>pev_startpos</td>
      <td>Float:[3]</td>
      <td>

See [Parametric Move](Parametric-Move)
      </td>
    </tr>
    <tr>
      <td>pev_absmin</td>
      <td>Float:[3]</td>
      <td>

These 2 variables are used by the engine for calculations and are set automatically for all entities<br>pev_origin[i] + pev_mins[i] - 1
      </td>
    </tr>
    <tr>
      <td>pev_absmax</td>
      <td>Float:[3]</td>
      <td>

pev_origin[i] + pev_maxs[i] + 1
      </td>
    </tr>
    <tr>
      <td>pev_mins</td>
      <td>Float:[3]</td>
      <td>

Negative distance away from the origin on each axis the entity is touchable / clippable.
      </td>
    </tr>
    <tr>
      <td>pev_maxs</td>
      <td>Float:[3]</td>
      <td>

Positive distance away from the origin on each axis the entity is touchable / clippable.
      </td>
    </tr>
    <tr>
      <td>pev_size</td>
      <td>Float:[3]</td>
      <td>

pev_size[i] = abs(pev_mins[i] - pev_maxs[i])
      </td>
    </tr>
    <tr>
      <td>pev_rendercolor</td>
      <td>Float:[3]</td>
      <td>

Color to use with `pev_rendermode`.<br>
{R, G, B}

See [Render Mode](Render-Mode-Fx#render-mode).
      </td>
    </tr>
    <tr>
      <td>pev_punchangle</td>
      <td>Float:[3]</td>
      <td>

[2] Offset of `v_angles` usually due to recoil or being shot. `pev_punchangles` decreases to 0.0 gradually/automatically.
      </td>
    </tr>
    <tr>
      <td>pev_view_ofs</td>
      <td>Float:[3]</td>
      <td>

Eye position.
      </td>
    </tr>
    <tr>
      <td>pev_vuser1</td>
      <td>Float:[3]</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_vuser2</td>
      <td>Float:[3]</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_vuser3</td>
      <td>Float:[3]</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
    <tr>
      <td>pev_vuser4</td>
      <td>Float:[3]</td>
      <td>

Reserved for game mod.
      </td>
    </tr>
  </tbody>
</table>