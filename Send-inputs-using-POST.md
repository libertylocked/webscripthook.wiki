*Please note that I am actively adding features. This page will be updated.*

*Pull requests are welcome, if you want to add more stuff into it*

# Send inputs from front-end web to the game
- You can send certain input to the game using POST requests. 
- You need to create a JSON object in this format:
```
{"Cmd": <Some string command>, "Arg": <Some string argument>}
```
- POST the stringified JSON object to **/input**
- **It is NOT case sensitive**

# Input reference
<table>
  <tr><td>"Cmd"</td><td>"Arg"</td><td>Effect</td></tr>
  <tr>
    <td>"radio"</td>
    <td>"0" / "1"</td>
    <td>Previous radio station / Next radio station</td>
  </tr>
  <tr>
    <td>"radioto"</td>
    <td><a href="https://github.com/crosire/scripthookvdotnet/blob/dev/source/scripting/Game.hpp#L45">RadioStation</a> enum as string</td>
    <td>Tune to specific radio station</td>
  </tr>
  <tr>
    <td>"repair"</td>
    <td>None</td>
    <td>Fix player's current vehicle</td>
  </tr>
  <tr>
    <td>"wantedlevel"</td>
    <td>"0" to "5"</td>
    <td>Set player's wanted level</td>
  </tr>
  <tr>
    <td>"health"</td>
    <td>"-1" to "100"</td>
    <td>Set player's health. "-1" kills player.</td>
  </tr>
  <tr>
    <td>"armor"</td>
    <td>"0" to "100"</td>
    <td>Set player's armor</td>
  </tr>
  <tr>
    <td>"blackout"</td>
    <td>"true" or "false"</td>
    <td>Turn all the lights off in the game</td>
  </tr>
  <tr>
    <td>"time"</td>
    <td>TimeSpan in HH:mm:ss, e.g. "08:30:00"</td>
    <td>Set time of day</td>
  </tr>
  <tr>
    <td>"weather"</td>
    <td><a href="https://github.com/crosire/scripthookvdotnet/blob/master/source/scripting/World.hpp#L201">Weather</a> enum as string, e.g. "Raining"</td>
    <td>Set game world weather</td>
  </tr>
  <tr>
    <td>"maxammo"</td>
    <td>None</td>
    <td>Max out ammo of player's current weapon</td>
  </tr>
  <tr>
    <td>"spawnvehicle"</td>
    <td><a href="https://github.com/crosire/scripthookvdotnet/blob/master/source/scripting/VehicleHashes.hpp">VehicleHash</a> enum as string, e.g. "Buzzard"</td>
    <td>Spawn a vehicle in front of player</td>
  </tr>
  <tr>
    <td>"spawnped"</td>
    <td><a href="https://github.com/crosire/scripthookvdotnet/blob/master/source/scripting/PedHashes.hpp">PedHash</a> enum as string, e.g. "Dom"</td>
    <td>Spawn a ped in front of player</td>
  </tr>
  <tr>
    <td>"giveweapon"</td>
    <td><a href="https://github.com/crosire/scripthookvdotnet/blob/master/source/scripting/WeaponHashes.hpp">WeaponHash</a> enum as string, e.g. "APPistol"</td>
    <td>Add a weapon to player's inventory with max ammo</td>
  </tr>
  <tr>
    <td>"showsavemenu"</td>
    <td>None</td>
    <td>Show save menu</td>
  </tr>
</table>
