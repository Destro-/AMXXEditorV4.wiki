
| Var Name     | Value Type | Description                        |
|--------------|------------|------------------------------------|
|  <a id="pev_classname"></a>pev_classname | String | Type of entity (Value of this controls what code handles the entity's think at pev_nextthink) |
|  <a id="pev_globalname"></a>pev_globalname | String | This is the name of the global variable (set by an env_global entity) that can be used to control the state of the entity. |
|  <a id="pev_model"></a>pev_model | String | The model of the entity |
|  <a id="pev_target"></a>pev_target | String | Entity that this entity is handling |
|  <a id="pev_targetname"></a>pev_targetname | String | The name given to this entity that another entity searches for to handle it |
|  <a id="pev_netname"></a>pev_netname | String | Player or NPC name |
|  <a id="pev_message"></a>pev_message | String | Text triggered by the entity. |
|  <a id="pev_noise"></a>pev_noise | String | Noise variables do different things for different ents. |
|  <a id="pev_noise1"></a>pev_noise1 | String | Reserved, can be freely used (This is the move sound for doors). |
|  <a id="pev_noise2"></a>pev_noise2 | String | Reserved, can be freely used (This is the stop sound for doors). |
|  <a id="pev_noise3"></a>pev_noise3 | String | Reserved, can be freely used |
|  <a id="pev_chain"></a>pev_chain | Entity | chain searches for EngFunc_EntitiesInPVS |
|  <a id="pev_dmg_inflictor"></a>pev_dmg_inflictor | Entity | The entity that dealt damage to this entity. (If a gun deals the damage the gun's pev_owner is the entity who dealt the damage). |
|  <a id="pev_enemy"></a>pev_enemy | Entity | Enemy, used for NPCs |
|  <a id="pev_aiment"></a>pev_aiment | Entity | Contains the entity's index that this entity is following. This is only in effect if this ent's movetype is MOVETYPE_FOLLOW.<br>Example:<br>set_pev(ent,pev_movetype,MOVETYPE_FOLLOW);<br>set_pev(ent,pev_aiment,index); |
|  <a id="pev_owner"></a>pev_owner | Entity | Parent of this entity. For weapons this entity is the player. |
|  <a id="pev_groundentity"></a>pev_groundentity | Entity | The index of the entity we're standing on. |
|  <a id="pev_euser1"></a>pev_euser1 | Entity | Reserved, can be freely used. |
|  <a id="pev_euser2"></a>pev_euser2 | Entity | Reserved, can be freely used. |
|  <a id="pev_euser3"></a>pev_euser3 | Entity | Reserved, can be freely used. |
|  <a id="pev_euser4"></a>pev_euser4 | Entity | Reserved, can be freely used. |
|  <a id="pev_impacttime"></a>pev_impacttime | Float | Collision time. |
|  <a id="pev_starttime"></a>pev_starttime | Float | Start time. |
|  <a id="pev_idealpitch"></a>pev_idealpitch | Float |  |
|  <a id="pev_ideal_yaw"></a>pev_ideal_yaw | Float |  |
|  <a id="pev_pitch_speed"></a>pev_pitch_speed | Float |  |
|  <a id="pev_yaw_speed"></a>pev_yaw_speed | Float |  |
|  <a id="pev_ltime"></a>pev_ltime | Float |  |
|  <a id="pev_nextthink"></a>pev_nextthink | Float | The time (in relevance to get_gametime()) of the next time this entity's think will be called. |
|  <a id="pev_gravity"></a>pev_gravity | Float | 0.0 = No gravity<br>1.0 = Normal Gravity<br>Values are not limited to 0.0 through 1.0 |
|  <a id="pev_friction"></a>pev_friction | Float | 0.0 = No Friction (0 Acceleration)<br>1.0 = Normal Friction<br>>1.0 = Faster Acceleration + Faster Halt<br>negative value = Constant Acceleration in backwards direction |
|  <a id="pev_frame"></a>pev_frame | Float | The frame of the current sequence of the current model (0..255) |
|  <a id="pev_animtime"></a>pev_animtime | Float | The time to start the animation of the sequence (if sequence is running this is set to get_gametime()) |
|  <a id="pev_framerate"></a>pev_framerate | Float | The frames per second (FPS) the current sequence is playing at (-8x to 8x) |
|  <a id="pev_scale"></a>pev_scale | Float | Doesn't affect models. Used for such things as env_sprites (stores sprite scale) or env_shooter (stores gib size) |
|  <a id="pev_renderamt"></a>pev_renderamt | Float | The intensity of the render effects (0 = no effect 255 = full effect).<br>Don't think the value of this matters when the render mode is kRenderNormal (0) |
|  <a id="pev_health"></a>pev_health | Float | Health of the entity. When it reaches 0 it is destroyed. |
|  <a id="pev_frags"></a>pev_frags | Float | # of frags<br>Scoreboard changes when the ScoreInfo message is called. |
|  <a id="pev_takedamage"></a>pev_takedamage | Float | Damage multiplyer<br>0.0 = Invincible<br>2.0 = Normal Damage |
|  <a id="pev_max_health"></a>pev_max_health | Float | Always set to 100 but doesn't effect entities. I think it is just for reference. Players always respawn at 100.0 but I don't know if non-player entities spawn with this much HP when DLL_Func_Spawn is called. will have to test. |
|  <a id="pev_teleport_time"></a>pev_teleport_time | Float | ? - Counts back from 2000.0 whenever I get out of the water (when the game moves your player upwards to represent climbing out). |
|  <a id="pev_armortype"></a>pev_armortype | Float | Type of armor the entity has (In CS this is the CsArmorType constants). |
|  <a id="pev_armorvalue"></a>pev_armorvalue | Float | Amount of armor the entity has. |
|  <a id="pev_dmg_take"></a>pev_dmg_take | Float | Amount of damage entity was hit for. |
|  <a id="pev_dmg_save"></a>pev_dmg_save | Float | Stored damage value |
|  <a id="pev_dmg"></a>pev_dmg | Float | Damage type that this entity got hit by (DMG_ constants). |
|  <a id="pev_dmgtime"></a>pev_dmgtime | Float | On grenades, the time (in relevance to get_gametime()) at which the explosion should take place. |
|  <a id="pev_speed"></a>pev_speed | Float | Not for players. Effects change from entity to entity (IE: used for door swing speed) |
|  <a id="pev_air_finished"></a>pev_air_finished | Float | Default: get_gametime() + 12.0<br>Number is set according to the previous equation every think unless a player is submerged under water.<br>if(get_gametime()==pev_air_finished + x)<br>		{Deal Damage}<br>where x is any positive integer including 0. |
|  <a id="pev_pain_finished"></a>pev_pain_finished | Float | Guess would be that this is set to a gametime when you are set on fire or something of the sort. |
|  <a id="pev_radsuit_finished"></a>pev_radsuit_finished | Float | Guess would be that this is set to a gametime for how long the radiation suit lasts for maps like rock in TFC. |
|  <a id="pev_maxspeed"></a>pev_maxspeed | Float | Think uses this to determine the max speed a player or monster can move at when fully accelerated. |
|  <a id="pev_fov"></a>pev_fov | Float | Field of View<br>Determines how many degrees of view fit on the screen.<br>Default for players: 90.0<br>Smaller numbers are used for scoping. |
|  <a id="pev_flFallVelocity"></a>pev_flFallVelocity | Float | velocity[2] *= -1.0<br>Opposite of Z velocity (Falling Speed) |
|  <a id="pev_fuser1"></a>pev_fuser1 | Float | Reserved, can be freely used. |
|  <a id="pev_fuser2"></a>pev_fuser2 | Float | [In CS]: When the jump button is pressed, this variable is set to 1320.0 and decrements to 0.0.<br>With default friction, when it reaches 0.0, the player can accelerate normally after landing. |
|  <a id="pev_fuser3"></a>pev_fuser3 | Float | Reserved, can be freely used. |
|  <a id="pev_fuser4"></a>pev_fuser4 | Float | Reserved, can be freely used. |
|  <a id="pev_fixangle"></a>pev_fixangle | Number | 0:nothing, 1:force view angles, 2:add avelocity |
|  <a id="pev_modelindex"></a>pev_modelindex | Number | Model index returned by precache_model. |
|  <a id="pev_viewmodel"></a>pev_viewmodel | *String<br>(AllocString) | Use pev_viewmodel2. The weapon model displayed to the character in first person (v_ models) |
|  <a id="pev_weaponmodel"></a>pev_weaponmodel | *String<br>(AllocString) | Use pev_weaponmodel2. The weapon model other players see as the weapon being carried by the player (p_ models) |
|  <a id="pev_movetype"></a>pev_movetype | Number | Movement Type Constant. Further detail later |
|  <a id="pev_solid"></a>pev_solid | Number | Solid Type Constant.<br>SOLID_NOT = No clipping, No touching, No hitboxes<br>SOLID_TRIGGER = No clipping, Touching, No hitboxes<br>SOLID_BBOX = Clipping, Touching, Hitboxes<br>SOLID_SLIDEBOX =	Clipping, Touching, Hitboxes, Friction when moving, Players and monsters use this<br>SOLID_BSP = No Clipping, Touching, Hitboxes |
|  <a id="pev_skin"></a>pev_skin | Number | Selects the skin the model displays. Most models only have 1 skin (skin 0). |
|  <a id="pev_body"></a>pev_body | Number | Part of a model.<br>pev_body = 1 shows backpack in CS |
|  <a id="pev_effects"></a>pev_effects | Number | Bitsum of preset draw effects for an entity (EF_ constants in hlsdk_const.inc) |
|  <a id="pev_light_level"></a>pev_light_level | Number | Amount of light shining on the entity (Used for model rendering) (0=No light 180=Fully Lit). |
|  <a id="pev_sequence"></a>pev_sequence | Number | Primary sequence the entity runs<br>If player or monster this is the sequence of the lower body parts (IE: run / sequence 4 in CS) |
|  <a id="pev_gaitsequence"></a>pev_gaitsequence | Number | Secondary sequence for monsters and players that shows upper body animation (IE: ref_aim_mp5 / sequence 36 in CS) |
|  <a id="pev_rendermode"></a>pev_rendermode | Number | The type of rendering for the model / how the model is rendered. |
|  <a id="pev_renderfx"></a>pev_renderfx | Number | The effects added to the model rendering. |
|  <a id="pev_weapons"></a>pev_weapons | Number | Bitsum of all currently carried weapons for a player. |
|  <a id="pev_deadflag"></a>pev_deadflag | Number | Flags dealing with player's death status<br>0 - alive<br>1 - dead<br>2 - respawning |
|  <a id="pev_button"></a>pev_button | Number | Bit flag for what buttons are currently being held by the player<br>IN_ constants |
|  <a id="pev_impulse"></a>pev_impulse | Number | When set it activates impulse commands during think (Resets to 0.0 after impulse occurs) (Impulses can be found in player.cpp).<br>Non-Mod specific impulses:<br>99 - Valve/Sierra Logo<br>100 - Flashlight<br>201 - Logo Spray |
|  <a id="pev_spawnflags"></a>pev_spawnflags | Number | Bit flag of entity's spawn flags (SF_ constants (hlsdk_const.inc)). |
|  <a id="pev_flags"></a>pev_flags | Number | bit flag of entity flags (FL_ constants) |
|  <a id="pev_colormap"></a>pev_colormap | Number | modifying model color (requires a compatible texture).<br><br>stock colormap(top, bottom)<br>    return (top & 0xFF) << 8 \| (bottom & 0xFF); |
|  <a id="pev_team"></a>pev_team | Number | Not used in CS |
|  <a id="pev_waterlevel"></a>pev_waterlevel | Number | 0 - Not in water<br>1 - Waiding<br>2 - Mostly submerged<br>3 - Completely submerged |
|  <a id="pev_watertype"></a>pev_watertype | Number | -1 - No water<br>-3 - Water<br>-4 - Slim<br>-5 - Lava |
|  <a id="pev_playerclass"></a>pev_playerclass | Number | Not used in CS.<br>Class constant in other games (IE: DODC_GARAND / TFC_PC_SCOUT) |
|  <a id="pev_weaponanim"></a>pev_weaponanim | Number | Sequence of the v_ model. |
|  <a id="pev_pushmsec"></a>pev_pushmsec | Number |  |
|  <a id="pev_bInDuck"></a>pev_bInDuck | Number | 0 - Not in the process of ducking<br>1 - In the process of ducking<br>Note: if fully crouched this returns 0 |
|  <a id="pev_flTimeStepSound"></a>pev_flTimeStepSound | Number | Starts at 400.0 and decreases to 0.0 then resets to 400.0 and repeats constantly. |
|  <a id="pev_flSwimTime"></a>pev_flSwimTime | Number |  |
|  <a id="pev_flDuckTime"></a>pev_flDuckTime | Number | When crouch button is pressed this variable is set to 1000.0 and decreaments to 0.0. If crouch button is released variable is instantly reset to 0.0. |
|  <a id="pev_iStepLeft"></a>pev_iStepLeft | Number | Seems to control which footstep sound is played. Toggles between 1.0 and 0.0 every time a footstep sound occurs for the player. |
|  <a id="pev_gamestate"></a>pev_gamestate | Number | [In CS]:<br>1 = No Shield<br>0 = Shield (Bug NPC hitbox) |
|  <a id="pev_oldbuttons"></a>pev_oldbuttons | Number | Bit flag of the buttons that the player was pressing during the last think<br>IN_ constants |
|  <a id="pev_groupinfo"></a>pev_groupinfo | Number |  |
|  <a id="pev_iuser1"></a>pev_iuser1 | Number | Reserved, can be freely used. |
|  <a id="pev_iuser2"></a>pev_iuser2 | Number | Reserved, can be freely used. |
|  <a id="pev_iuser3"></a>pev_iuser3 | Number | Reserved, can be freely used. |
|  <a id="pev_iuser4"></a>pev_iuser4 | Number | Reserved, can be freely used. |
|  <a id="pev_controller_0"></a>pev_controller_0 | Byte (0-255) | Bone controller setting |
|  <a id="pev_controller_1"></a>pev_controller_1 | Byte (0-255) | Bone controller setting |
|  <a id="pev_controller_2"></a>pev_controller_2 | Byte (0-255) | Bone controller setting |
|  <a id="pev_controller_3"></a>pev_controller_3 | Byte (0-255) | Bone controller setting |
|  <a id="pev_blending_0"></a>pev_blending_0 | Byte (0-255) | Blending amount between sub-sequences |
|  <a id="pev_blending_1"></a>pev_blending_1 | Byte (0-255) | Blending amount between sub-sequences |
|  <a id="pev_controller"></a>pev_controller | Array[] | [4] Bone controller setting (0..255) |
|  <a id="pev_blending"></a>pev_blending | Array[] | [2] Blending amount between sub-sequences (0..255) |
|  <a id="pev_origin"></a>pev_origin | Float:[3] | Location of the entity in the map |
|  <a id="pev_oldorigin"></a>pev_oldorigin | Float:[3] | Doesn't seem to be used anymore |
|  <a id="pev_velocity"></a>pev_velocity | Float:[3] | Vector speed of entity |
|  <a id="pev_basevelocity"></a>pev_basevelocity | Float:[3] | Velocity of the conveyor we are standing. |
|  <a id="pev_clbasevelocity"></a>pev_clbasevelocity | Float:[3] | Base velocity that was passed in to server physics so client can predict conveyors correctly. Server zeroes it, so we need to it store here, too. |
|  <a id="pev_movedir"></a>pev_movedir | Float:[3] | For waterjumping, a forced forward velocity so we can fly over lip of ledge. |
|  <a id="pev_angles"></a>pev_angles | Float:[3] | Angles for model rendering.<br>[0] = Verticle (90=Looking down \| -90=Looking up)<br>[1] = Horizontal (-180/180 = Looking backward \| 90 = Looking Left \| -90 = Looking Right \| 0 = Looking Straight) |
|  <a id="pev_avelocity"></a>pev_avelocity | Float:[3] | Rotating Velocity (More Research Coming) |
|  <a id="pev_v_angle"></a>pev_v_angle | Float:[3] | Angles for player view rendering. Same numbers as angles. |
|  <a id="pev_endpos"></a>pev_endpos | Float:[3] |  |
|  <a id="pev_startpos"></a>pev_startpos | Float:[3] |  |
|  <a id="pev_absmin"></a>pev_absmin | Float:[3] | These 2 variables are used by the engine for calculations and are set automatically for all entities<br>pev_origin[i] + pev_mins[i] - 1 |
|  <a id="pev_absmax"></a>pev_absmax | Float:[3] | pev_origin[i] + pev_maxs[i] + 1 |
|  <a id="pev_mins"></a>pev_mins | Float:[3] | Negative distance away from the origin on each axis the entity is touchable / clippable |
|  <a id="pev_maxs"></a>pev_maxs | Float:[3] | Positive distance away from the origin on each axis the entity is touchable / clippable |
|  <a id="pev_size"></a>pev_size | Float:[3] | pev_size[i] = abs(pev_mins[i] - pev_maxs[i]) |
|  <a id="pev_rendercolor"></a>pev_rendercolor | Float:[3] | {R, G, B}<br>Color to use with pev_rendermode |
|  <a id="pev_view_ofs"></a>pev_view_ofs | Float:[3] | Permanent version of pev_punchangle |
|  <a id="pev_vuser1"></a>pev_vuser1 | Float:[3] | Reserved, can be freely used. |
|  <a id="pev_vuser2"></a>pev_vuser2 | Float:[3] | Reserved, can be freely used. |
|  <a id="pev_vuser3"></a>pev_vuser3 | Float:[3] | Reserved, can be freely used. |
|  <a id="pev_vuser4"></a>pev_vuser4 | Float:[3] | Reserved, can be freely used. |
|  <a id="pev_punchangle"></a>pev_punchangle | Float:[3] | [2] Offset of v_angles usually due to recoil or being shot. pev_punchangles decreases to 0.0 gradually/automatically |
|  <a id="pev_weaponmodel2"></a>pev_weaponmodel2 | String | The weapon model other players see as the weapon being carried by the player (p_ models) |
|  <a id="pev_viewmodel2"></a>pev_viewmodel2 | String | The weapon model displayed to the character in first person (v_ models) |

***

[pev_classname](#pev_classname)
[pev_globalname](#pev_globalname)
[pev_model](#pev_model)
[pev_target](#pev_target)
[pev_targetname](#pev_targetname)
[pev_netname](#pev_netname)
[pev_message](#pev_message)
[pev_noise](#pev_noise)
[pev_noise1](#pev_noise1)
[pev_noise2](#pev_noise2)
[pev_noise3](#pev_noise3)
[pev_chain](#pev_chain)
[pev_dmg_inflictor](#pev_dmg_inflictor)
[pev_enemy](#pev_enemy)
[pev_aiment](#pev_aiment)
[pev_owner](#pev_owner)
[pev_groundentity](#pev_groundentity)
[pev_euser1](#pev_euser1)
[pev_euser2](#pev_euser2)
[pev_euser3](#pev_euser3)
[pev_euser4](#pev_euser4)
[pev_impacttime](#pev_impacttime)
[pev_starttime](#pev_starttime)
[pev_idealpitch](#pev_idealpitch)
[pev_ideal_yaw](#pev_ideal_yaw)
[pev_pitch_speed](#pev_pitch_speed)
[pev_yaw_speed](#pev_yaw_speed)
[pev_ltime](#pev_ltime)
[pev_nextthink](#pev_nextthink)
[pev_gravity](#pev_gravity)
[pev_friction](#pev_friction)
[pev_frame](#pev_frame)
[pev_animtime](#pev_animtime)
[pev_framerate](#pev_framerate)
[pev_scale](#pev_scale)
[pev_renderamt](#pev_renderamt)
[pev_health](#pev_health)
[pev_frags](#pev_frags)
[pev_takedamage](#pev_takedamage)
[pev_max_health](#pev_max_health)
[pev_teleport_time](#pev_teleport_time)
[pev_armortype](#pev_armortype)
[pev_armorvalue](#pev_armorvalue)
[pev_dmg_take](#pev_dmg_take)
[pev_dmg_save](#pev_dmg_save)
[pev_dmg](#pev_dmg)
[pev_dmgtime](#pev_dmgtime)
[pev_speed](#pev_speed)
[pev_air_finished](#pev_air_finished)
[pev_pain_finished](#pev_pain_finished)
[pev_radsuit_finished](#pev_radsuit_finished)
[pev_maxspeed](#pev_maxspeed)
[pev_fov](#pev_fov)
[pev_flFallVelocity](#pev_flFallVelocity)
[pev_fuser1](#pev_fuser1)
[pev_fuser2](#pev_fuser2)
[pev_fuser3](#pev_fuser3)
[pev_fuser4](#pev_fuser4)
[pev_fixangle](#pev_fixangle)
[pev_modelindex](#pev_modelindex)
[pev_viewmodel](#pev_viewmodel)
[pev_weaponmodel](#pev_weaponmodel)
[pev_movetype](#pev_movetype)
[pev_solid](#pev_solid)
[pev_skin](#pev_skin)
[pev_body](#pev_body)
[pev_effects](#pev_effects)
[pev_light_level](#pev_light_level)
[pev_sequence](#pev_sequence)
[pev_gaitsequence](#pev_gaitsequence)
[pev_rendermode](#pev_rendermode)
[pev_renderfx](#pev_renderfx)
[pev_weapons](#pev_weapons)
[pev_deadflag](#pev_deadflag)
[pev_button](#pev_button)
[pev_impulse](#pev_impulse)
[pev_spawnflags](#pev_spawnflags)
[pev_flags](#pev_flags)
[pev_colormap](#pev_colormap)
[pev_team](#pev_team)
[pev_waterlevel](#pev_waterlevel)
[pev_watertype](#pev_watertype)
[pev_playerclass](#pev_playerclass)
[pev_weaponanim](#pev_weaponanim)
[pev_pushmsec](#pev_pushmsec)
[pev_bInDuck](#pev_bInDuck)
[pev_flTimeStepSound](#pev_flTimeStepSound)
[pev_flSwimTime](#pev_flSwimTime)
[pev_flDuckTime](#pev_flDuckTime)
[pev_iStepLeft](#pev_iStepLeft)
[pev_gamestate](#pev_gamestate)
[pev_oldbuttons](#pev_oldbuttons)
[pev_groupinfo](#pev_groupinfo)
[pev_iuser1](#pev_iuser1)
[pev_iuser2](#pev_iuser2)
[pev_iuser3](#pev_iuser3)
[pev_iuser4](#pev_iuser4)
[pev_controller_0](#pev_controller_0)
[pev_controller_1](#pev_controller_1)
[pev_controller_2](#pev_controller_2)
[pev_controller_3](#pev_controller_3)
[pev_blending_0](#pev_blending_0)
[pev_blending_1](#pev_blending_1)
[pev_controller](#pev_controller)
[pev_blending](#pev_blending)
[pev_origin](#pev_origin)
[pev_oldorigin](#pev_oldorigin)
[pev_velocity](#pev_velocity)
[pev_basevelocity](#pev_basevelocity)
[pev_clbasevelocity](#pev_clbasevelocity)
[pev_movedir](#pev_movedir)
[pev_angles](#pev_angles)
[pev_avelocity](#pev_avelocity)
[pev_v_angle](#pev_v_angle)
[pev_endpos](#pev_endpos)
[pev_startpos](#pev_startpos)
[pev_absmin](#pev_absmin)
[pev_absmax](#pev_absmax)
[pev_mins](#pev_mins)
[pev_maxs](#pev_maxs)
[pev_size](#pev_size)
[pev_rendercolor](#pev_rendercolor)
[pev_view_ofs](#pev_view_ofs)
[pev_vuser1](#pev_vuser1)
[pev_vuser2](#pev_vuser2)
[pev_vuser3](#pev_vuser3)
[pev_vuser4](#pev_vuser4)
[pev_punchangle](#pev_punchangle)
[pev_weaponmodel2](#pev_weaponmodel2)
[pev_viewmodel2](#pev_viewmodel2)
