**HL1 Scripting util Links:**


| Var Name     | Value Type | Description                        |
|--------------|------------|------------------------------------|
| pev_classname | String | Type of entity (Value of this controls what code handles the entity's think at pev_nextthink) |
| pev_globalname | String | This is the name of the global variable (set by an env_global entity) that can be used to control the state of the entity. |
| pev_model | String | The model of the entity |
| pev_target | String | Entity that this entity is handling |
| pev_targetname | String | The name given to this entity that another entity searches for to handle it |
| pev_netname | String | Player or NPC name |
| pev_message | String | Text triggered by the entity. |
| pev_noise | String | Noise variables do different things for different ents. |
| pev_noise1 | String | Reserved, can be freely used (This is the move sound for doors). |
| pev_noise2 | String | Reserved, can be freely used (This is the stop sound for doors). |
| pev_noise3 | String | Reserved, can be freely used |
| pev_chain | Entity index | chain searches for EngFunc_EntitiesInPVS |
| pev_dmg_inflictor | Entity index | The entity that dealt damage to this entity. (If a gun deals the damage the gun's pev_owner is the entity who dealt the damage). |
| pev_enemy | Entity index | Enemy, used for NPCs |
| pev_aiment | Entity index | Contains the entity's index that this entity is following. This is only in effect if this ent's movetype is MOVETYPE_FOLLOW.<br>Example:<br>set_pev(ent,pev_movetype,MOVETYPE_FOLLOW);<br>set_pev(ent,pev_aiment,index); |
| pev_owner | Entity index | Parent of this entity. For weapons this entity is the player. |
| pev_groundentity | Entity index | The index of the entity we're standing on. |
| pev_euser1 | Entity index | Reserved, can be freely used. |
| pev_euser2 | Entity index | Reserved, can be freely used. |
| pev_euser3 | Entity index | Reserved, can be freely used. |
| pev_euser4 | Entity index | Reserved, can be freely used. |
| pev_impacttime | Float | Collision time. |
| pev_starttime | Float | Start time. |
| pev_idealpitch | Float |  |
| pev_ideal_yaw | Float |  |
| pev_pitch_speed | Float |  |
| pev_yaw_speed | Float |  |
| pev_ltime | Float |  |
| pev_nextthink | Float | The time (in relevance to get_gametime()) of the next time this entity's think will be called. |
| pev_gravity | Float | 0.0 = No gravity<br>1.0 = Normal Gravity<br>Values are not limited to 0.0 through 1.0 |
| pev_friction | Float | 0.0 = No Friction (0 Acceleration)<br>1.0 = Normal Friction<br>>1.0 = Faster Acceleration + Faster Halt<br>negative value = Constant Acceleration in backwards direction |
| pev_frame | Float | The frame of the current sequence of the current model (0..255) |
| pev_animtime | Float | The time to start the animation of the sequence (if sequence is running this is set to get_gametime()) |
| pev_framerate | Float | The frames per second (FPS) the current sequence is playing at (-8x to 8x) |
| pev_scale | Float | Doesn't affect models. Used for such things as env_sprites (stores sprite scale) or env_shooter (stores gib size) |
| pev_renderamt | Float | The intensity of the render effects (0 = no effect 255 = full effect).<br>Don't think the value of this matters when the render mode is kRenderNormal (0) |
| pev_health | Float | Health of the entity. When it reaches 0 it is destroyed. |
| pev_frags | Float | # of frags<br>Scoreboard changes when the ScoreInfo message is called. |
| pev_takedamage | Float | Damage multiplyer<br>0.0 = Invincible<br>2.0 = Normal Damage |
| pev_max_health | Float | Always set to 100 but doesn't effect entities. I think it is just for reference. Players always respawn at 100.0 but I don't know if non-player entities spawn with this much HP when DLL_Func_Spawn is called. will have to test. |
| pev_teleport_time | Float | ? - Counts back from 2000.0 whenever I get out of the water (when the game moves your player upwards to represent climbing out). |
| pev_armortype | Float | Type of armor the entity has (In CS this is the CsArmorType constants). |
| pev_armorvalue | Float | Amount of armor the entity has. |
| pev_dmg_take | Float | Amount of damage entity was hit for. |
| pev_dmg_save | Float | Stored damage value |
| pev_dmg | Float | Damage type that this entity got hit by (DMG_ constants). |
| pev_dmgtime | Float | On grenades, the time (in relevance to get_gametime()) at which the explosion should take place. |
| pev_speed | Float | Not for players. Effects change from entity to entity (IE: used for door swing speed) |
| pev_air_finished | Float | Default: get_gametime() + 12.0<br>Number is set according to the previous equation every think unless a player is submerged under water.<br>if(get_gametime()==pev_air_finished + x)<br>		{Deal Damage}<br>where x is any positive integer including 0. |
| pev_pain_finished | Float | Guess would be that this is set to a gametime when you are set on fire or something of the sort. |
| pev_radsuit_finished | Float | Guess would be that this is set to a gametime for how long the radiation suit lasts for maps like rock in TFC. |
| pev_maxspeed | Float | Think uses this to determine the max speed a player or monster can move at when fully accelerated. |
| pev_fov | Float | Field of View<br>Determines how many degrees of view fit on the screen.<br>Default for players: 90.0<br>Smaller numbers are used for scoping. |
| pev_flFallVelocity | Float | velocity[2] *= -1.0<br>Opposite of Z velocity (Falling Speed) |
| pev_fuser1 | Float | Reserved, can be freely used. |
| pev_fuser2 | Float | [In CS]: When the jump button is pressed, this variable is set to 1320.0 and decrements to 0.0.<br>With default friction, when it reaches 0.0, the player can accelerate normally after landing. |
| pev_fuser3 | Float | Reserved, can be freely used. |
| pev_fuser4 | Float | Reserved, can be freely used. |
| pev_fixangle | Number | 0:nothing, 1:force view angles, 2:add avelocity |
| pev_modelindex | Number | Model index returned by precache_model. |
| pev_viewmodel | String pointer (EngFunc_AllocString) | Use pev_viewmodel2. The weapon model displayed to the character in first person (v_ models) |
| pev_weaponmodel | String pointer (EngFunc_AllocString) | Use pev_weaponmodel2. The weapon model other players see as the weapon being carried by the player (p_ models) |
| pev_movetype | Number | Movement Type Constant. Further detail later |
| pev_solid | Number | Solid Type Constant.<br>SOLID_NOT = No clipping, No touching, No hitboxes<br>SOLID_TRIGGER = No clipping, Touching, No hitboxes<br>SOLID_BBOX = Clipping, Touching, Hitboxes<br>SOLID_SLIDEBOX =	Clipping, Touching, Hitboxes, Friction when moving, Players and monsters use this<br>SOLID_BSP = No Clipping, Touching, Hitboxes |
| pev_skin | Number | Selects the skin the model displays. Most models only have 1 skin (skin 0). |
| pev_body | Number | Part of a model.<br>pev_body = 1 shows backpack in CS |
| pev_effects | Number | Bitsum of preset draw effects for an entity (EF_ constants in hlsdk_const.inc) |
| pev_light_level | Number | Amount of light shining on the entity (Used for model rendering) (0=No light 180=Fully Lit). |
| pev_sequence | Number | Primary sequence the entity runs<br>If player or monster this is the sequence of the lower body parts (IE: run / sequence 4 in CS) |
| pev_gaitsequence | Number | Secondary sequence for monsters and players that shows upper body animation (IE: ref_aim_mp5 / sequence 36 in CS) |
| pev_rendermode | Number | The type of rendering for the model / how the model is rendered. |
| pev_renderfx | Number | The effects added to the model rendering. |
| pev_weapons | Number | Bitsum of all currently carried weapons for a player. |
| pev_deadflag | Number | Flags dealing with player's death status<br>0 - alive<br>1 - dead<br>2 - respawning |
| pev_button | Number | Bit flag for what buttons are currently being held by the player<br>IN_ constants |
| pev_impulse | Number | When set it activates impulse commands during think (Resets to 0.0 after impulse occurs) (Impulses can be found in player.cpp).<br>Non-Mod specific impulses:<br>99 - Valve/Sierra Logo<br>100 - Flashlight<br>201 - Logo Spray |
| pev_spawnflags | Number | Bit flag of entity's spawn flags (SF_ constants (hlsdk_const.inc)). |
| pev_flags | Number | bit flag of entity flags (FL_ constants) |
| pev_colormap | Number | modifying model color (requires a compatible texture).<br><br>stock colormap(top, bottom)<br>    return (top & 0xFF) << 8 | (bottom & 0xFF); |
| pev_team | Number | Not used in CS |
| pev_waterlevel | Number | 0 - Not in water<br>1 - Waiding<br>2 - Mostly submerged<br>3 - Completely submerged |
| pev_watertype | Number | -1 - No water<br>-3 - Water<br>-4 - Slim<br>-5 - Lava |
| pev_playerclass | Number | Not used in CS.<br>Class constant in other games (IE: DODC_GARAND / TFC_PC_SCOUT) |
| pev_weaponanim | Number | Sequence of the v_ model. |
| pev_pushmsec | Number |  |
| pev_bInDuck | Number | 0 - Not in the process of ducking<br>1 - In the process of ducking<br>Note: if fully crouched this returns 0 |
| pev_flTimeStepSound | Number | Starts at 400.0 and decreases to 0.0 then resets to 400.0 and repeats constantly. |
| pev_flSwimTime | Number |  |
| pev_flDuckTime | Number | When crouch button is pressed this variable is set to 1000.0 and decreaments to 0.0. If crouch button is released variable is instantly reset to 0.0. |
| pev_iStepLeft | Number | Seems to control which footstep sound is played. Toggles between 1.0 and 0.0 every time a footstep sound occurs for the player. |
| pev_gamestate | Number | [In CS]:<br>1 = No Shield<br>0 = Shield (Bug NPC hitbox) |
| pev_oldbuttons | Number | Bit flag of the buttons that the player was pressing during the last think<br>IN_ constants |
| pev_groupinfo | Number |  |
| pev_iuser1 | Number | Reserved, can be freely used. |
| pev_iuser2 | Number | Reserved, can be freely used. |
| pev_iuser3 | Number | Reserved, can be freely used. |
| pev_iuser4 | Number | Reserved, can be freely used. |
| pev_controller_0 | Byte (0-255) | Bone controller setting |
| pev_controller_1 | Byte (0-255) | Bone controller setting |
| pev_controller_2 | Byte (0-255) | Bone controller setting |
| pev_controller_3 | Byte (0-255) | Bone controller setting |
| pev_blending_0 | Byte (0-255) | Blending amount between sub-sequences |
| pev_blending_1 | Byte (0-255) | Blending amount between sub-sequences |
| pev_controller | ByteArray[] | [4] Bone controller setting (0..255) |
| pev_blending | ByteArray[] | [2] Blending amount between sub-sequences (0..255) |
| pev_origin | Float:Vector[3] | [3] Location of the entity in the map |
| pev_oldorigin | Float:Vector[3] | [3] Doesn't seem to be used anymore |
| pev_velocity | Float:Vector[3] | [3] Vector speed of entity |
| pev_basevelocity | Float:Vector[3] | [3] Velocity of the conveyor we are standing. |
| pev_clbasevelocity | Float:Vector[3] | [3] Base velocity that was passed in to server physics so client can predict conveyors correctly. Server zeroes it, so we need to it store here, too. |
| pev_movedir | Float:Vector[3] | [3] For waterjumping, a forced forward velocity so we can fly over lip of ledge. |
| pev_angles | Float:Vector[3] | [3] Angles for model rendering.<br>[0] = Verticle (90=Looking down | -90=Looking up)<br>[1] = Horizontal (-180/180 = Looking backward | 90 = Looking Left | -90 = Looking Right | 0 = Looking Straight) |
| pev_avelocity | Float:Vector[3] | [3] Rotating Velocity (More Research Coming) |
| pev_v_angle | Float:Vector[3] | [3] Angles for player view rendering. Same numbers as angles. |
| pev_endpos | Float:Vector[3] | [3] |
| pev_startpos | Float:Vector[3] | [3] |
| pev_absmin | Float:Vector[3] | [3] These 2 variables are used by the engine for calculations and are set automatically for all entities<br>pev_origin[i] + pev_mins[i] - 1 |
| pev_absmax | Float:Vector[3] | [3] pev_origin[i] + pev_maxs[i] + 1 |
| pev_mins | Float:Vector[3] | [3] Negative distance away from the origin on each axis the entity is touchable / clippable |
| pev_maxs | Float:Vector[3] | [3] Positive distance away from the origin on each axis the entity is touchable / clippable |
| pev_size | Float:Vector[3] | [3] pev_size[i] = abs(pev_mins[i] - pev_maxs[i]) |
| pev_rendercolor | Float:Vector[3] | [3] = {R, G, B}<br>Color to use with pev_rendermode |
| pev_view_ofs | Float:Vector[3] | [3] Permanent version of pev_punchangle |
| pev_vuser1 | Float:Vector[3] | Reserved, can be freely used. |
| pev_vuser2 | Float:Vector[3] | Reserved, can be freely used. |
| pev_vuser3 | Float:Vector[3] | Reserved, can be freely used. |
| pev_vuser4 | Float:Vector[3] | Reserved, can be freely used. |
| pev_punchangle | Float:Vector[3] | [2] Offset of v_angles usually due to recoil or being shot. pev_punchangles decreases to 0.0 gradually/automatically |
| pev_weaponmodel2 | String | The weapon model other players see as the weapon being carried by the player (p_ models) |
| pev_viewmodel2 | String | The weapon model displayed to the character in first person (v_ models) |
